---
description: "Complete validation checklist for MTHDS implementers — ordered by stage from TOML parsing through cross-package resolution."
---

# Validation Rules

This page consolidates all validation rules from the [Specification](../spec/mthds-format.md) into an ordered checklist for implementers. Rules are grouped by the stage at which they should be enforced.

A refusal is reported under a code of the [core error registry](../spec/error-registry.md): the rules below name the code where one is specific to them, and a fault of the method that no sharper code names is `method.schema_violation`. Each refusal is one item of the verdict's `errors`, and a run refused because its method does not validate is the problem `method.invalid`, carrying the same items ([Validating a bundle](../spec/protocol.md#validating-a-bundle)). The [Error Codes](../errors/index.md) page lists every `method.` code.

## Before Parsing: The Method Tree

Before any file is parsed, establish the [method tree](../spec/method-tree.md) the files come from:

- Find the root from what the caller handed over: the nearest directory at or above it holding `METHODS.toml`, else the directory handed over, else, for a `.mthds` file named alone, a tree of that one file.
- List the tree under the [membership rule](../spec/method-tree.md#the-membership-rule), with every pattern normalized to NFC, pruning excluded directories first, among them a nested repository or a nested package, meaning a directory below the root holding an entry named `.git` of any kind, whatever it holds, or its own `METHODS.toml`, and leaving out a run's inputs file, a regular file or a symbolic link named `inputs.json` or `inputs.toml` at any depth, while a directory of either name excludes nothing. Refuse a symbolic link or any other entry that is neither a regular file nor a directory, naming its path, unless the rule excludes it, and refuse in the same way a `.gitignore` file the listing reads whose bytes are not UTF-8, once a leading byte order mark is skipped. A package read from a cache is not listed again: its files are its tree as written.
- Normalize every name to NFC, and refuse a path that breaks the [tree path](../spec/method-tree.md#tree-paths) rules, two names equal after normalization, two paths that collide, or one colliding with a directory of another, under the Unicode full case folding the tree path rules define, and a path past the length bound, naming each path. A name the membership rule excludes is never checked, so an invalid one is excluded silently.
- When the tree arrives as a map of [file entries](../spec/method-tree.md#the-file-entry) rather than from a directory, refuse a key that is not a tree path, such as one not already in NFC, or that the membership rule could not admit, such as one whose last segment is `inputs.json` or `inputs.toml`; a key given twice in the map or inside an entry object; two keys that collide, or one colliding with a directory of another, judged only among the keys that are tree paths the membership rule could admit, reading a key given twice once, so a refused `inputs.json` never collides with `Inputs.json`; and, among those same keys alone, an entry failing the [entry checks](../spec/method-tree.md#the-file-entry), such as non-canonical Base64 or a `size` written with a fraction or an exponent, so a refused `inputs.json` is never refused for its entry as well, and, last and only for a map that breaks no other of these rules, a hash entry whose bytes the receiver does not hold.

## Stage 1: TOML Parsing

Before any MTHDS-specific validation, the file must be valid TOML.

- The file MUST be valid UTF-8-encoded TOML.
- A `.mthds` file MUST have the `.mthds` extension.
- `METHODS.toml` MUST be named exactly `METHODS.toml`.
- `methods.lock` MUST be named exactly `methods.lock`.

## Stage 2: Bundle Structural Validation

After parsing TOML into a dictionary, validate the bundle structure:

1. `domain` MUST be present.
2. `domain` MUST be a valid domain code: one or more `snake_case` segments (`[a-z][a-z0-9_]*`) separated by `.`.
3. `main_pipe`, if present, MUST be `snake_case` and MUST reference a pipe defined in the same bundle.
4. Concept codes MUST be `PascalCase` (`[A-Z][a-zA-Z0-9]*`).
5. Concept codes MUST NOT match any native concept code (`Dynamic`, `Text`, `Image`, `Document`, `Audio`, `Html`, `TextAndImages`, `Number`, `YesNo`, `Choice`, `Rating`, `Date`, `Time`, `Page`, `JSON`, `SearchResult`, `Transcript`, `TranscriptSegment`, `Anything`, `Composite`).
6. Pipe codes MUST be `snake_case` (`[a-z][a-z0-9_]*`).
7. Input names MUST be plain `snake_case` identifiers (`[a-z][a-z0-9_]*`), never dotted. Any other input name MUST be rejected, and the refusal SHOULD be reported as `method.identifier_invalid`.
8. `refines` and `structure` MUST NOT both be set on the same concept.
9. A concept's `unit`, if present, MUST be a [unit identifier](../spec/mthds-format.md#units), and the concept MUST refine `Number`, directly or through its chain. A fault is reported as `method.contract_fact_invalid`.
10. A concept's `file_formats`, if present, MUST be a non-empty array of distinct [format tokens](../spec/mthds-format.md#file-formats), and the concept MUST refine `Document`, `Image` or `Audio`, directly or through its chain. Each token MUST be one its file class takes: image formats on an image concept, audio formats on an audio concept, and document or image formats on a document concept. Once the refinement chain resolves, each token MUST also be in the effective `file_formats` of the concept it refines, when that concept has any, since a list only narrows the one it replaces. A fault is reported as `method.contract_fact_invalid`, with the reason `malformed` for the list, `inapplicable` for the concept or a token, and `contradictory` for a token its base excludes.

## Stage 3: Concept Field Validation

For each field in a concept's `structure`:

1. `description` MUST be present.
2. If `type` is omitted, `choices` MUST be non-empty.
3. `type = "dict"` requires both `key_type` and `value_type`.
4. `type = "concept"` requires `concept_ref` and forbids `default_value`.
5. `type = "list"` with `item_type = "concept"` requires `item_concept_ref`.
6. `concept_ref` MUST NOT be set unless `type = "concept"`.
7. `item_concept_ref` MUST NOT be set unless `item_type = "concept"`.
8. `default_value` type MUST match the declared `type`.
9. If `choices` is set and `default_value` is present, `default_value` MUST be one of the option values `choices` declares.
10. Field names MUST NOT start with `_`.
11. Each option of `choices` MUST be a string or an option table carrying a non-empty `value` and only `label`, `description` (each a non-empty string) and `tone` (`positive`, `caution`, `negative` or `neutral`). An option table MUST NOT share its value with another option, and no two options share a label. An empty string option, or two string options sharing a value, are accepted with a `method.choice_option_dubious` warning (see [Choice Options](../spec/mthds-format.md#choice-options)).
12. Each [contract fact](../spec/mthds-format.md#contract-facts) MUST apply to the field's value class — bounds, `unit` and `aggregate` to a number-valued field, lengths, `pattern` and `format` to a text-valued field, `examples` to a text-, number-, date- or time-valued field, `file_formats` to a file-valued field, one whose concept is or refines `Document`, `Image` or `Audio` — and a field of no value class, such as a `list`, `dict`, `boolean` or enumeration field, carries none.
13. Numeric bounds MUST be finite numbers, integers on an `integer` field; `minimum` and `exclusive_minimum` MUST NOT both be set, nor `maximum` and `exclusive_maximum`; the range MUST hold at least one value. `min_length` and `max_length` MUST be integers of at least 0, `min_length` not above `max_length`, and lengths count Unicode code points. `pattern` MUST compile as an ECMA-262 regular expression, be written with at most 4,096 code points, and hold at most 10,000 positions once each counted repetition is written out at its lower count, every character of its source counting one position, anchors and operators included, a backslash with the character after it one, and a character class as many as the characters it is written with, as [Contract Facts](../spec/mthds-format.md#contract-facts) counts them. `format` MUST be one of the [formats](../spec/mthds-format.md#formats), `unit` a [unit identifier](../spec/mthds-format.md#units), and `aggregate` `sum` or `average`. `file_formats` MUST be a non-empty array of distinct [format tokens](../spec/mthds-format.md#file-formats), each one the field's file class takes and, when the field's concept has effective `file_formats`, one they hold.
14. Every example, and a `default_value`, MUST satisfy the field's type and constraints. `examples` MUST NOT be set beside `choices`.

Rules 11 to 14 are reported as `method.contract_fact_invalid`.

## Stage 4: Pipe Type-Specific Validation

Each concrete pipe type has specific rules. A typeless `[pipe.<code>]` section is valid only when it is a contract-only signature containing `description`, optional `inputs`, required `output`, optional `signature_for` (when present, one of the concrete `PipeType` values), and no implementation fields.

**PipeLLM:**

- All prompt and system_prompt variables MUST have matching inputs.
- All inputs MUST be referenced in prompt or system_prompt, or in `output_filename` when the output is file-valued.
- A prompt or system_prompt variable MUST NOT reach an `Audio`, single or a list. The refusal SHOULD be reported as `method.schema_violation`, its `field_path` the template field and its `finding` naming the variable and pointing to PipeTranscribe (see [No model listens to audio through a template](../spec/mthds-format.md#no-model-listens-to-audio)). The same holds for the templates of PipeImgGen, PipeSearch, PipeJudge and PipeSpeechGen.

**PipeStructure:**

- `inputs` MUST contain exactly one entry.
- The single input concept MUST be `Text` or a concept that refines `Text`, or `Document` or a concept that refines `Document`. An image input is rejected.
- `output` MUST NOT be `Text` and MUST NOT be a concept that refines `Text`.
- With a `Text` input, `output` MAY use multiplicity (`Foo`, `Foo[]`, `Foo[N]`), and `table`, `sheet_range` and `row_field` MUST NOT be present.
- With a `Document` input, the input MUST NOT use multiplicity, `output` MUST use variable multiplicity (`Foo[]`), and `model` MUST NOT be present.
- With a `Document` input, `table` and `sheet_range` MUST NOT both be present, and `sheet_range`, when present, MUST be a table whose only keys are among `sheet`, a string, and `header_row`, an integer of at least `1`. Both keys are optional, so `sheet_range = {}` is valid.
- With a `Document` input, the output concept MUST have a structure: a concept declared with neither `structure` nor `refines`, `Dynamic`, `Anything`, `Composite`, or a concept refining one of them, is rejected.
- With a `Document` input, every field of the output concept MUST be of type `text`, `integer`, `number`, `boolean`, `date` or `datetime`, or an enumeration field declared with `choices`.
- With a `Document` input, `row_field`, when present, MUST name a field of the output concept whose type is `integer` or `number`.
- These rules read the input concept and the output concept's fields, so they apply once those concept references resolve. What the file holds, its format, its Tables, named ranges and worksheets, the range a `sheet_range` finds and its column headers, is checked when the step runs, not at validation (see [Reading a Spreadsheet](../spec/mthds-format.md#reading-a-spreadsheet)).

**PipeFunc:**

- `function_name` MUST be present and, once normalized to NFC, MUST be an import path holding at least one dot, each dot-separated segment a Python identifier that is not a keyword and that NFKC normalization leaves unchanged, so a segment holding a ligature such as `ﬁ` or a fullwidth letter is rejected.
- Given the method tree, the module path, everything before the last dot, MUST name a module of the tree: `<module path>.py` or `<module path>/__init__.py`, each dot read as `/`, and not both. See [PipeFunc](../spec/mthds-format.md#operator-pipefunc).

**PipeImgGen:**

- `prompt` MUST be present.
- All prompt and negative_prompt variables MUST have matching inputs.
- All inputs MUST be referenced in prompt, negative_prompt or `output_filename`.

**PipeExtract:**

- `inputs` MUST contain exactly one entry.
- `output` MUST be `"Page[]"`.
- `page_views_dpi`, if present, MUST be an integer of at least `1`.

**PipeSearch:**

- `prompt` MUST be present.
- All prompt variables MUST have matching inputs.
- All inputs MUST be referenced in prompt.
- `output` MUST be `SearchResult` or a concept that refines `SearchResult`.

**PipeJudge:**

- `prompt` MUST be present and non-empty.
- Exactly one of `question` or `questions` MUST be present. A pipe carrying neither is rejected, and the message SHOULD say that `prompt` holds the evidence and the question is written in `question`.
- `question`, and the `question` of every entry of `questions`, MUST be non-empty.
- All prompt and question variables MUST have matching inputs.
- All inputs MUST be referenced in `prompt` or in a question.
- A question variable MUST NOT reach an `Image` or a `Document`, single or a list; only `prompt` presents files.
- A prompt variable or a question variable MUST NOT reach an `Audio`, single or a list.
- `options` and `levels` MUST NOT both be present on one question. `options` MUST hold at least two entries with non-empty keys. `levels` MUST hold at least two levels, each a non-empty string or a table carrying a non-empty `label`, a non-empty `description` or both and no other key; either every level carries a `label` or none does, and no two labels of one scale are equal.
- `criteria` and `threshold` MUST NOT be present beside `options` or `levels`. `criteria` MUST carry both `yes` and `no`, each non-empty, and no other key; a table declaring one side is rejected, and the message SHOULD suggest writing the missing side as the complement of the other. `threshold` MUST be strictly between 0 and 1.
- With `question`, `output` MUST be `YesNo` (no `options` or `levels`), `Choice` (`options`) or `Rating` (`levels`), or a concept that refines it, and MUST NOT use multiplicity brackets.
- With `questions`, there MUST be at least one question, each key a valid structure field name, and each question table MUST carry `question` and only `options`, `levels`, `criteria` and `threshold` beside it; those four MUST NOT be present on the pipe itself. `output` MUST be a structured concept without multiplicity brackets whose fields are exactly the question names, each declared `type = "concept"` with a `concept_ref` naming the verdict native of its question's kind or a concept that refines it.

**PipeTranscribe:**

- `inputs` MUST contain exactly one entry, `Audio` or a concept that refines it, without multiplicity brackets.
- `output` MUST be `Transcript` or `Text`, or a concept that refines one of them, without multiplicity brackets.
- `language`, if present, MUST be a non-empty BCP 47 language tag.
- `vocabulary`, if present, MUST hold at least one entry, each a non-empty string.
- `speakers = true` MUST NOT be present when `output` is `Text` or refines it.
- When the implementation knows the resolved model, `speakers = true` on a model that cannot tell speakers apart, and a `vocabulary` the model cannot take, MUST be rejected before any run, and SHOULD be reported as `model.capability_unsupported` (see [PipeTranscribe](../spec/mthds-format.md#operator-pipetranscribe)).
- With `speakers = true`, a model response that leaves a segment without a speaker is found only at run time, not at validation: the step fails rather than having a speaker invented, and SHOULD report `model.speaker_missing`.

**PipeSpeechGen:**

- `text` MUST be present and non-empty.
- All `text` variables MUST have matching inputs.
- All inputs MUST be referenced in `text` or `output_filename`.
- A `text` variable MUST NOT reach an `Image`, a `Document` or an `Audio`, single or a list.
- `output` MUST be `Audio` or a concept that refines it, without multiplicity brackets.
- `voice`, if present, MUST be a non-empty string; `speed`, if present, MUST be a number from `0.5` to `2`, both included; `output_format`, if present, MUST be `mp3`, `wav` or `ogg_opus`. The same `voice` and `speed` rules hold in an inline `SpeechGenSetting`.
- When the implementation holds the list of voices of the resolved model, a `voice` outside it MUST be rejected before any run, and SHOULD be reported as `model.capability_unsupported`; an implementation holding no such list accepts the voice (see [PipeSpeechGen](../spec/mthds-format.md#operator-pipespeechgen)).
- When the implementation knows the file formats the resolved model writes, an `output_format` outside them SHOULD be rejected before any run, and reported as `model.capability_unsupported`, unless the implementation converts the model's audio to that format.

**PipeCompose:**

- Exactly one of `template` or `construct` MUST be present.
- `output` MUST NOT use multiplicity brackets (`[]` or `[N]`).
- All template/construct variables MUST have matching inputs.
- All inputs MUST be referenced in the template, or in construct mode by a `from` path or a field template, nested constructs included, or in `output_filename` when the output is file-valued.
- A construct's `from` path whose root is an optional (`?`) input MUST NOT feed a `required` field, and MUST NOT carry `list_to_dict_keyed_by` whatever field it feeds, or be rejected as `method.optional_unhandled` with the site `construct_field`. The check reads the input's declaration, and covers nested constructs, each nested field being judged against the structure of the concept its parent field names (see [Construct Mode](../spec/mthds-format.md#construct-mode)).
- A construct's field templates, nested constructs included, MUST guard each reference to an optional input, or be rejected as `method.optional_unhandled` with the site `template`.
- A construct's `from` path whose root is an input declared `X?[]` MUST NOT appear, whatever field it feeds, or be rejected as `method.optional_unhandled` with the site `construct_field`.

**PipeSequence:**

- `steps` MUST have at least one entry.
- `nb_output` and `multiple_output` MUST NOT both be set on the same step. Beside `batch_over`, either one is accepted and has no effect (see [What a Batch Takes and Returns](../spec/mthds-format.md#what-a-batch-takes-and-returns)).
- `batch_over` and `batch_as` MUST either both be present or both be absent.
- `batch_over` and `batch_as` MUST NOT be the same value.
- A dotted `batch_over` MUST follow the [path grammar](../spec/mthds-format.md#path-grammar), or the step is rejected as `method.binding_step_invalid`. Its walk MUST derive a list, and one deriving a single value is reported as a `batch_over` naming a value that is not a list (see [Dotted `batch_over`](../spec/mthds-format.md#dotted-batch_over)).
- A step MUST carry exactly one of `pipe` and `from`. A step carrying both is rejected as `method.binding_step_invalid`, and a step carrying neither, such as `{ result = "x" }`, is rejected by the schema as `method.schema_violation`, since no sharper code names it.
- A binding step (one carrying `from`) MUST carry `result` and MUST NOT carry `nb_output`, `multiple_output`, `batch_over` or `batch_as`. Its `result` MUST take the form of a plain input name ([Stage 2](#stage-2-bundle-structural-validation), rule 7), and its `from` MUST follow the [path grammar](../spec/mthds-format.md#path-grammar). Each of these faults is `method.binding_step_invalid`.
- A binding step's path MUST be walkable through the declared structures, or the step is rejected as `method.field_path_unresolved`. The walk starts from the concept and multiplicity of the latest value stored under the root's name before the step, in step order, and from those the sequence's `inputs` declare only when no earlier step stored that name (see [The Concept of the Result](../spec/mthds-format.md#the-concept-of-the-result)).
- A pipe step's `result` and `batch_as` are stored names, and each MUST take the form of a plain input name ([Stage 2](#stage-2-bundle-structural-validation), rule 7), as a binding step's `result` does. The schema rejects a name in any other form, such as `Pages` or `a.b`, and the refusal SHOULD be reported as `method.identifier_invalid` (see [Stored Names](../spec/mthds-format.md#stored-names)).
- A pipe step's plain `batch_over` MUST NOT start with `_bound_`, a prefix reserved for the private names under which an implementation binds a dotted `batch_over`. The schema rejects such a name, and the refusal SHOULD be reported as `method.identifier_invalid`.
- The pipe of a step carrying `batch_over` MUST declare the input named by `batch_as` as one value. One declaring it as a list, `X[]` or `X[N]`, whatever the concept, is rejected before any run, and the refusal SHOULD be reported as `method.input_concept_mismatch`. A pipe that does not declare that input at all is rejected before any run too, and the refusal SHOULD be reported as `method.wiring_invalid` (see [What a Batch Takes and Returns](../spec/mthds-format.md#what-a-batch-takes-and-returns)).
- The multiplicity of `output` MUST fit what the last step gives: a single output fits only a single value, `X[]` fits `X[]`, `X[N]` and, within the limits of the next rule, a single value, and `X[N]` fits only the same `N`. A pipe step gives the output its pipe declares, with the multiplicity its `nb_output` or `multiple_output` asks for when it carries one, a step carrying `batch_over` gives an open list, and a binding step gives what its path derives. A sequence breaking the rule is rejected before any run, and the refusal SHOULD be reported as `method.output_multiplicity_mismatch`, whose `pipe` is the sequence. The rule applies once the last step's reference resolves (see [PipeSequence](../spec/mthds-format.md#controller-pipesequence)).
- A single value fulfils an `output` declared as an open list, `X[]`, and the run then gives a list of one item. It MUST be refused when it is a single `Anything` or `Dynamic`, or when it may be absent, because it carries `?` or `??`, because its step may be skipped, or because its binding may reach nothing. The refusal SHOULD be reported as `method.output_multiplicity_mismatch`. A step that gives an open list, `X[]`, fits even when it may be skipped, since its output is then an empty list (see [A Single Value for a Declared List](../spec/mthds-format.md#a-single-value-for-a-declared-list)).
- The result of a step carrying `batch_over` is typed as an open list of the concept its pipe declares as its output, whether that pipe gives one value or a list, and [the rules on lists with gaps](#lists-with-gaps) say whether it may have gaps.

**PipeParallel:**

- `branches` MUST have at least one entry.
- Every branch MUST be a pipe step. A binding step in `branches` is rejected as `method.binding_step_invalid`.
- A branch MUST NOT carry a dotted `batch_over`, which is a binding followed by a batch, and one that does is rejected as `method.binding_step_invalid`. A plain `batch_over` on a branch is allowed (see [Dotted `batch_over`](../spec/mthds-format.md#dotted-batch_over)).
- A branch's `result` and `batch_as` MUST take the form of a plain input name, and its plain `batch_over` MUST NOT start with the reserved prefix `_bound_`. A branch that breaks either rule is rejected as `method.identifier_invalid`, as on a sequence step.
- A branch carrying `batch_over` follows the same two rules as a sequence step carrying it: its pipe MUST declare the input named by `batch_as` as one value, and its result is typed as an open list, which may have gaps.
- `output` MUST be `Composite` or a structured concept.
- `output` MUST NOT use multiplicity brackets (`[]` or `[N]`).
- For structured output, required fields MUST be produced by matching branch `result` names and branch output concepts MUST be compatible with the corresponding fields.

**Optionality:**

- Presence markers (`?`, `??` and `!`) MAY appear only on pipe `inputs` and `output`, at most one on each reference. A marker that breaks this rule or one of the next three, `X?[]` on a pipe that cannot use it included, SHOULD be reported as `method.optional_marker_invalid`.
- Presence markers MUST NOT be combined with multiplicity brackets, on either side of them, except as `X?[]`, on the pipes that can use it (see [Where `X?[]` May Be Declared](../spec/mthds-format.md#where-gaps-may-be-declared)).
- `!` MUST NOT appear on `output`.
- `??` MUST NOT appear on an input.
- A `PipeCondition` that can resolve to `continue` MUST declare its output `?` or `??`. A list is never absent, so a list output cannot be declared by such a condition.
- A template-rendering pipe MUST guard references to declared-optional inputs.
- A maybe-absent `PipeParallel` branch MUST NOT feed a required structured output field.

**Lists with gaps:**
{ #lists-with-gaps }

These rules follow the declarations through a method, and never look at what a run would give (see [Lists With Gaps](../spec/mthds-format.md#lists-with-gaps)):

- Each list a step, a branch or a batch gives is taken to have no gaps, to have ordinary gaps, or to **hold failed items**, by the table of [which lists may have gaps](../spec/mthds-format.md#which-lists-may-have-gaps). Carry that as one more property of the type of a stored value, beside its concept and its multiplicity.
- A list that may hold failed items MUST NOT be given by a `PipeSequence`, a `PipeBatch` or a `PipeCondition` that does not declare it `X?[]`, except by a `PipeCondition` declaring a single `Anything` or `Dynamic`, and MUST NOT feed a field of the structure a `PipeParallel` assembles. The refusal SHOULD be reported as `method.optional_unhandled`, with the site `sequence_step`, `batch_result`, `condition` or `parallel_branch`.
- A list that has no gaps or ordinary ones MAY be given under either declaration.
- Any open list MAY be handed to an input declared `X[]` or `X?[]`, whatever gaps it has.
- A batch MAY run over a list with gaps, whatever marker the batched pipe puts on its item.
- A template reading an input declared `X?[]` MUST guard each read of a field of an item, by whatever route it reaches the item, or be rejected as `method.optional_unhandled` with the site `template` (see [Lists With Gaps in Templates](../language/optionality.md#lists-with-gaps-in-templates)).

**PipeCondition:**

- Exactly one of `expression_template` or `expression` MUST be present.
- `outcomes` MUST have at least one entry.
- An outcome written as a table, in `outcomes` or as `default_outcome`, MUST carry `pipe` and only `label`, `description` (each a non-empty string) and `tone`. No two outcomes of one PipeCondition carry the same `label` (see [Outcome Labels](../spec/mthds-format.md#outcome-labels)).
- The multiplicity of `output` MUST fit the output of every pipe the condition can run, those of `outcomes` and of `default_outcome`: a single output fits only single outputs, `X[]` fits `X[]`, `X[N]` and, within the limits of the next rule, a single output, `X[N]` fits only the same `N`, and a single `Anything` or `Dynamic` fits any. `fail` and `continue` run no pipe and are not compared, and `?` and `??` are compared only by the next rule. A condition breaking the rule is rejected before any run, and the refusal SHOULD be reported as `method.output_multiplicity_mismatch`, whose `pipe` is the condition. The rule applies once the pipe references resolve (see [PipeCondition](../spec/mthds-format.md#controller-pipecondition)).
- A pipe giving a single value fulfils an `output` declared as an open list, `X[]`, and a run taking its outcome then gives a list of one item. It MUST be refused when its output is a single `Anything` or `Dynamic`, or may be absent, because it carries `?` or `??` or because the pipe may be skipped. The refusal SHOULD be reported as `method.output_multiplicity_mismatch`. A pipe that gives an open list, `X[]`, fits even when it may be skipped, since its output is then an empty list (see [A Single Value for a Declared List](../spec/mthds-format.md#a-single-value-for-a-declared-list)).

**Every pipe:**

- `activity`, if present, MUST be a non-empty string with no line break, and a contract-only signature MUST NOT carry it (see [What a Run Shows](../spec/mthds-format.md#what-a-run-shows)).
- `action`, if present, MUST be a non-empty string with no line break, and a contract-only signature MUST NOT carry it (see [What a Step Does](../spec/mthds-format.md#what-a-step-does)).
- A pipe's `hints`, if present, MUST be a table of strings, and a contract-only signature MUST NOT carry it. An unknown key, an unknown `stage`, `task`, `focus` or `stakes` word, or a value key such as `intent` on a pipe is accepted, preserved and SHOULD be reported as the warning `method.hint_invalid` (see [The Pipe Vocabularies](../spec/intent-hints.md#the-pipe-vocabularies)).
- `output_filename`, if present, MUST sit on an operator whose output is `Image`, `Document` or `Audio`, or refines one of them, MUST parse as a Jinja2 template, MUST read only declared inputs, and MUST guard each reference to an optional input with a `{% if %}` block or an inline conditional, or be rejected as `method.optional_unhandled` with the site `template`. It counts among the fields that read a pipe's inputs (see [Naming Produced Files](../spec/mthds-format.md#naming-produced-files)).
- An expanded input slot MAY carry `description`, a non-empty string, on any slot. Contract facts other than `file_formats` MAY sit only on a slot whose concept is text-, number-, date- or time-valued, under the rules of Stage 3, and never `aggregate`; on any other slot, a file-valued one or one of no value class, they are rejected as `method.contract_fact_invalid` with the reason `not_value_slot`. `choices` MAY sit only on a text-valued slot: on a number-, date- or time-valued slot it is rejected with the reason `inapplicable`, and on a slot of no value class with the reason `not_value_slot`. Beside `choices`, a slot sets none of `min_length`, `max_length`, `pattern`, `format` and `examples`, reported with the reason `inapplicable` (see [Input slot declarations](../spec/mthds-format.md#input-slot-declarations)). `file_formats` MAY sit only on a slot whose concept is `Document`, `Image` or `Audio` or refines one of them, under the rules of Stage 3, and is rejected with the reason `inapplicable` on any other slot, one of no value class included; `choices` on such a file-valued slot is rejected with the reason `not_value_slot`. A slot's own `file_formats` MUST hold only formats its concept's effective `file_formats` hold, when the concept has any, or be rejected with the reason `contradictory`.
- A step that names the format of the file it writes, PipeImgGen's or PipeSpeechGen's `output_format` and, on an implementation that provides it, PipeDocGen's `format`, MUST name a format its output concept's effective `file_formats` hold, when it has any, `ogg_opus` naming `ogg`. A PipeDocGen's `template_input` slot's effective `file_formats`, when it has any, MUST hold the step's `format`. A fault is reported as `method.contract_fact_invalid` with the fact `file_formats` and the reason `contradictory` (see [File Formats](../spec/mthds-format.md#file-formats)).

**PipeBatch:**

- `input_list_name` MUST be a plain input name.
- `input_list_name` MUST be in `inputs`.
- `input_item_name` MUST NOT be empty.
- `input_item_name` MUST NOT equal `input_list_name`.
- `input_item_name` MUST NOT equal any key in `inputs`.
- `input_item_name` MUST take the form of a plain input name, and one that does not is rejected as `method.identifier_invalid`, which the schema catches (see [Stored Names](../spec/mthds-format.md#stored-names)).
- The branch pipe MUST declare the input named by `input_item_name` as one value. One declaring it as a list, `X[]` or `X[N]`, whatever the concept, is rejected, and the refusal SHOULD be reported as `method.input_concept_mismatch`. A branch pipe that does not declare that input at all is rejected too, and the refusal SHOULD be reported as `method.wiring_invalid` (see [What a Batch Takes and Returns](../spec/mthds-format.md#what-a-batch-takes-and-returns)).
- The input named by `input_list_name` MUST be a list, `X[]`, `X?[]` or `X[N]`, of a concept the branch pipe accepts as its item. A single value or another concept is rejected, and the refusal SHOULD be reported as `method.input_concept_mismatch`.
- `output` MUST be an open list, `X[]` or `X?[]`, where `X` is the concept the branch pipe declares as its output or one that concept refines. A single value or a fixed count is rejected and SHOULD be reported as `method.output_multiplicity_mismatch`, and another concept as `method.output_concept_mismatch`.
- `output` MUST be `X?[]` when the result may hold failed items, as when the branch pipe declares `X??` (see [the rules on lists with gaps](#lists-with-gaps)).
- In the rules above on concepts, an item or an `output` declared as `Anything` or `Dynamic` accepts any concept, and a list input or a branch pipe's output declared as `Dynamic` is accepted whatever concept is expected. The rules on lists and counts hold for both (see [PipeBatch](../spec/mthds-format.md#controller-pipebatch)).

The rules of a batch read the declarations of the batched pipe, so they apply once the pipe reference resolves.

## Stage 5: Reference Validation (Bundle-Level)

Within a single bundle:

- Bare concept references MUST resolve to: a native concept, a concept in the current bundle, or a concept in the same domain (same package).
- Bare pipe references MUST resolve to: a pipe in the current bundle, or a pipe in the same domain (same package).
- Domain-qualified references MUST resolve within the current package.
- Cross-package references (`->` syntax) are deferred to package-level validation.

## Stage 6: Manifest Validation

For `METHODS.toml`:

1. `[package]` section MUST be present.
2. `name` MUST be present, `snake_case`, and 2–25 characters.
3. `address` MUST match the pattern `^[a-zA-Z0-9._-]+\.[a-zA-Z0-9._-]+/[a-zA-Z0-9._/-]+$`.
4. `version` MUST be valid semver.
5. `description` MUST NOT be empty.
6. `main_pipe`, if present, MUST be a valid `snake_case` pipe code, and MUST be listed in the `pipes` of a domain under `[exports]`. A manifest whose `main_pipe` no domain lists is refused as `method.package_invalid` (see [Main Pipe](../spec/manifest-format.md#main-pipe)).
7. All dependency aliases MUST be unique and `snake_case`.
8. All dependency addresses MUST match the hostname/path pattern.
9. All dependency version constraints MUST be valid.
10. Domain paths in `[exports]` MUST be valid domain codes and MUST NOT use reserved domains (`native`, `mthds`, `pipelex`).
11. All pipe codes in `[exports]` MUST be valid `snake_case`.
12. `exclude`, if present, MUST be an array of strings, none holding a line break.
13. `categories`, if present, MUST be an array of strings, each matching `^[a-z0-9]+(-[a-z0-9]+)*$`. A repeated entry and a value the implementation does not know are not errors.
14. `result_line`, if present, MUST be a non-empty Jinja2 template whose free variables, the names it does not bind itself by `for` or `set` or as the `loop` variable, all have the root `output`, and requires `main_pipe` (see [Result Line](../spec/manifest-format.md#result-line)).
15. `examples`, if present, MUST be an array of strings, and requires `main_pipe`. Given the tree, each entry MUST name a file of it holding a valid set of flat inputs for the main pipe (see [Example Inputs](../spec/manifest-format.md#example-inputs)).

## Stage 7: Package-Level Validation

After loading all bundles and resolving dependencies:

1. Bundles MUST NOT declare a domain starting with a reserved segment.
2. Cross-package references MUST reference known dependency aliases.
3. Cross-package pipe references MUST target pipes exported by the dependency — diagnosed at validation time, never silently filtered at load time.
4. Exported pipes MUST exist in the scanned bundles.
5. Same-domain concept and pipe code collisions across bundles (within one package) are errors.
6. Every [file reference](../spec/method-tree.md#file-references), normalized to NFC, MUST resolve, lexically and inside the tree, to a file of the tree, and a reference that does not is refused by the first step of the resolution that fails: as malformed, such as an absolute one, as not a tree path, such as an empty one, as leaving the tree, or as not in the tree, naming a file the tree does not hold, a directory of the tree or its root. A reference refused as not in the tree names the reference and the path it resolved to, `.` for the root, and the rule that excluded the file when one did. A URL in a template that names a scheme, holds an authority or has no path is not a file reference, and is left as written.
7. Every `PipeFunc`'s module MUST be a module of its tree, as Stage 4 states.
8. A `requirements.txt` at the root MUST hold only blank lines, comments and PEP 508 requirements with no URL, and no option (see [`requirements.txt`](../spec/method-tree.md#python-dependencies-requirementstxt)).

## Stage 8: Lock File Validation

For `methods.lock`:

1. Each entry's `version` MUST be valid semver.
2. Each entry's `digest` MUST match `sha256:[0-9a-f]{64}`. An entry carrying a `hash` field predates tree digests: refuse the lock with a message saying that `lock` regenerates it, and verify nothing.
3. Each entry's `fingerprint` MUST be a 64-character lowercase hex digest.
4. Each entry's `source` MUST start with `https://` and end with `.git`.
5. Each entry's `commit` MUST be a 40-character lowercase hex digest.
