---
description: "Architecture guide for building an MTHDS runtime — parsing, loading, validation, and execution of bundles and packages."
---

# Building a Runtime

This page describes how to build a runtime that loads, validates, and executes MTHDS bundles and packages. The specification defines *what* must hold; this page describes *how* the reference implementation achieves it, as guidance for alternative implementations.

## High-Level Architecture

A compliant MTHDS runtime has four main subsystems:

1. **Parser** — reads `.mthds` TOML files into an in-memory bundle model.
2. **Loader** — discovers manifests, resolves dependencies, assembles a library of bundles.
3. **Validator** — checks all structural, naming, reference, and visibility rules.
4. **Executor** — runs pipes by dispatching to operator backends (LLM, function, image generation, extraction, composition) and orchestrating controllers.

The first three are specified by the standard; the fourth is implementation-specific (the standard defines *what* a pipe does, not *how*).

## Parsing .mthds Files

A `.mthds` file is valid TOML. Parse it with any compliant TOML parser, then validate the resulting structure against the MTHDS data model.

**Recommended approach:**

1. Parse the TOML into a generic dictionary.
2. Extract header fields (`domain`, `description`, `system_prompt`, `main_pipe`).
3. Extract the `concept` table — a mix of simple declarations (string values) and structured declarations (sub-tables with `description`, `structure`, `refines`).
4. Extract `pipe` sub-tables. Concrete pipes have a `type` field that determines the discriminated union variant (one of the supported pipe types). A typeless pipe section is valid only as a contract-only signature.
5. Validate all fields against the rules in the [Specification](../spec/mthds-format.md).

The reference implementation uses Pydantic's discriminated union on the `type` field to dispatch concrete pipe parsing, and normalizes valid typeless signatures into an internal signature variant:

```
PipeBlueprintUnion = PipeFuncBlueprint
                   | PipeImgGenBlueprint
                   | PipeComposeBlueprint
                   | PipeLLMBlueprint
                   | PipeStructureBlueprint
                   | PipeExtractBlueprint
                   | PipeSearchBlueprint
                   | PipeBatchBlueprint
                   | PipeConditionBlueprint
                   | PipeParallelBlueprint
                   | PipeSequenceBlueprint
                   | PipeSignatureBlueprint
```

This means an invalid concrete `type` value is rejected at parse time, before any field-level validation occurs. `PipeSignature` is not a user-written `type` value; authors omit `type` for contract-only signatures.

## Manifest Discovery

When loading a bundle, the runtime must locate the package manifest (`METHODS.toml`) by walking up the directory tree:

```
function find_manifest(bundle_path):
    current = parent_directory(bundle_path)
    while true:
        if "METHODS.toml" exists in current:
            return parse_manifest(current / "METHODS.toml")
        if an entry named ".git" is present in current, as lstat sees it:  // any kind, a dangling link included, never followed
            return null  // stop at repository boundary
        parent = parent_directory(current)
        if parent == current:
            return null  // filesystem root
        current = parent
```

If no manifest is found, the bundle is treated as a standalone bundle: all pipes are public, no dependencies are available beyond native concepts, and the bundle is not distributable.

The directory where the manifest is found is the root of the method's [tree](../spec/method-tree.md). With no manifest, the root is the directory the caller handed over, or, for a bundle named alone, the tree is that one file, and a file reference from it to any other file is refused, saying to run the method's directory or to add a `METHODS.toml`.

## Loading a Package

Loading a package involves these steps in order:

1. **Parse the manifest** — read `METHODS.toml` and validate all fields (address, version, dependencies, exports). Reject immediately on any parse or validation error.
2. **List the method tree** — for a directory being listed, apply the [membership rule](../spec/method-tree.md#the-membership-rule) under the root, refusing a symbolic link and a malformed path; for a package read from a cache, take every file of the cache entry as written, since those files already are its tree and the rule is never applied to them again. Take every `.mthds` file of the tree as the package's bundles. Every other file of the tree is a method file a step may name by [file reference](../spec/method-tree.md#file-references) or, for a `PipeFunc`, by import path; resolve each by looking it up in the tree's set of paths, never by opening a path.
3. **Parse all bundles** — parse each `.mthds` file into a bundle blueprint. Collect parse errors.
4. **Resolve dependencies** — for each dependency in the manifest:
    - If it has a `path` field, resolve from the local filesystem (non-transitive).
    - If it is remote, resolve via VCS (transitive, with cycle detection and diamond handling).
5. **Build the library** — assemble all parsed bundles (local and dependency) into a library structure indexed by domain and package.
6. **Validate references** — check that all concept and pipe references resolve correctly, following the [Namespace Resolution Rules](../spec/namespace-resolution.md).
7. **Validate visibility** — check that cross-domain and cross-package pipe references respect export rules.

## Working Memory

Controllers orchestrate pipes through **working memory** — a key-value store that accumulates results as a pipeline executes.

When a `PipeSequence` runs, each of its steps is a pipe step or a [binding step](../spec/mthds-format.md#binding-steps). A pipe step's output is stored under its `result` name, and a binding step stores a deep copy of the value at its path under its `result` name. Subsequent steps can consume any previously stored value. The last step's output becomes the sequence's output, and a value an earlier step stored never takes its place, even when its concept matches the sequence's `output`. When the sequence declares an open list and its last step gives a single value, that output is a list of one item (see [Output Validation](#output-validation)).

Working memory is scoped to a pipeline execution. Each top-level `mthds run` invocation starts with a fresh working memory containing only the declared inputs.

## Concept Refinement at Runtime

Concept refinement establishes a type-compatibility relationship. When a pipe declares `inputs = { doc = "ContractClause" }`, any concept that refines `ContractClause` (directly or transitively) is an acceptable input.

A runtime must build and query a refinement graph:

```
function is_compatible(actual_concept, expected_concept):
    if actual_concept == expected_concept:
        return true
    if actual_concept is a native concept and expected_concept == "Anything":
        return true
    parent = refinement_parent(actual_concept)
    if parent is null:
        return false
    return is_compatible(parent, expected_concept)
```

The refinement graph is built during loading by following `refines` fields across all loaded concepts (including cross-package refinements).

## Output Validation

A compliant runtime validates the output of every pipe against the declared output concept's structure at every intermediate step — not just at the method level. This ensures that errors surface at the step that produces incorrect output, not downstream where the symptoms are harder to trace.

**Recommended approach:**

1. After a pipe produces output, resolve the output concept's definition (including its `structure` fields if any).
2. Validate the produced data against the concept's type and field constraints — required fields, field types (`text`, `integer`, `boolean`, `list`, `dict`, `number`, `date`, `datetime`, `time`, `concept`), any `choices` enums, checked against the option values only, and every [constraint](../spec/mthds-format.md#contract-facts) a field declares: its numeric bounds, its lengths counted in Unicode code points, its `pattern` and its `format`, which a runtime asserts even where its schema library treats formats as annotations, and, for a file the pipe produces, the effective [`file_formats`](../spec/mthds-format.md#file-formats) of the site that holds it, checked on the media type the specification's precedence decides, the type learned when the file's bytes are read before its declared `mime_type`, a file whose type stays unknown being in none of them.
3. If validation fails, report the error as a `pipe.output_invalid` [problem](../spec/protocol.md#errors), whose `fields` name a produced file in none of its formats by [the file's path](../spec/mthds-format.md#file-formats), `mime_type` when the output is the file and the holding field's path followed by `mime_type`, such as `report.mime_type`, when a field of the output holds it, whose `location.pipe` is the failing pipe's code and whose `location.path` lists the pipe codes from the run's main pipe down to it, as [Parameters and location](../spec/protocol.md#parameters-and-location) defines them, and halt execution of the current pipeline. No output marker changes this: `pipe.output_invalid` is not a code that `??` tolerates (see [Tolerating Failures](#tolerating-failures)).

The multiplicity of a batched pipe's output is checked at run time too. A run that returns a single value where the batched pipe declares a list fails, and so does one that returns a list where the batched pipe declares a single value other than `Anything` or `Dynamic`, whose list is one item of the result. Either failure SHOULD be reported as `pipe.output_multiplicity`, located at the batched pipe (see [What a Batch Takes and Returns](../spec/mthds-format.md#what-a-batch-takes-and-returns)).

The multiplicity a step or a branch asks of its pipe, with `nb_output` or `multiple_output`, is checked against what comes back, whatever the type of the pipe, unless the step batches. A single value where several items are asked for, or a list where a single item is asked for, fails the run, and the failure SHOULD be reported as `pipe.output_multiplicity`, located at the pipe that gave the result, or at a PipeSequence itself when its last step binds, batches or carries a request of its own. Compare only a list with a single value, leave an absent result alone, and make no comparison when a pipe declaring a single `Anything` or `Dynamic` is asked for a single item. When that pipe is a PipeCondition, nothing is compared for that request in the controllers below it either, although the request is still passed on and a step below that makes a request of its own is compared as usual. A PipeCondition passes the request on to its outcome's pipe, and a PipeSequence to its last step alone, unless that step binds, batches or carries a request of its own. Neither passes on a `multiple_output = true` when it already declares an open list, since it is then asked for nothing new. Each compares its own result with the request after any wrap, a request it did not pass on included, so a single value given by a pipe that declares a list, which is never wrapped, fails the run (see [A Single Value for a Declared List](../spec/mthds-format.md#asking-a-pipe-for-another-multiplicity)).

When a PipeCondition or a PipeSequence declares its output as an open list and the pipe or the last step giving its result is declared as single, the runtime MUST wrap the value into a list of one item as it leaves the controller. The output of the run, the value stored under the `result` name of the step or branch running the controller, and everything that reads them then hold a real list, while the last step of a sequence still stores its own single value under its own `result`. Decide the wrap from the declarations, the `nb_output` or `multiple_output` of the last step included. When the step running the controller asks it for a single item or for a count, the controller wraps nothing. When that step asks it for a list with `multiple_output = true`, the controller wraps by the declarations alone. A list that was not asked of it, returned by a pipe declared as single, MUST NOT become a list of lists: the pipe breaks its own declaration, and the failure SHOULD be reported as `pipe.output_multiplicity`, located at that pipe. A pipe whose output is an open list, `X[]`, and that is skipped because a plain input is absent gives an empty list, never an absence (see [Optionality](../language/optionality.md#runtime-behavior)), and that list passes through the controller as it is. Nothing else is wrapped under this rule, neither an input a step reads, nor a list a batch runs over, nor an input of the method (see [A Single Value for a Declared List](../spec/mthds-format.md#a-single-value-for-a-declared-list)).

Validation libraries such as Pydantic (Python) or Zod (TypeScript) are natural fits for implementing these checks. Beyond mapping MTHDS concept structures to schema definitions, these libraries also support custom validation logic — expressed in Python or TypeScript — that goes beyond what the MTHDS standard defines.

## Tolerating Failures

A pipe whose output is declared `??` turns its failure, or that of a pipe it runs which nothing nearer tolerated, into an absence (see [Tolerating a Failure](../spec/mthds-format.md#tolerating-a-failure)). Handle it in the one place every pipe's run goes through, so that single steps, the branches of a parallel, the outcomes of a condition and the last step of a sequence all behave alike:

1. Let the pipe fail as it does without the marker, retries included, and build its problem as the run would report it, located at the pipe that failed.
2. Look the problem's code up in the [error registry](../spec/error-registry.md) that declares it, the core's or an extension owner's, and tolerate the failure only when the entry says `tolerable: true`. Decide on the code alone, never on the domain, the retry verdict or the status: `run.cancelled` and `model.content_refused` share the domain `input`, and only the second is tolerable.
3. Record the output as an absence of the kind `failed` whose `problem` is that problem in the caller's view, without its `status` and without any operator-only parameter, and whose `reason` is the problem's `detail`.
4. Keep the pipe marked as failed in the run's trace, so that whoever reads the run finds where the reason comes from, and do not report the run as failed.

Do none of this for a pipe asked for several items with `nb_output` or `multiple_output`: its output is a list in that run, and `??` belongs to a single value.

## Lists With Gaps

A list keeps the place of each item that is missing, as [Lists With Gaps](../spec/mthds-format.md#lists-with-gaps) defines. A gap is the absence your runtime already records for a single value, held in a slot of the list, and its chain of absences is all the rules below need. No list has to remember how it was made. Record a gap that a caller sends in an input as an absence of the kind `not_provided`, which keeps its reason and none of its other members, so that no problem written outside the run can become the run's own.

**In a batch** whose pipe gives one value:

1. Keep one slot per item, and put the absence a run ends with in its slot. The failure of an item was already turned into an absence by the pipe that declares `??`, so the batch itself catches nothing: a failure that reaches it fails it.
2. Hand a gap of the batched list to its run as the absent batch item. The run then does what it does with any absent input, so a plain input skips the pipe with no work done.
3. As each run ends with an absence, find out whether the item failed: the first absence of the chain is of the kind `failed`, and is not the first absence of any absent value the run was given. The batch knows what it gave, its item and the values the batched pipe reads, so it compares and keeps nothing else.
4. When an item failed with a code whose registry entry says `stops_batch: true`, start no other item, whatever it would have drawn on, let the running ones finish, and fill the slots left with absences of the kind `not_attempted`.
5. At the end, fail with the problem of the first failed item when at least one item failed and none succeeded. An item succeeds when it gave a value, or ended with an ordinary gap whose first absence is not one it was given.

When the batched pipe gives a list, join the lists with the gaps they hold, and apply none of steps 3 to 5.

**Where a list enters a pipe** through an input declared `X[]`, hand over a list without the gaps and leave the stored one as it is. Through an input declared `X?[]`, hand over the list with its gaps.

**Where a list leaves a pipe** declared `X[]`, or feeds a field of the structure a parallel assembles, look at each gap. Fail with the problem of the first one whose chain starts with a `failed` absence, and leave the others out. Decide on the chain alone, whenever in the run the failure happened. This is what catches a failure that the declarations could not show, such as one tolerated inside a pipe declared `X?`.

**In a template,** a gap is false, prints the reason of the first absence of its chain, and fails the rendering when a field of it is read. Validation refuses such reads where it can see them.

Code that opens a list directly has to expect gaps wherever the declaration is `X?[]`: the form of a list on the wire, which writes each gap as an [absence document](../spec/cli-io-contract.md#a-gap-in-a-list), the reloading of a stored list, and the validation of an output, which checks each value against its concept and passes over the gaps.

## Model References

MTHDS defines several forms of model reference (`$` preset, `@` alias, `~` waterfall, and bare handle) that method authors use in the `model` field of `PipeLLM`, `PipeStructure`, `PipeImgGen`, `PipeExtract`, `PipeSearch`, `PipeJudge`, `PipeTranscribe`, and `PipeSpeechGen`. See [Model References](../language/model-references.md) for the full description and examples.

A runtime must resolve each form to a concrete model configuration. The recommended approach:

1. **Parse the prefix** — inspect the first character of the `model` string to determine the reference kind (`$`, `@`, `~`, or no prefix).
2. **Look up in a registry** — resolve the name (after stripping the prefix) against the appropriate registry:
    - `$` → preset registry (returns a model handle plus parameters such as temperature, max tokens, quality).
    - `@` → alias registry (returns a model handle).
    - `~` → waterfall registry (returns an ordered list of model handles to try in sequence).
    - No prefix → treat the string as a direct model handle.
3. **Return the model configuration** — pass the resolved handle (and any associated parameters) to the operator backend.

A compliant runtime may implement model references differently — or not at all, treating the `model` field as a direct model identifier. The standard requires only that the field be a string.

## Template Blueprint (Advanced PipeCompose)

When the `template` field of a `PipeCompose` pipe is a table (rather than a plain string), it is a **template blueprint** with additional rendering options:

| Field | Type | Description |
|-------|------|-------------|
| `template` | string | The Jinja2 template source. Required. |
| `category` | string | Determines which Jinja2 filters and rendering rules apply. Values: `basic`, `expression`, `html`, `markdown`, `mermaid`, `llm_prompt`, `img_gen_prompt`. |
| `templating_style` | object or null | Controls tag style and text formatting during rendering. |
| `extra_context` | object or null | Additional variables injected into the template rendering context beyond the pipe's declared inputs. |

The `category` field influences which Jinja2 filters are available. For example, `html` templates get HTML-specific filters, while `llm_prompt` templates get prompt-specific filters. The reference implementation registers different filter sets per category.

**Shorthand preprocessor:** A compliant runtime SHOULD expand the `$`, `@`, and `@?` shorthand patterns into their Jinja2 equivalents before template rendering. See the [specification](../spec/mthds-format.md#template-mode) for the normative expansion rules. The preprocessor runs on the `template` field of PipeCompose, the `template` of each field of a PipeCompose construct, nested constructs included, the `prompt` and `system_prompt` fields of PipeLLM, the `prompt` and `negative_prompt` fields of PipeImgGen, the `prompt` field of PipeSearch, the `prompt` and question fields of PipeJudge, and the `text` field of PipeSpeechGen.

**Filter registration per category:** The reference implementation registers the following Jinja2 filters based on the template category:

| Category | Registered Filters |
|----------|-------------------|
| `basic` | `format`, `tag` |
| `expression` | *(none)* |
| `html` | `format`, `tag`, `escape_script_tag` |
| `markdown` | `format`, `tag`, `escape_script_tag` |
| `mermaid` | *(none)* |
| `llm_prompt` | `format`, `tag`, `with_images` |
| `img_gen_prompt` | `format`, `tag`, `with_images` |

See [Pipes — Operators: Template Mode](../language/pipes-operators.md#template-mode) for the user-facing reference on template categories, filters, and shorthand syntax.

A compliant runtime must support the plain string form of `template`. The table form with `category`, `templating_style`, and `extra_context` is an advanced feature that implementations may support progressively.

## Exposing a Runner over HTTP

A runtime becomes a network-accessible **runner** by implementing the [MTHDS Protocol](../spec/protocol.md) — the minimal HTTP contract of five required routes: `POST /execute`, `POST /start`, `POST /validate`, `GET /models`, `GET /version`, plus the optional `POST /blobs/missing` and `PUT /blobs/{sha256}` for a runner that keeps a blob store, and the optional `GET /runs/{pipeline_run_id}/status` and `GET /runs/{pipeline_run_id}/results`, with an `Idempotency-Key` header on `/execute` and `/start`, for a runner that keeps a [run store](../spec/protocol.md#reading-a-run-and-idempotency-keys). A method reaches a runner as its whole [method tree](../spec/method-tree.md), a `files` map of file entries, so the runner reads a method only from the files it is sent. The normative artifact is the protocol's [OpenAPI document](../spec/openapi/mthds-protocol.openapi.yaml).

The protocol deliberately excludes everything that is not "run a method": it requires no run store, defines no completion channel for async runs (a runner that keeps a run store is polled through its run reads, and webhooks are implementation extensions), and has no users, no billing and no catalog. Implementations may extend the surface with extra routes or optional request properties, but must not change the protocol routes' shapes — see the [extension policy](../spec/protocol.md#extension-policy).

The reference implementation is `pipelex-api` (source-available under the Elastic License 2.0, self-hostable Docker image), which implements the protocol and extends it with stateless `/build/*` authoring helpers. That license belongs to the implementation, not to the protocol: the standard and its OpenAPI document are published under the [MIT License](../license.md), and any runtime may implement the protocol under a license of its own choosing.

`/validate` is a diagnostic endpoint: a produced verdict — valid or invalid — always rides a 200, discriminated on `is_valid` (the protocol also declares the runnability facts `is_runnable` / `pending_signatures`; a non-2xx means *no verdict could be produced*, not an invalid bundle). Beyond those declared fields a runner returns its own verification artifacts as implementation-defined additional properties on the valid arm. The reference implementation (Pipelex) returns `pipe_io_contracts` — a map keyed by namespaced `pipe_ref` (`<domain>.<pipe_code>`) giving each pipe's resolved input and output contracts (the concept and multiplicity of every input and of the output). The map contains entries only for pipes defined in the validated package, not its transitive dependencies (whose pipes resolve under the package-qualified `alias->domain.pipe_code` form), so the `<domain>.<pipe_code>` keys cannot collide across packages. The name is documented here only to encourage convergence among implementations; it is not part of the protocol, and other runners may expose their own artifacts under their own keys. On the invalid arm (`is_valid: false`) the protocol requires a non-empty `errors[]`, one [problem item](../spec/protocol.md#itemized-errors) per fault, and either arm may carry `warnings[]` in the same item schema; each item carries a registry [code](../spec/protocol.md#codes), a core code or one under the implementation's own registered prefix.
