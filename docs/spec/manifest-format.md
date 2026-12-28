---
description: "Normative specification of the METHODS.toml manifest — package identity, dependencies, exports, and visibility."
---

# METHODS.toml Manifest Format

The `METHODS.toml` file is the package manifest — the identity card and dependency declaration for an MTHDS package. It MUST be named exactly `METHODS.toml` and MUST be located at the root of the package directory.

## File Encoding and Syntax

`METHODS.toml` MUST be a valid TOML document encoded in UTF-8.

## Top-Level Sections

A `METHODS.toml` file contains up to three top-level sections:

| Section | Required | Description |
|---------|----------|-------------|
| `[package]` | Yes | Package identity and metadata. |
| `[dependencies]` | No | Dependencies on other MTHDS packages. |
| `[exports]` | No | Visibility declarations for pipes. |

## The `[package]` Section

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | The name of the method. MUST be `snake_case` (matching `[a-z][a-z0-9_]*`), 2-25 characters. See [Name](#name). |
| `address` | string | Yes | Globally unique package identifier. MUST follow the hostname/path pattern. |
| `display_name` | string | No | Human-friendly display label. When provided, MUST NOT be empty or whitespace-only, MUST NOT exceed 128 characters, and MUST NOT contain Unicode control characters (category Cc). Leading and trailing whitespace is stripped. |
| `version` | string | Yes | Package version. MUST be valid [semantic versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`, with optional pre-release and build metadata). |
| `description` | string | Yes | Human-readable summary of the package's purpose. MUST NOT be empty. |
| `authors` | array of strings | No | List of author identifiers (e.g., `"Name <email>"`). Default: empty list. |
| `license` | string | No | SPDX license identifier (e.g., `"MIT"`, `"Apache-2.0"`). |
| `mthds_version` | string | No | MTHDS standard version constraint. If set, MUST be a valid version constraint. |
| `main_pipe` | string | No | The package's entry-point pipe code. MUST be `snake_case` (matching `[a-z][a-z0-9_]*`), and MUST be listed in the `pipes` of a domain under [`[exports]`](#the-exports-section), which says which domain's pipe it names. See [Main Pipe](#main-pipe). |
| `exclude` | array of strings | No | Patterns, in `.gitignore` syntax, naming files to keep out of the package's method tree. See [Exclude](#exclude). |
| `categories` | array of strings | No | The categories the method belongs to, as lowercase slugs. Each entry MUST match `^[a-z0-9]+(-[a-z0-9]+)*$`. Default: empty list. See [Categories](#categories). |
| `result_line` | string | No | A template wording a finished run of `main_pipe` in one line, such as `3 to negotiate · 3 accepted`. Requires `main_pipe`. See [Result Line](#result-line). |
| `examples` | array of strings | No | Files of the method's tree, each holding a complete set of example inputs for `main_pipe`. Requires `main_pipe`. See [Example Inputs](#example-inputs). |

### Address Format

The package address is the globally unique identifier for the package. It doubles as the fetch location for VCS-based distribution.

For a package at its repository root, the manifest `address` alone is that identity. In a **library repository** — a repository hosting several packages — the packages share the repository's `address` in their manifests, and each package's full, globally unique address is `address + "/" + name` (see [Name](#name) and [Distribution: Locating a Package Inside a Clone](../packages/distribution.md#locating-a-package-inside-a-clone)).

**Pattern:** `^[a-zA-Z0-9._-]+\.[a-zA-Z0-9._-]+/[a-zA-Z0-9._/-]+$`

In plain language: the address MUST start with a hostname (containing at least one dot), followed by a `/`, followed by one or more path segments.

**Examples of valid addresses:**

```
github.com/acme/legal-tools
github.com/mthds/document-processing
gitlab.com/company/internal-methods
```

**Examples of invalid addresses:**

```
legal-tools                     # No hostname
acme/legal-tools                # No dot in hostname
```

### Name

The `name` field is the name of the method. It is the primary identifier for the method — it appears in CLI output, registry listings, and documentation.

**Constraints:**

- MUST be `snake_case`, matching the pattern `[a-z][a-z0-9_]*`.
- MUST be between 2 and 25 characters.
- MUST NOT be empty.

The manifest is the identity: the directory (or repository) that contains a package may carry any name, and a compliant tool MUST NOT require the directory name to match `name`. Where a fetched or cached copy of a package lives on disk is a tool concern, not part of the standard.

The `name` also participates in locating a package inside a repository that hosts several packages: a package's full address is its `address` when the package sits at the repository root, or `address + "/" + name` when it is one of several packages in a library repository. See [Distribution: Locating a Package Inside a Clone](../packages/distribution.md#locating-a-package-inside-a-clone).

**Example:**

```toml
[package]
name    = "nda_analyzer"
address = "github.com/acme/legal-tools"
```

### Display Name

The optional `display_name` field provides a human-friendly label for the package. It appears in CLI output, registry listings, and error messages. It is cosmetic only — the `address` remains the sole canonical identifier.

**Constraints:**

- MUST NOT be empty or whitespace-only when provided.
- MUST NOT exceed 128 characters (after leading/trailing whitespace is stripped).
- MUST NOT contain Unicode control characters (Unicode general category `Cc`).
- Emojis and other Unicode characters are allowed.
- Leading and trailing whitespace is stripped by a compliant implementation.

**Example:**

```toml
[package]
name         = "nda_analyzer"
address      = "github.com/acme/legal-tools"
display_name = "Nda Analyzer"
```

### Version Format

The `version` field MUST conform to [Semantic Versioning 2.0.0](https://semver.org/):

```
MAJOR.MINOR.PATCH[-pre-release][+build-metadata]
```

**Examples:** `1.0.0`, `0.3.0`, `2.1.3-beta.1`, `1.0.0-rc.1+build.42`

### mthds_version Constraints

The `mthds_version` field, if present, declares which versions of the MTHDS standard this package is compatible with. It uses version constraint syntax (see [Version Constraint Syntax](#version-constraint-syntax)).

The current MTHDS standard version is `14.0.0`. See [Versioning](./versioning.md) for what moves it.

### Main Pipe

The optional `main_pipe` field designates the package's primary entry point — the pipe that runs when a user invokes the package by name or address:

```bash
mthds run method nda_analyzer
mthds run method github.com/acme/legal-tools
```

**Constraints:**

- The value MUST be a valid `snake_case` pipe code (matching `[a-z][a-z0-9_]*`).
- The value MUST be listed in the `pipes` of a domain under [`[exports]`](#the-exports-section), even when a bundle declares the same pipe as its own `main_pipe`. A manifest whose `main_pipe` no domain lists MUST be refused, and SHOULD be reported as `method.package_invalid` with the reason `manifest_invalid`. Being the manifest's `main_pipe` exports nothing by itself: the listing is what makes the pipe public.
- The value is a bare pipe code, and its listing says which domain's pipe it names: the main pipe is the pipe of that code defined by a bundle of a domain that lists it. A pipe of the same code in a domain that does not list it is never the main pipe.
- A run that names no pipe is refused as `method.pipe_unresolved`, with `main_pipe` as its `pipe` parameter, when no bundle of a domain listing the code defines it, and as `method.ref_ambiguous` when bundles of several domains listing it do. The author resolves the second by listing the code under one domain only, or by renaming one of the pipes.
- When `main_pipe` is not set, the package has no default entry point. It can still be consumed as a library by importing specific pipes.

**Example:**

```toml
[package]
name      = "nda_analyzer"
address   = "github.com/acme/legal-tools"
version   = "0.3.0"
main_pipe = "analyze_nda"

[exports.legal.contracts]
pipes = ["analyze_nda"]
```

### Exclude

The optional `exclude` field lists patterns naming files to keep out of the package's [method tree](./method-tree.md) without keeping them out of git, such as sample data an author keeps in the repository but that no run needs:

```toml
[package]
name    = "invoice_letters"
address = "github.com/acme/invoice-letters"
version = "1.0.0"
exclude = ["samples/", "*.psd"]
```

**Constraints:**

- Each entry is one pattern in the syntax of a `.gitignore` file, as [gitignore](https://git-scm.com/docs/gitignore) documents it, and MUST NOT hold a line break. An entry starting with `#` is a comment, as it would be in a `.gitignore` file, and `\#` escapes it.
- The patterns are read relative to the package's root, as git reads `core.excludesFile`, below every `.gitignore` file of the tree in precedence. [The Membership Rule](./method-tree.md#the-membership-rule) states how they combine with the tree's other exclusions.
- Each pattern is normalized to NFC before it is matched, as [the membership rule](./method-tree.md#the-membership-rule) normalizes every pattern, so a pattern written in decomposed form matches the same names as one written composed.

### Categories

The optional `categories` field declares the categories a method belongs to, like tags, so that a catalog can offer the method to a person browsing by category. A catalog is anything that lists methods for people to browse, such as a [registry](../packages/registry.md). A method MAY declare several:

```toml
[package]
name       = "nda_analyzer"
address    = "github.com/acme/legal-tools"
version    = "0.3.0"
categories = ["legal", "compliance"]
```

A category belongs to the method as a whole, which is why it sits in the manifest and not on a bundle: a [domain](./mthds-format.md#domain-naming-rules) names a namespace of code, and a category is something a person browses by.

Each entry is a **slug**.

**Pattern:** `^[a-z0-9]+(-[a-z0-9]+)*$`

In plain language: a slug is one or more runs of lowercase ASCII letters and digits, joined by single hyphens, and it holds nothing else. It has no uppercase letter, underscore, space or line break, and it does not start or end with a hyphen.

**Examples of valid entries:**

```
legal
customer-support
3d-printing
```

**Examples of invalid entries:**

```
Legal                # Uppercase letter
customer_support     # Underscore
customer--support    # Doubled hyphen
-legal               # Leading hyphen
```

**Constraints:**

- Each entry MUST be a string that matches the pattern as a whole. A compliant implementation that validates a manifest MUST refuse a manifest holding an entry that does not.
- Duplicates mean nothing: `["legal", "legal"]` declares exactly what `["legal"]` declares, and a compliant implementation MUST NOT refuse a manifest for repeating an entry.
- The order of the entries means nothing.
- An empty array declares no category, as leaving the field out does.

**The values are each catalog's.** The standard defines the field and its pattern, and no list of values: no slug has a meaning of its own here, and the slugs on this page are only examples. Each catalog decides which values it knows and ignores the others, as crates.io does with Cargo's `categories`, so a value that one catalog knows may mean nothing to another. A value a tool does not know is never an error: a compliant implementation MUST NOT refuse a manifest because it does not know a value that matches the pattern.

**A tool that does not display categories simply carries them.** A compliant tool with no use for categories accepts the field, and leaves it as written in any manifest it copies or rewrites.

### Result Line

```toml
[package]
name        = "nda_review"
address     = "github.com/acme/nda-review"
version     = "1.2.0"
description = "Review an NDA clause by clause against the company playbook"
main_pipe   = "review_nda"
result_line = "{{ output.clauses | selectattr('verdict', 'equalto', 'negotiate') | list | length }} to negotiate · {{ output.clauses | selectattr('verdict', 'equalto', 'accept') | list | length }} accepted"

[exports.legal]
pipes = ["review_nda"]
```

A finished run is often shown in one line: a row of a run history, a notification, a webhook's summary, a link's preview. The optional `result_line` words that line from what the run produced, here `3 to negotiate · 3 accepted`. The runtime evaluates it once, when a run of the main pipe succeeds, and keeps the line with the run, so every surface that shows the run shows the same line.

**Validation rules:**

- `result_line` requires the manifest's own `main_pipe`, whose output it reads. A manifest declaring `result_line` without `main_pipe` MUST be refused, and SHOULD be reported as `method.package_invalid` with the reason `result_line_without_main_pipe`.
- `result_line` MUST be a non-empty string that parses as a Jinja2 template. The `$` and `@` shorthands of a pipe's templates are not expanded in it. A template that does not parse MUST be refused, with the reason `result_line_invalid`.
- The template reads one variable, `output`: the content of the main pipe's output as a stuff carries it on the wire (see [Stuffs on the Wire](./cli-io-contract.md#stuffs-on-the-wire)) — an object for a single value, an array of contents for a plural one. In a list whose items may be absent, a [gap](./cli-io-contract.md#a-gap-in-a-list) is its absence document, and `output | rejectattr("_absent", "defined")` passes over it. A free variable whose root is not `output` MUST be refused, with the reason `result_line_invalid`. A free variable is one the template does not bind itself: a name a `for` loop or a `set` statement binds, and the `loop` variable inside a `for` loop, are not free, so `{% for c in output.clauses %}{{ c.heading }}{% endfor %}` reads only `output`. A validator SHOULD warn when an attribute path from `output` names no field of the output concept's structure.
- So that every engine renders a line alike, a template SHOULD keep to the statements `if`, `elif`, `else`, `for` and `set`, the filters `abs`, `capitalize`, `count`, `default`, `first`, `float`, `int`, `join`, `last`, `length`, `list`, `lower`, `map`, `max`, `min`, `rejectattr`, `round`, `selectattr`, `sum`, `trim`, `truncate` and `upper`, and the tests `defined`, `undefined`, `none`, `equalto`, `eq`, `ne`, `gt`, `ge`, `lt`, `le` and `in`, each with its Jinja2 meaning. A validator SHOULD warn about a template that uses anything else.

**Evaluation:**

- The runtime renders the template once, when a run of the main pipe succeeds and its output is final. A run that fails, or whose optional output is absent, has no result line.
- Each run of white space in the rendered text, line breaks included, becomes a single space, and white space is trimmed from both ends. A line that is then empty counts as no authored line.
- When rendering fails, or leaves no authored line, the runtime derives the line as below, and SHOULD record a warning when rendering failed. A result line never fails a run.
- The runtime keeps the line with the run, and reports it wherever it reports the run's result. A consumer shows the line the run kept, and never evaluates the template itself, so a line stays what it was when the run ended. Carrying the line on the routes of the [HTTP protocol](./protocol.md) is left to a later version of the protocol.
- The line is in the language the method is written in. A host that serves another language translates it as it translates every other word of the method.

**The derived line.** When the manifest declares no `result_line`, or its line renders empty or fails, the runtime derives the line from the field the output's concept marks with the [`part`](./intent-hints.md#the-part-vocabulary) `verdict`, when that field is an enumeration field:

1. When the output is a single record holding such a field — the first such field in declared order — the line is the [label](./mthds-format.md#choice-options) of the chosen option, or its value when the option has no label: `Negotiate`.
2. When the output is a list of such records, the line counts the records by option, in the order the options are declared, each count written as the number, a space and the option's label or value, the counts joined by a space, a middle dot (`·`, U+00B7) and a space, and options no record chose left out: `3 Accept · 3 Negotiate`.
3. When the output is a single record holding no such field itself, but exactly one `list` field whose items are such records, the line counts that list's items as in the second case.

A record whose verdict is absent is not counted, and neither is a [gap](./cli-io-contract.md#a-gap-in-a-list) in a list. Otherwise the run has no derived line: an empty list, a verdict that is a boolean, a number or a verdict native, and an output with no verdict at all each leave it without one, since this standard holds no words for them and a consumer may word them itself.

| Manifest | Verdict |
|---|---|
| `main_pipe = "review_nda"` and `result_line = "{{ output.total }} due"` | accepted |
| `result_line = "{{ output.total }} due"` with no `main_pipe` | refused: no main pipe to read |
| `main_pipe = "review_nda"` and `result_line = "{{ output.total "` | refused: the template does not parse |
| `main_pipe = "review_nda"` and `result_line = "{% for c in output.clauses %}{{ c.heading }} {% endfor %}"` | accepted: `c` is bound by the loop |
| `main_pipe = "review_nda"` and `result_line = "{{ counterparty }}"` | refused: the template reads a free variable other than `output` |
| `main_pipe = "review_nda"` and `result_line = ""` | refused: an empty template |

### Example Inputs

```
nda_review/
├── METHODS.toml
├── review.mthds
└── examples/
    ├── mutual-nda.json
    └── mutual-nda.pdf
```

```toml
[package]
name      = "nda_review"
address   = "github.com/acme/nda-review"
version   = "1.2.0"
description = "Review an NDA clause by clause against the company playbook"
main_pipe = "review_nda"
examples  = ["examples/mutual-nda.json"]

[exports.legal]
pipes = ["review_nda"]
```

`examples/mutual-nda.json` holds one complete set of inputs for the main pipe:

```json
{
  "nda": { "concept": "legal.Nda", "content": { "url": "mutual-nda.pdf", "filename": "mutual-nda.pdf" } },
  "counterparty": { "concept": "native.Text", "content": { "text": "Acme Corp" } }
}
```

A method may ship example inputs of its own, as files carried in its tree. Every surface can then offer to try the method with them, documentation can show a worked example, a tool can run them to check the method still works, and an agent can use them as test inputs.

**Validation rules:**

- `examples` requires the manifest's own `main_pipe`, whose inputs the examples fill. A manifest declaring `examples` without `main_pipe` MUST be refused, and SHOULD be reported as `method.package_invalid` with the reason `examples_without_main_pipe`.
- Each entry is a [file reference](./method-tree.md#file-references) in path context, resolved against the root, and MUST name a file of the method's tree, or it is refused as `method.resource_missing`. A file named `inputs.json` is never a member of the tree (see [Run Inputs Files](./method-tree.md#run-inputs-files)), so it cannot be an example. The order of the entries is the order a consumer offers them in.
- Each file MUST hold a JSON object in the form of [flat inputs](./cli-io-contract.md#flat-inputs): each key an input name of the main pipe, each value a stuff in the [wire form](./cli-io-contract.md#stuffs-on-the-wire), its `concept` the crate key. A bare value in place of a stuff is not accepted in an example, though a runtime may accept one from a caller, so that every engine reads an example alike.
- Each file MUST be a valid set of inputs for the main pipe: every key names one of its inputs, every input whose [input-form descriptor](./input-form-descriptor.md) has `required` true, since its presence is not marked optional with `?`, is present, a required input of variable multiplicity (`Foo[]`) being present when it holds an empty list `[]`, every stuff's `concept` is the crate key of its input's declared concept or of a concept that refines it, and every content satisfies its input's [JSON Schema](./pipe-io-contracts.md#the-input-schema), contract facts included. A file that is not MUST be refused as `method.package_invalid` with the reason `example_invalid` and the file's tree path.
- Only the `url` of a value whose concept is or refines `native.Image`, `native.Document` or `native.Audio`, wherever that value sits in the content — a whole stuff, a field of a structure, an item of a list — can be a file reference; every other key named `url` is ordinary content, left as written. Such a `url` that names a scheme, such as `https:` or `data:`, is a URL and is left as written. One that names no scheme is a file reference in path context, resolved against the directory of the example file, and MUST name a file of the tree, or it is refused as `method.resource_missing`. A runtime running the example reads that file of the tree, so `mutual-nda.pdf` above is `examples/mutual-nda.pdf`.

Examples travel with the method wherever it goes, so they hold synthetic data, never a real person's or a real client's.

| Manifest | Verdict |
|---|---|
| `main_pipe = "review_nda"` and `examples = ["examples/mutual-nda.json"]`, the file in the tree and valid | accepted |
| `examples = ["examples/mutual-nda.json"]` with no `main_pipe` | refused: no main pipe to fill |
| `examples = ["examples/missing.json"]`, no such file in the tree | refused: the reference names no file of the tree |
| `examples = ["inputs.json"]` | refused: `inputs.json` is never a file of the tree |
| an example missing the required `nda` input | refused: the example is not a valid set of inputs |
| an example leaving out an optional input (`notes = "Text?"`) | accepted |
| an example whose required `Text[]` input holds `[]` | accepted: an empty list is a present value |
| an example whose `counterparty` is the bare string `"Acme Corp"` | refused: an example's values are stuffs |
| an example whose `nda` stuff has `"concept": "native.Text"` | refused: the concept is neither the input's nor one refining it |
| an example whose `nda` content has `"url": "missing.pdf"`, no such file | refused: the reference names no file of the tree |
| an example whose structured input has a text field named `url` holding `site/index.html`, no such file | accepted: a `url` outside an image, a document or an audio is content |

## The `[dependencies]` Section

!!! note "Implementation status"
    Dependency declaration is committed design. This section is the contract implementations are brought into conformance with — the same forward-contract convention the [Library Crate Format](./library-crate.md#specification-status) uses for its unrealized sections. Conformance is asserted against this document as each piece lands.

Each entry in `[dependencies]` declares a dependency on another MTHDS package. The key is the **alias** — a `snake_case` identifier used in cross-package references (`->` syntax).

```toml
[dependencies]
docproc     = { address = "github.com/mthds/document-processing", version = "^1.0.0" }
scoring_lib = { address = "github.com/mthds/scoring-lib", version = "^0.5.0" }
```

### Dependency Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `address` | string | Yes | The dependency's package address. MUST follow the hostname/path pattern. |
| `version` | string | Yes | Version constraint for the dependency (see [Version Constraint Syntax](#version-constraint-syntax)). |
| `path` | string | No | Local filesystem path to the dependency, resolved relative to the manifest directory. For development-time workflows. |

### Alias Rules

- The alias (the TOML key) MUST be `snake_case`, matching `[a-z][a-z0-9_]*`.
- All aliases within a single `[dependencies]` section MUST be unique.
- The alias is used in cross-package references: `alias->domain.name`.

### The `path` Field

When `path` is set, the dependency is resolved from the local filesystem instead of being fetched via VCS. This supports development-time workflows where packages are co-located on disk, similar to Cargo's `path` dependencies or Go's `replace` directives.

- The path is resolved relative to the directory containing `METHODS.toml`.
- Local path dependencies are NOT resolved transitively — only the root package's local paths are honored.
- Local path dependencies are excluded from the lock file.

**Example:**

```toml
[dependencies]
scoring = { address = "github.com/mthds/scoring-lib", version = "^0.5.0", path = "../scoring-lib" }
```

### Version Constraint Syntax

Version constraints specify which versions of a dependency are acceptable.

| Form | Syntax | Example | Meaning |
|------|--------|---------|---------|
| Exact | `MAJOR.MINOR.PATCH` | `1.0.0` | Exactly this version. |
| Caret | `^MAJOR.MINOR.PATCH` | `^1.0.0` | Compatible release (same major version). |
| Tilde | `~MAJOR.MINOR.PATCH` | `~1.0.0` | Approximately compatible (same major.minor). |
| Greater-or-equal | `>=MAJOR.MINOR.PATCH` | `>=1.0.0` | This version or newer. |
| Less-than | `<MAJOR.MINOR.PATCH` | `<2.0.0` | Older than this version. |
| Greater | `>MAJOR.MINOR.PATCH` | `>1.0.0` | Newer than this version. |
| Less-or-equal | `<=MAJOR.MINOR.PATCH` | `<=2.0.0` | This version or older. |
| Equal | `==MAJOR.MINOR.PATCH` | `==1.0.0` | Exactly this version. |
| Not-equal | `!=MAJOR.MINOR.PATCH` | `!=1.0.0` | Any version except this one. |
| Compound | constraint `, ` constraint | `>=1.0.0, <2.0.0` | Both constraints must be satisfied. |
| Wildcard | `*`, `MAJOR.*`, `MAJOR.MINOR.*` | `1.*` | Any version matching the prefix. |

Partial versions are allowed: `1.0` is equivalent to `1.0.*`.

**Constraints are read as floors.** Version resolution follows [Minimum Version Selection](./namespace-resolution.md#version-resolution-strategy): the resolver selects the *lowest* version that satisfies every constraint declared for a package across the dependency graph. A declared constraint therefore states the minimum a dependent is known to work with — its floor — and the resolved version is, for plain floor constraints, the maximum of the declared floors. Upper bounds and exclusions still narrow the admissible set, but a newly published version is never adopted merely for being newer: it becomes eligible only when some manifest raises a floor to it.

## The `[exports]` Section

The `[exports]` section controls which pipes are visible to consumers of the package.

**Default visibility rules:**

- **Concepts are always public.** Concepts are vocabulary — they are always accessible from outside the package.
- **Pipes are private by default.** A pipe not listed in `[exports]` is an implementation detail, invisible to consumers.
- **A bundle's `main_pipe` is auto-exported.** A pipe a bundle header designates as its `main_pipe` is exported by virtue of being `main_pipe`, whether or not it also appears in `[exports]`. The export surface of a package is the union of `[exports]` and the main pipes its bundles declare.
- **The manifest's `main_pipe` is listed.** The `main_pipe` of the manifest's `[package]` section MUST appear in the `pipes` of a domain under `[exports]`. That listing exports it and says which domain's pipe it names (see [Main Pipe](#main-pipe)).

### Exports Table Structure

The `[exports]` section uses nested TOML tables that mirror the domain hierarchy. The domain path maps directly to the TOML table path:

```toml
[exports.legal]
pipes = ["classify_document"]

[exports.legal.contracts]
pipes = ["extract_clause", "analyze_nda", "compare_contracts"]

[exports.scoring]
pipes = ["compute_weighted_score"]
```

Each leaf table contains:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `pipes` | array of strings | Yes | Pipe codes that are public from this domain. Each entry MUST be a valid pipe code (`snake_case`). |

**Validation rules:**

- Domain paths in `[exports]` MUST be valid domain codes.
- Domain paths in `[exports]` MUST NOT start with a reserved domain segment (`native`, `mthds`, `pipelex`).
- A domain MAY have both a `pipes` list and sub-domain tables (e.g., `[exports.legal]` with `pipes` AND `[exports.legal.contracts]`).

### Standalone Bundles (No Manifest)

A `.mthds` file without a `METHODS.toml` manifest is a standalone bundle. It behaves as an implicit local package with:

- No dependencies (beyond native concepts).
- All pipes treated as public (no visibility restrictions).
- No package address (not distributable).

This preserves the "single file = working method" experience for learning, prototyping, and simple projects.

A method with no manifest is either a directory a caller hands over, whose method tree is rooted at that directory, or a `.mthds` file named alone, whose method tree is that one file and nothing else, so a file reference from it to any file beside it is refused. See [Method Tree: The Root](./method-tree.md#the-root).

## Package Directory Structure

A package is a directory containing a `METHODS.toml` manifest and one or more `.mthds` bundle files. The directory layout follows a progressive enhancement principle — start minimal, add structure as needed.

**Minimal package:**

```
my_tool/
├── METHODS.toml
└── main.mthds
```

**Full package:**

```
legal_tools/
├── METHODS.toml
├── methods.lock
├── general_legal.mthds
├── contract_analysis.mthds
├── shareholder_agreements.mthds
├── scoring.mthds
├── requirements.txt
├── funcs/
│   └── scoring.py
├── templates/
│   └── nda_report.html
├── README.md
└── LICENSE
```

**Rules:**

- `METHODS.toml` MUST be at the directory root, which is the root of the package's [method tree](./method-tree.md).
- `methods.lock` MUST be at the directory root, alongside `METHODS.toml`.
- `.mthds` files MAY be at the root or in subdirectories. A compliant implementation MUST load every `.mthds` file of the method tree, and only those: a bundle the [membership rule](./method-tree.md#the-membership-rule) excludes is not part of the package.
- Every file of the method tree belongs to the package and travels with it, whether a step reads it, such as a Python module or a template, or it is carried for people and agents, such as a `README.md`.
- A single directory SHOULD contain one package. A repository MAY host several packages in subdirectories — a **library repository** — in which case each package is identified by its own manifest, and a specific package is located by manifest identity, never by directory path (see [Distribution: Locating a Package Inside a Clone](../packages/distribution.md#locating-a-package-inside-a-clone)). A package in a directory below another package's root is out of that package's method tree, by the [membership rule](./method-tree.md#the-membership-rule)'s nested-package default, so packages never hold one another.
- The directory name is not part of the package's identity and MAY differ from the manifest `name` (see [Name](#name)).

## Manifest Discovery

When loading a `.mthds` bundle, a compliant implementation SHOULD discover the manifest by walking up from the bundle file's directory, or from the directory a caller hands over:

1. Check the current directory for `METHODS.toml`.
2. If not found, move to the parent directory.
3. Stop when `METHODS.toml` is found, an entry named `.git` of any kind is encountered (a directory, a file such as the one a submodule or a worktree holds, or a symbolic link, never followed), which is the entry that marks a nested repository under [the membership rule](./method-tree.md#the-membership-rule), or the filesystem root is reached.
4. If no manifest is found, the bundle is treated as a standalone bundle (no package).

The directory where discovery finds `METHODS.toml` is the root of the method's tree. When discovery finds none, the root is the directory handed over, or, for a `.mthds` file named alone, the tree is that one file (see [Method Tree: The Root](./method-tree.md#the-root)).

## Complete Manifest Example

```toml
[package]
name          = "nda_analyzer"
address       = "github.com/acme/legal-tools"
display_name  = "Legal Tools"
version       = "0.3.0"
description   = "Legal document analysis and contract review methods."
authors       = ["ACME Legal Tech <legal@acme.com>"]
license       = "MIT"
mthds_version = ">=14.0.0"
main_pipe     = "analyze_nda"
exclude       = ["drafts/"]
categories    = ["legal", "compliance"]
result_line   = "{{ output.clauses | length }} clauses reviewed"
examples      = ["examples/mutual-nda.json"]

[exports.legal]
pipes = ["classify_document"]

[exports.legal.contracts]
pipes = ["extract_clause", "analyze_nda", "compare_contracts"]

[exports.scoring]
pipes = ["compute_weighted_score"]
```
