# Changelog

## [Unreleased]

**Next release: v14.0.0 · MTHDS standard 14.0.0 · MTHDS Protocol 2.1.0**

### Added

- **Lists with gaps, `X?[]`** (`spec/mthds-format.md`, `language/optionality.md`, `language/pipes-controllers.md`, `language/pipes-operators.md`, `implementers/validation-rules.md`, `implementers/runtime.md`): a list whose items may be absent, each missing item keeping its place with the reason it is missing. A PipeSequence, a PipeBatch, a PipeCondition and a contract-only signature may declare it on their output, and every controller, PipeFunc, a signature and the operators that read their inputs through templates may declare it on an input. A pipe declaring `X[]` reads the items that exist, one declaring `X?[]` reads the gaps too, and a batch runs its pipe on a gap as on an absent value, so several batches in a row keep the same positions. `X[]?`, `X?[N]`, `X![]` and `X??[]` stay refused as `method.optional_marker_invalid`, the last with the advice to write `??` on the pipe the batch runs.
- **A batch tolerates the failure of its items** (`spec/mthds-format.md`, `language/optionality.md`, `implementers/runtime.md`): a batch may run a pipe declared `X??`, which v13.0.0 refused, and gives an `X?[]`. It fails with the problem of the first failed item when at least one item failed and none succeeded.
- **The error registry says which codes stop a batch** (`spec/error-registry.md`, `spec/openapi/mthds-error-registry.yaml`): an entry may state `stops_batch`, `false` unless stated and allowed to be `true` only on a `tolerable` code. `account.quota_exhausted` and `provider.quota_exhausted` state it. Once an item failed with such a code, a batch starts no other item and lets the running ones finish.
- **The absence kind `not_attempted`, and gaps on the wire** (`spec/cli-io-contract.md`): a gap is written as an absence document in the slot of the missing item, and an item that a stopped batch never started has the kind `not_attempted`. A caller may send a list with gaps for an input declared `X?[]`, and the run records each as `not_provided`, with the reason the caller gave.
- **Guards for the items of a list** (`language/optionality.md`, `implementers/validation-rules.md`): in a template, a gap is false and prints its reason, and a read of a field of an item that may be a gap needs a guard, or is refused as `method.optional_unhandled` with the site `template`.

### Changed

- **A batch keeps the place of an item without a result (Breaking)** (`spec/mthds-format.md`, `language/optionality.md`, `implementers/runtime.md`): the list a batch stores has one slot per item, where an absent result was dropped. A pipe reading the list as `X[]`, and a sequence or a PipeBatch giving it as `X[]`, see the same items as before. A later batch over that list now runs its pipe on the gaps too: it is skipped when it declares its item without a marker, and it runs when it declares the item `?`.
- **A tolerated failure behind a missing item fails the pipe that gives the list as `X[]`, not the batch (Breaking)** (`spec/mthds-format.md`, `implementers/runtime.md`): when an item is absent because of a failure that a pipe further down tolerated, the batch goes on and keeps a gap, and the failure is raised where the list leaves a PipeSequence or a PipeBatch declared `X[]`, or feeds a field of the structure a PipeParallel assembles. It is raised whenever the failure happened, so a batch whose items were all skipped, because a value they read is absent after a tolerated failure, no longer gives an empty list there. Declare the output `X?[]` to give the list with its gaps, or the value `?` on the batched pipe to handle its absence.
- **A list that may hold failed items is declared `X?[]` where it leaves a pipe** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `spec/openapi/mthds-error-registry.yaml`): a PipeSequence, a PipeBatch or a PipeCondition that gives one under `X[]`, a PipeParallel that puts one in a field of its structure, and a construct field that reads an input declared `X?[]`, are refused as `method.optional_unhandled`. The site `batch_result` now names a PipeBatch whose result may hold failed items while its output is not `X?[]`.
- **The pipe contracts and the form descriptors state `optional_items` for a list with gaps** (`spec/pipe-io-contracts.md`, `spec/input-form-descriptor.md`, `spec/output-form-descriptor.md`): the contract of an input or an output declared `X?[]` carries `optional_items: true`, and so does the `list` node of its form descriptor. The `items` of such an input's JSON Schema accept a value or an absence document. A producer never writes the member as `false`, and a consumer reads a contract without it as `false`, so the contracts and descriptors of a method that declares no `X?[]` are unchanged. These are closed shapes, so a consumer that refuses members it does not know refuses those of an `X?[]` until it follows.

## [v13.0.0] - 2026-12-27

**MTHDS standard 13.0.0 · MTHDS Protocol 2.1.0**

### Added

- **Default readings** (`spec/default-readings.md`, `spec/intent-hints.md`, `language/pipes-operators.md`): the standard now defines how a method reads where its hints are silent, where it left that to each consumer's own defaults: each step's stage, task, focus and stakes, read per site, a pipe at one place in the main pipe's tree addressed by a site path a runtime's invocation path maps onto; each method input's role, the first-file-input and read-alike rules included; each value's standing, `deliverable`, `finding` or `working`; and the subject's thread. Every reading carries its source, `stated` by a hint or `derived` by a named rule, a stated hint overrides any derived reading, and stakes are never derived. A consumer that presents one of these readings must now present the one the standard defines rather than its own; how it presents it, and an input's weight, folding and layout, stay its own. A method has no entry when no run or consumer selects a main pipe and neither its manifest's `main_pipe`, nor, in a method with no manifest, the one `main_pipe` its bundles declare, names a pipe a run could start from; each of its pipes then reads on its own, with the cause reported, and the page gives the error code a run that names no pipe is refused under for each cause. A consumer may bound its walk of a method's sites by count or by depth, provided it reports that it stopped, and the readings it then presents are partial.
- **A single value fulfils a declared open list** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `implementers/runtime.md`, `spec/default-readings.md`, `language/multiplicity.md`, `language/pipes-controllers.md`, `language/optionality.md`): a PipeCondition or a PipeSequence that declares its output as an open list, `X[]`, accepts an outcome's pipe or a last step, a binding step included, that gives one `X`, and its result is then a list of one item, which a runtime MUST deliver as a real list to everything that reads it. Only an open list takes a single value, a fixed count of 2 or more still refuses one, and a list never becomes a single value. A single `Anything` or `Dynamic` does not fulfil a list, and neither does a single output that may be absent, since an absent single value is never turned into an empty list: each is refused before any run as `method.output_multiplicity_mismatch`. Wrapping follows the declarations, the last step's `nb_output` or `multiple_output` included, and a list is never wrapped again. When the step running the controller carries either key, it replaces for that run the open list the controller declares: asked for a single item or for a count, the controller wraps nothing, while `multiple_output = true` asks it for nothing new, so it wraps by the declarations alone. The inputs a step reads, the list a `batch_over` names and a method's inputs are not covered.
- **The output marker `??` tolerates a failure** (`language/optionality.md`, `spec/mthds-format.md`, `implementers/validation-rules.md`, `implementers/runtime.md`): a pipe whose output is declared `X??` turns its own failure into an absence that carries the problem, and the run goes on, where any failure stopped the run before. `X` and `X?` keep their meaning, so nothing changes for a method that does not write the marker. It is written on the output of a pipe that gives one value: a `??` on an input or beside brackets is refused as `method.optional_marker_invalid`, and a step that asks the pipe for several items gets no tolerance. A sequence, or a condition that can `continue`, whose single output may be absent declares it `?` or `??`.
- **Each error code says whether `??` tolerates it** (`spec/error-registry.md`, `spec/openapi/mthds-error-registry.yaml` and its schema, the Error Codes pages): an entry of the registry may state `tolerable: true`, and one that does not is not tolerable. The core codes that say something about a run's content, or about a provider or a service that did not serve it, a refused credential included, are tolerable. A mistake in the method, a refusal made for security, a configuration fault the runtime finds by itself, a fault of the runtime, and the end of the run are not. The owner of an extension prefix states it for its own codes.
- **The absence document is specified** (`spec/cli-io-contract.md`): the standard named an explicit absence document without defining it. It is an object holding `_absent: true`, a key no field can have, beside `variable_name`, `kind`, `reason`, `producing_pipe`, `upstream` and, for the new kind `failed`, `problem`. The kinds are `declared_absent`, `skipped`, `not_provided` and `failed`. An implementation that wrote the key `absent`, which a concept may declare as a field, writes `_absent` instead and leaves out a member with no value.

### Changed

- **A PipeSequence's output multiplicity fits its last step (Breaking)** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `implementers/runtime.md`, `language/pipes-controllers.md`): the output a sequence declares MUST fit the multiplicity of what its last step gives, or the sequence is refused before any run as `method.output_multiplicity_mismatch`, where the specification stated the check for a sequence ending with a binding step alone. A single output accepts only a single value, `X[]` accepts a list of any count and a single value under the rule above, and `X[N]` only a list of the same count. The output of a sequence is always its last step's: the runtime page no longer says that it may be another value matching the concept of the sequence's `output`. The published MTHDS JSON Schema does not encode the rule, so only a runtime's validation applies it.
- **A pipe gives the multiplicity a step asks for, or the run fails (Breaking)** (`spec/mthds-format.md`, `implementers/runtime.md`, `language/multiplicity.md`): when a step or a branch that does not batch asks its pipe for several items, with `nb_output = 3` or `multiple_output = true`, and a single value comes back, or for a single item, with `nb_output = 1` or `multiple_output = false`, and a list comes back, the run fails as `pipe.output_multiplicity`, where the specification did not say what happens and a run could hand the next step another shape than the one asked for. A single `Anything` or `Dynamic` asked for a single item is not compared, and neither are the controllers below a PipeCondition declaring one. A PipeCondition passes the request on to its outcome's pipe, and a PipeSequence to its last step alone, never to the steps before it, except a `multiple_output = true` asked of one that already declares an open list, which asks for nothing new and is compared with the result all the same. A count is never answered by a list of one item, even when a controller declares `X[]`. To repair a method, remove `nb_output` or `multiple_output` from the step, or have the result given by a pipe that honours it.
- **A plumbing step that asks for emphasis is shown in a run** (`spec/mthds-format.md`, `language/pipes-operators.md`): a PipeCompose or a PipeFunc returning no file whose own hints state `focus = "key"` or `stakes = "high"` is shown in a view of a run as a step, where the table of "What a Run Shows" was the whole rule and no pipe could override its type's row. `PipeDocGen`, on an implementation that provides it, gets its row in that table, as a step, and the section says why a run and a drawing of the method may treat one step differently: plumbing is a step a run does not show, while `support` is a stage, the part a step plays.
- **A batch over a pipe declaring a list joins the lists into one (Breaking)** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `implementers/runtime.md`, `language/pipes-controllers.md`, `language/multiplicity.md`): when the batched pipe declares `X[]` or `X[N]`, a PipeBatch, a sequence step's `batch_over` and a parallel branch's join the lists its runs return into one `X[]`, in the order of the batched list, so the result is then never a list of lists and a fixed count does not survive. A step's `nb_output` and `multiple_output` have no effect beside `batch_over`, and a run whose result is a single value where the batched pipe declares a list, or a list where it declares a single value other than `Anything` or `Dynamic`, fails as `pipe.output_multiplicity`. The specification did not say what such a batch returns. A method that relied on keeping each item's results together batches a PipeSequence that does the whole work for one item.
- **A batch item is one value (Breaking)** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `language/pipes-controllers.md`): in all three forms of batch, a batched pipe declaring the input it receives each item under as a list, `X[]` or `X[N]`, is refused before any run as `method.input_concept_mismatch`, and one that does not declare that input at all as `method.wiring_invalid`, where no rule covered either before. Declare the item as one value, or batch a PipeSequence that takes one item.
- **A PipeBatch agrees with its branch pipe (Breaking)** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `language/pipes-controllers.md`): the input named by `input_list_name` MUST be a list of what the branch pipe reads as its item, refused otherwise as `method.input_concept_mismatch`, and `output` MUST be an open list, `X[]`, of the concept the branch pipe gives, refused as `method.output_multiplicity_mismatch` for a single value or a fixed count and as `method.output_concept_mismatch` for another concept. The published MTHDS JSON Schema encodes none of these batch rules, so only a runtime's validation applies them.
- **A PipeCondition's output multiplicity fits every outcome (Breaking)** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `language/pipes-controllers.md`, `language/optionality.md`): the output a condition declares MUST fit the multiplicity of the output of every pipe it can run, `default_outcome` included, or the condition is refused before any run as `method.output_multiplicity_mismatch`, where no rule covered it before. A single output accepts only single outputs, `X[]` accepts a list of any count and a single output that becomes a list of one item, `X[N]` only a list of the same count, and a single `Anything` or `Dynamic` any output. Declare the output with the multiplicity the outcomes share, or as an open list, `X[]`, when their counts differ or when some give one value and others a list. Since a list cannot carry `?`, a condition over lists that has a no-op case declares an open list too, even when its other outcomes share a count, and routes that case to a pipe that returns an empty list rather than to `continue`. The published MTHDS JSON Schema does not encode the rule, so only a runtime's validation applies it.
- **The manifest's `main_pipe` is listed in `[exports]` (Breaking)** (`spec/manifest-format.md`, `spec/protocol.md`, `implementers/validation-rules.md`, `packages/exports-visibility.md`, `packages/manifest.md`): a manifest's `main_pipe` MUST appear in the `pipes` of a domain under `[exports]`, and a manifest that lists it nowhere is refused as `method.package_invalid` with the reason `manifest_invalid`, where the specification auto-exported it and never said how the bare code finds its domain. The main pipe is the pipe of that code defined by a bundle of a domain listing it. List the pipe under the domain that defines it. A bundle's own `main_pipe` is still auto-exported.
- **`method.ref_ambiguous` covers domains** (`spec/openapi/mthds-error-registry.yaml`): its meaning covers a bare reference that resolves in several packages or domains, a manifest's `main_pipe` included, where it named several packages alone, and its steps ask for a reference that names one declaration rather than a qualified one, which a manifest's `main_pipe` cannot be. The code and its parameters are unchanged.
- **`method.pipe_unresolved` covers a `main_pipe` declaration** (`spec/openapi/mthds-error-registry.yaml`): its `pipe` parameter is `main_pipe` when a `main_pipe` declaration names the missing pipe, and its advice covers a manifest's `main_pipe` listed under a domain that does not define it.
- **`method.input_concept_mismatch` covers multiplicity** (`spec/openapi/mthds-error-registry.yaml`): its `declared` and `expected` parameters each state a concept with its multiplicity, such as `Page[]`, and its meaning, its steps and its advice cover an input declared as a list where its use accepts one value. The code, its parameters and their types are unchanged.
- **A pipe's output contract states its presence marker (Breaking)** (`spec/pipe-io-contracts.md`, `spec/output-form-descriptor.md`): the output gains the required member `presence`, one of `plain`, `optional` and `tolerant`, the word for `??`. `optional` stays, and is `true` for `?` and `??` alike. The contract is a closed shape, so a consumer that refuses members it does not know has to follow.
- **An absence never hides a failed item in a batch (Breaking)** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `implementers/runtime.md`, `language/optionality.md`): a batch still leaves out the items whose pipe gave nothing, but a batch over a pipe declared `X??` is refused before any run as `method.optional_unhandled`, with the new site `batch_result`, since a list cannot show yet which of its items failed. When an item's result is absent because of a failure tolerated further down, the batch fails with that failure's problem.
- **The published MTHDS JSON Schema does not check where `??` is written** (`mthds_schema.json`, `tooling/json-schema.md`): the copy served at `https://mthds.ai/mthds_schema.json` holds every input and output reference as a plain string, so a tool validating bundles against it accepts `??` on an output, as the standard now does, and also accepts it on an input and beside brackets, where only a runtime's validation refuses it. The copy rejects nothing this release allows.
- **Documentation versions served on mthds.ai**: this release stops serving `11.2.1`, so links into that version no longer resolve and should point at `/latest/`. The site serves `13.0.0`, which `/latest/` also serves, and `12.0.0`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

### Fixed

- **The PipeCondition example declares an optional output** (`spec/mthds-format.md`, `language/pipes-controllers.md`): `route_by_document_type` falls back to `continue`, so its output is `Text?`, as the standard requires of a condition that can continue. The example declared `Text`.
- **A skipped pipe whose output is an open list gives an empty list** (`language/optionality.md`, `implementers/runtime.md`): the general rule said that the output of a skipped pipe is recorded as an absence, without the exception of an open list, `X[]`. A single output is recorded as a skipped absence, and an open list output is an empty list, so a pipe that gives an open list fulfils a declared open list even when it may be skipped. The result of a skipped pipe whose output declares a fixed count, `X[N]`, is not settled.

## [v12.0.0] - 2026-12-14

**MTHDS standard 12.0.0 · MTHDS Protocol 2.1.0**

### Added

- **A construct field reading an absent input gets nothing** (`spec/mthds-format.md`, `language/optionality.md`, `language/pipes-operators.md`): when the input at the root of a construct's `from` path is absent, whether the path stops at its root or goes further, the runtime gives the field nothing rather than failing the run, so the field takes its `default_value` when it declares one and holds no value otherwise, in a nested construct as at the top level. The specification did not say what such a path gives.

### Changed

- **An optional input cannot feed a required construct field (Breaking)** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `language/optionality.md`): a construct's `from` path whose root is an optional (`?`) input MUST NOT feed a `required` field, nested constructs included, and MUST NOT carry `list_to_dict_keyed_by`, whatever field it feeds, so a bundle doing either is refused when it is validated, where no rule covered it before. The check reads the input's declaration, so a bundle whose runs always supply the input is refused too. Remove `required` from the field (and give it a `default_value` if one is wanted), drop the input's `?` so that the pipe is skipped when the value is absent, or write the field as a template that guards the read; under `list_to_dict_keyed_by`, only an input that is no longer optional is accepted. Because the rule refuses a bundle the previous version did not, the standard moves to 12.0.0. The published MTHDS JSON Schema does not encode the rule, so only a runtime's validation applies it.
- **A construct's field templates guard their optional references (Breaking)** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `language/optionality.md`): the specification now states for each field template of a construct, nested constructs included, the rule every other template follows: a reference to an optional input is guarded with `@?`, a `{% if %}` block or an inline conditional, and an unguarded one is refused as `method.optional_unhandled` with the site `template`. A runtime that did not check these templates must now refuse such a bundle.
- **`method.optional_unhandled` names a construct field (Breaking)** (`spec/openapi/mthds-error-registry.yaml`, `language/optionality.md`): its `site` gains `construct_field`, for a `from` path of a PipeCompose construct reading an optional input into a required field or under `list_to_dict_keyed_by`, so a client that reads the site as a closed list must accept it. The code's step sentences, for the method's author and for any other reader, now name every remedy: guarding the value where it is used, declaring the receiving side optional, or making the value itself no longer optional. Its `what_to_do` says that a receiving structure field stops being required, with a default if one is wanted, where it spoke of marking the field with `?`, which a structure field does not take.
- **The template shorthands are expanded in a construct's field templates (Breaking)** (`spec/mthds-format.md`, `implementers/runtime.md`, `language/optionality.md`): the lists of fields in which `$`, `@` and `@?` are expanded name the `template` of each field of a construct, nested constructs included, which they left out. A runtime that left the shorthands as literal text in these templates must now expand them.
- **Documentation versions served on mthds.ai**: this release stops serving `11.2.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `12.0.0`, which `/latest/` also serves, and `11.2.1`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

## [v11.2.1] - 2026-12-10

**MTHDS standard 11.2.1 · MTHDS Protocol 2.1.0**

### Changed

- **The published MTHDS JSON Schema describes the keys standard 11.2.0 adds** (`mthds_schema.json`, `spec/intent-hints.md`, `tooling/json-schema.md`): the copy served at `https://mthds.ai/mthds_schema.json` is regenerated from `pipelex` v0.134.0, the runtime release implementing 11.2.0, so a tool validating bundles against it accepts a pipe's `action` and `hints`, and `file_formats` on a concept, a structure field and an input slot, every bundle example in the documentation included. Passing schema validation does not establish that a bundle conforms: the schema checks these keys' types, and encodes none of the specification's rules on their values and placement, so it accepts an empty or multi-line `action`, an empty `file_formats`, an unknown or repeated format token, `file_formats` on a site that holds no file, a list that widens its base's formats, and a step whose `output_format` or `format` its output's formats do not hold, each of which a runtime's validation refuses. The JSON Schema page now says so, and the intent hints page says that the published schema describes the hints on a pipe, naming no implementation.
- **A patch release carries the crate member order of the version it patches** (`spec/library-crate.md`): the member order is stated by the version of the standard that last changed it, and a crate uses the order stated by the greatest version less than or equal to its `mthds_version`, as an implementation does with the pinned native set, so a crate stamped with a patch release such as this one uses the order stated at 11.2.0.
- **Documentation versions served on mthds.ai**: this release stops serving `11.1.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `11.2.1`, which `/latest/` also serves, and `11.2.0`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

## [v11.2.0] - 2026-12-10

**MTHDS standard 11.2.0 · MTHDS Protocol 2.1.0**

### Added

- **A pipe's `action`** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `spec/library-crate.md`, `language/pipes-operators.md`): every concrete pipe may carry `action`, its task in the imperative for a person reading the method (`"Read the NDA"`), beside `activity`, the same step in the present tense for a person watching a run (`"Reading the NDA"`). It follows `activity`'s rules: a non-empty string with no line break, plain text, refused on a contract-only signature. A consumer presenting the method's steps shows `action`, else `activity`, else the description, a run view shows `activity`, else `action`, and neither form is ever derived from the other.
- **Hints on a pipe: `stage`, `task`, `focus` and `stakes`** (`spec/intent-hints.md`, `spec/mthds-format.md`, `implementers/validation-rules.md`, `language/pipes-operators.md`): a concrete pipe may carry a `hints` table saying what part the step plays, `stage` (`intake`, `research`, `analysis`, `judgment`, `drafting`, `delivery`, `review`, `support`), `task` (`extraction`, `classification`, `scoring`, `comparison`, `decision`, `summarization`, `writing`, `translation`, `transformation`, `consolidation`, `planning`, `verification`, `ranking`, `calculation`, `inspection`), `focus` (`key`, `standard`, `minor`, applying to a controller's whole group) and `stakes` (`high`). Like every hint they change no run and no verdict, an unknown word is warned about and preserved, and a contract-only signature carries none. The vocabularies are re-pinned at 11.2.0.
- **`file_formats`, the formats a file may be** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `implementers/runtime.md`, `spec/pipe-io-contracts.md`, `spec/library-crate.md`, `language/concepts.md`): a concept refining `Document`, `Image` or `Audio`, and a field or an input slot holding a file, typed by one of those natives or a concept refining one, may declare a list of format tokens (`pdf`, `docx`, `xlsx`, `pptx`, `csv`, `txt`, `md`, `html`; `png`, `jpeg`, `webp`, `gif`, `svg`; `mp3`, `wav`, `m4a`, `ogg`), each mapped to its media types, `ogg` being `audio/ogg` or `application/ogg` read at an audio site, inherited along `refines` and replaced whole by a field or a slot. A list only narrows the one it replaces: a refining concept's, a field's or a slot's list holding a format its base or its concept excludes is refused as `contradictory`, so a refinement stays usable wherever its base is. It is a constraint of a new file-valued class, checked when the runtime first reads the file's bytes, at the input gate or at the step that reads them, with one precedence so that the verdict never depends on when the read happens: the media type learned by the read, a fetch's usable `Content-Type` and, for a runtime that identifies types from content, what it finds, is authoritative, the value's declared `mime_type` decides only when the read gives none, and a runtime never refuses a value it has not read on its declared type alone. A value given by address, `webpage` intent or not, is therefore checked on the type its fetch returns. A file whose type is still unknown once read, carrying no usable media type or only `application/octet-stream`, is in none of the formats. A file in none of the formats is refused as `input.invalid`, and a produced one fails the step as `pipe.output_invalid`, each naming the file by the dotted path to its `mime_type`: `mime_type` when the input or output is the file, and the holding field's path followed by `mime_type`, such as `contract.mime_type`, otherwise. A PipeImgGen's or PipeSpeechGen's `output_format`, or a PipeDocGen's `format`, that its output's formats do not hold is refused, and so is a PipeDocGen whose `template_input` formats do not hold its `format`.

### Changed

- **`method.hint_invalid` reports findings about the pipe keys (Breaking)** (`spec/openapi/mthds-error-registry.yaml`): its `reason` gains `unknown_stage`, `inapplicable_stage`, `unknown_task`, `inapplicable_task`, `unknown_focus`, `inapplicable_focus`, `unknown_stakes` and `inapplicable_stakes`, so a client that reads the reason as a closed list must accept them. The code stays a warning that never makes a method invalid.
- **The form descriptors carry the file formats (Breaking)** (`spec/input-form-descriptor.md`, `spec/output-form-descriptor.md`): a `document`, `image` or `audio` node carries `file_formats`, the site's effective list, as the accept-list a renderer may narrow its file picker to, replacing the rule that a file node carries no accept-list, so a strict consumer must accept the new member. A method that declares no file formats keeps the descriptor it had, so the release stays a minor one.
- **`method.contract_fact_invalid` covers file formats** (`spec/openapi/mthds-error-registry.yaml`): `file_formats` is reported under the existing reasons, `contradictory` naming a list that widens its base's or its concept's and a step whose format its output's or its template's formats do not hold, in which case `field_path` is the step's `output_format` or `format` key. `input.invalid` names a file in none of its site's formats, and `pipe.output_invalid` a produced one, each by the dotted path to the file's `mime_type`, bare `mime_type` only when the input or the output is the file itself.
- **A library crate's blueprint members follow the specification where the published schema lags** (`spec/library-crate.md`): a crate's concept and pipe objects hold the members the `.mthds` file format of its `mthds_version` defines, so a producer carries a pipe's `action` and `hints` and every `file_formats` although the published schema does not describe them yet. The order of an object's members is fixed by the specification of the crate's `mthds_version` rather than by whichever schema copy a producer holds, so two producers of one version's crate emit the same bytes: for 11.2.0 it is the order of the schema served with 11.1.0, with a pipe's `action` and then its `hints` right after `activity`, and `file_formats` after `unit` on a concept and after `examples` on a structure field and an input slot.
- **The published MTHDS JSON Schema does not describe this release's additions yet** (`mthds_schema.json`): the copy served at `https://mthds.ai/mthds_schema.json` predates them, so a tool validating bundles against it rejects a pipe's `action` and `hints` and every `file_formats`, the documentation's examples of them included. None of this release's refusals makes the copy accept something the standard now rejects, since each concerns a key the copy rejects outright. A later release of this site publishes the schema of the runtime release that implements them.
- **Documentation versions served on mthds.ai**: this release stops serving `11.0.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `11.2.0`, which `/latest/` also serves, and `11.1.0`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

## [v11.1.0] - 2026-12-08

**MTHDS standard 11.1.0 · MTHDS Protocol 2.1.0**

### Added

- **The `webpage` intent word** (`spec/intent-hints.md`, `spec/input-form-descriptor.md`): a document-valued site may carry `hints = { intent = "webpage" }`, which declares that the value is a page on the web, given by its address, so a consumer might ask for the page's address first rather than for an uploaded file. Like every intent word it names no control and changes no verdict, and on an input-form descriptor it leaves the `document` kind as it is and rides the node's `hints` for the renderer. The vocabularies are re-pinned at 11.1.0. A bundle that already carried `webpage` read it as an unknown word, warned about and preserved, and validates as before.

### Changed

- **Documentation versions served on mthds.ai**: this release stops serving `10.0.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `11.1.0`, which `/latest/` also serves, and `11.0.0`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

## [v11.0.0] - 2026-12-07

**MTHDS standard 11.0.0 · MTHDS Protocol 2.1.0**

### Changed

- **A contract fact's `pattern` is bounded by its source and by its written-out size (Breaking)** (`spec/mthds-format.md`, `implementers/validation-rules.md`): a `pattern` MUST be written with at most 4,096 code points, and MUST hold at most 10,000 positions once its counted repetitions are written out at their lower counts, every character of its source counting one position, anchors and operators included, a backslash with the character after it counting one, and a character class counting as many positions as the characters it is written with. A pattern past either bound is refused as `method.contract_fact_invalid` with the reason `malformed`, so `[a-z]{2001}` and `^[a-z]{2000}$` no longer load. Shorten the pattern, or lower the counts on its classes.
- **A PipeExtract's `page_views_dpi` is at least 1 (Breaking)** (`spec/mthds-format.md`, `language/pipes-operators.md`, `implementers/validation-rules.md`, `mthds_schema.json`): `page_views_dpi`, when set, MUST be an integer of at least `1`, so a bundle setting it to `0` or below is refused when it is validated, where no rule bounded it before: the reference implementation drew a `0` at its default resolution, ignored the value when page views were off, and failed on a negative value only when it drew the page views. Leave the key out to get the implementation's default resolution. No upper bound is set: an implementation bounds the pixels of the page views it draws on its own terms. Because the rule refuses a bundle the previous version did not, the standard moves to 11.0.0. The published MTHDS JSON Schema, `mthds_schema.json`, served at `https://mthds.ai/mthds_schema.json`, refuses such a value too, so an editor reading it flags it as the bundle is written.
- **The published MTHDS JSON Schema does not check a contract fact's `pattern` bounds** (`mthds_schema.json`, `tooling/json-schema.md`): `mthds_schema.json`, served at `https://mthds.ai/mthds_schema.json`, still accepts a `pattern` past either bound this release sets, the 4,096 code points of its source and the 10,000 positions it holds once written out, so a validator reading the schema alone lets such a pattern through and only the standard's own validation refuses it. The positions bound is not something a JSON Schema can state; a later release of the site publishes a schema that bounds the source's length.
- **Documentation versions served on mthds.ai**: this release stops serving `9.2.2`, so links into that version no longer resolve and should point at `/latest/`. The site serves `11.0.0`, which `/latest/` also serves, and `10.0.0`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

## [v10.0.0] - 2026-12-04

**MTHDS standard 10.0.0 · MTHDS Protocol 2.1.0**

### Added

- **Audio natives (Breaking)** (`spec/native-concepts.md`, `spec/mthds-format.md`, `language/concepts.md`): the pinned native set, re-pinned at 10.0.0, gains `Audio`, a recording or generated speech carried as a file with an optional `duration_seconds` and `source_text`, `Transcript`, the whole text of a recording beside its `segments`, always present, with an optional `language` and `duration_seconds`, and `TranscriptSegment`, the words of a segment with an optional `speaker`, `start_seconds` and `end_seconds`. The segments' texts, concatenated in order with nothing between them, give the transcript's `text` exactly, each segment keeping the spaces and punctuation around its words, and the pinned description of `segments` states that rule, so a model asked for a `Transcript` is told it. Every duration and offset declares `minimum = 0`, and a segment carrying both offsets never starts after it ends. A producer fills only what its model gives and never invents the rest, and `Audio` is its own native, accepted neither where a `Document` is expected nor the reverse. A bundle declaring its own `Audio`, `Transcript` or `TranscriptSegment` concept must rename it, since native codes are reserved, and because reserving them refuses a bundle that was valid under 9.2.2, the standard moves to 10.0.0 rather than to a minor version, as it did to 3.0.0 when it reserved `Choice` and `Rating`. A crate referencing none of them keeps its fingerprint.
- **Generated speech is marked by `source_text`** (`spec/native-concepts.md`): a producer that synthesizes speech sets the `Audio`'s `source_text` to the text it spoke, and sets it on no other audio, so a reader presenting an `Audio` that carries it tells its listener that the voice is generated; its absence states nothing.
- **`PipeTranscribe`** (`spec/mthds-format.md`, `language/pipes-operators.md`, `implementers/validation-rules.md`): an operator that turns one `Audio` into a `Transcript` or a `Text`, with `model`, `language`, `vocabulary` and `speakers`. `speakers = true` is refused beside a `Text` output, and, wherever the implementation knows the model, on a model that cannot tell speakers apart, as is a `vocabulary` the model cannot take; a recording the model cannot read, or too long for it, is refused before the model is called, and with `speakers = true` a response that leaves a segment without a speaker fails the step rather than having one invented.
- **`PipeSpeechGen`** (`spec/mthds-format.md`, `language/pipes-operators.md`, `implementers/validation-rules.md`): an operator that speaks a `text` template over its inputs, rendered as plain text without tags, and produces an `Audio`, with `model`, `voice`, `speed` (from `0.5` to `2`) and `output_format` (`mp3`, `wav` or `ogg_opus`). A voice the model does not have is refused wherever the implementation holds the model's voices, a text too long for the model is refused before the model is called and reported as `pipe.prompt_too_long`, and a call that fails after it was sent is reported as `provider.outcome_unknown` rather than repeated.
- **Inline `TranscriptionSetting` and `SpeechGenSetting`** (`spec/mthds-format.md`, `language/model-references.md`): the `model` field of the two operators takes an inline table, `model` and `description` for transcription, and `model`, `voice`, `speed` and `description` for speech, the pipe's own `voice` and `speed` overriding the table's.
- **The `audio` field kind** (`spec/input-form-descriptor.md`): an `Audio`, or a concept refining it, is `kind: "audio"` on the input-form and output-form descriptors, and a `Transcript` or `TranscriptSegment` is an `object`.
- **The `model.speaker_missing` error code** (`spec/openapi/mthds-error-registry.yaml`, `spec/mthds-format.md`, `implementers/validation-rules.md`): a PipeTranscribe with `speakers = true` whose model leaves a segment without a speaker fails the step with this code, whose parameters are the `model` and the position of the first such `segment`, and whose step for the method's author is to use a model that names every speaker or to set `speakers` to `false`.
- **The `pipe.prompt_too_long` error code** (`spec/openapi/mthds-error-registry.yaml`, `spec/mthds-format.md`): a PipeSpeechGen whose rendered `text` is longer than its model takes is refused before the model is called with this code, whose parameters are the `pipe`, the `part` (`speech_text`), and the `size` and `limit` in characters. It names the pipe rather than an input because the limit bounds the whole rendered text, the template's own words included, so a text built from several inputs, or from none, has no single input at fault.
- **The `transcription` and `speech_gen` model categories** (`spec/protocol.md`, `spec/openapi/mthds-protocol.openapi.yaml`): a deck entry's `type` and the `?type=` filter of `GET /models` accept the two categories, serving `TranscriptionSetting` and `SpeechGenSetting`.

### Changed

- **A model does not listen to audio through a template** (`spec/mthds-format.md`, `implementers/validation-rules.md`, `language/pipes-operators.md`): a template variable of PipeLLM, PipeImgGen, PipeSearch, PipeJudge or PipeSpeechGen whose path reaches an `Audio` is refused, reported as `method.schema_violation` whose `finding` names the variable and points to PipeTranscribe, whose transcript those operators read instead.
- **`output_filename` names audio files** (`spec/mthds-format.md`, `spec/manifest-format.md`): an `Audio` output is file-valued like an `Image` or a `Document`, so an operator producing one may carry `output_filename`, and the `url` of an `Audio` in a manifest's example inputs may name a file of the method's tree.
- **The input-form field kind union gains `audio` (Breaking)** (`spec/input-form-descriptor.md`, `spec/output-form-descriptor.md`): a consumer that reads `kind` as a closed list must accept `audio`. No authored document changes because of it.
- **The model categories gain `transcription` and `speech_gen` (Breaking)** (`spec/protocol.md`): the protocol moves to 2.1.0. A client written to the reader rule keeps working, and one that rejected an unknown category must accept the two new ones.
- **`input.too_large` says what it counts** (`spec/openapi/mthds-error-registry.yaml`, `spec/mthds-format.md`): the code gains the parameter `unit`, one of `bytes`, `cells` and `seconds`, which says what `size` and `limit` count, and its sentences name it, so that a client tells a file too heavy from a recording too long. A recording past its model's length reports `seconds`, a file past a size bound `bytes` and a spreadsheet region past a bound `cells`, a size in seconds being rounded up to a whole second.
- **`input.file_type_unsupported` advises on recordings too** (`spec/openapi/mthds-error-registry.yaml`): its advice names MP3 and WAV for a recording beside PDF and the common image formats, since PipeTranscribe reports a recording its model cannot read with this code.
- **`pipe.prompt_empty` reports an empty speech text (Breaking)** (`spec/openapi/mthds-error-registry.yaml`, `spec/mthds-format.md`): its `part` parameter gains `speech_text`, which a PipeSpeechGen whose `text` renders empty reports, so a client that reads `part` as a closed list must accept it.
- **The published MTHDS JSON Schema accepts PipeTranscribe and PipeSpeechGen** (`mthds_schema.json`, `tooling/json-schema.md`): `mthds_schema.json`, served at `https://mthds.ai/mthds_schema.json`, is regenerated from the reference implementation's audio runtime, so an editor or validator reading it accepts a `PipeTranscribe` with its `model`, `language`, `vocabulary` and `speakers`, a `PipeSpeechGen` with its `text`, `model`, `voice`, `speed` (0.5 to 2) and `output_format` (`mp3`, `wav` or `ogg_opus`), and the inline `TranscriptionSetting` and `SpeechGenSetting`, every bundle example in the documentation included. The schema holds concept references as strings, so the `Audio`, `Transcript` and `TranscriptSegment` natives need no change to it. It drops nothing it accepted before. It holds the operators' validation rules that bound a field's own value, so it refuses a PipeTranscribe whose `language` is empty or is not a well-formed BCP 47 tag by the grammar of RFC 5646, whose `vocabulary` is empty or holds an empty entry, or whose `inputs` does not hold exactly one entry, and a PipeSpeechGen whose `text` or `voice` is empty, whose `speed` lies outside 0.5 to 2 or whose `output_format` is not one of its values, the `voice` and `speed` of a `SpeechGenSetting` included. Its `language` pattern takes private-use and grandfathered tags such as `x-acme` and `i-klingon` and refuses malformed ones such as `en-a`, but it checks a tag's form and not the registry, so a well-formed tag naming no registered language passes it. It still accepts what only the standard's other validation rules refuse, so a validator reading it alone lets these through, among others: a PipeTranscribe whose one input is neither `Audio` nor a refinement of it, whose input or `output` carries a multiplicity suffix such as `Audio[]` or `Transcript[]`, whose `output` is neither `Transcript` nor `Text`, or that sets `speakers = true` beside a `Text` output, and a PipeSpeechGen whose `output` is not `Audio` or carries a multiplicity suffix. As for every operator's templates, the schema does not check a PipeSpeechGen's `text` against its inputs, so a variable that reaches an `Image`, a `Document` or an `Audio`, and a declared input that `text` never reads, pass it too.
- **A size limit's advice includes the limit itself** (`spec/openapi/mthds-error-registry.yaml`): the steps and advice of `request.too_large`, `input.too_large`, `pipe.prompt_too_long` and `method.package_invalid` asked for something smaller than, fewer than or under the limit, while their detail only refuses what goes past it. They now ask for at most the limit, so a client no longer tells its user that a size the runner accepts is still too large.
- **Documentation versions served on mthds.ai**: this release stops serving `9.2.1`, so links into that version no longer resolve and should point at `/latest/`. The site serves `10.0.0`, which `/latest/` also serves, and `9.2.2`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

## [v9.2.2] - 2026-11-30

**MTHDS standard 9.2.2 · MTHDS Protocol 2.0.1**

### Changed

- **Documentation versions served on mthds.ai**: this release stops serving `9.2.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `9.2.2`, which `/latest/` also serves, and `9.2.1`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.
- **The published MTHDS JSON Schema accepts `template_role` on a PipeDocGen step**: `mthds_schema.json`, served at `https://mthds.ai/mthds_schema.json`, is regenerated from pipelex v0.123.0, whose PipeDocGen step gains the optional string `template_role`, a role such as `letterhead` that whoever runs the method binds an office template to for the run. An editor or validator reading the schema now accepts a PipeDocGen step declaring it. The standard does not define PipeDocGen, so this changes no rule of the standard.

## [v9.2.1] - 2026-11-28

**MTHDS standard 9.2.1 · MTHDS Protocol 2.0.1**

### Changed

- **Documentation versions served on mthds.ai**: this release stops serving `9.1.3`, so links into that version no longer resolve and should point at `/latest/`. The site serves `9.2.1`, which `/latest/` also serves, and `9.2.0`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

### Fixed

- **The published MTHDS JSON Schema accepts the 9.2.0 keys**: `mthds_schema.json`, served at `https://mthds.ai/mthds_schema.json`, is regenerated from pipelex v0.122.0, the runtime that implements MTHDS 9.2.0, where 9.2.0 shipped the copy generated from pipelex v0.110.0. An editor or validator reading it now accepts a field's contract facts (`minimum`, `maximum`, `exclusive_minimum`, `exclusive_maximum`, `min_length`, `max_length`, `pattern`, `format`, `unit`, `aggregate`, `examples`) and those an input slot may state, which are the same without `aggregate`, a `Number` concept's `unit`, an input slot's `description` and `choices`, choice options written as `{ value, label, description, tone }` tables, a pipe's `activity` and `output_filename`, and `PipeCondition` outcomes written as `{ pipe, label, description, tone }` tables, every bundle example in the documentation included.

## [v9.2.0] - 2026-11-28

**MTHDS standard 9.2.0 · MTHDS Protocol 2.0.1**

### Added

- **Contract facts on structure fields and on number concepts** (`spec/mthds-format.md`, `spec/pipe-io-contracts.md`, `spec/library-crate.md`, `implementers/validation-rules.md`, `implementers/runtime.md`, `language/concepts.md`): a field blueprint may declare `minimum`, `maximum`, `exclusive_minimum` and `exclusive_maximum` on a number-valued field, `min_length`, `max_length`, `pattern` and `format` on a text-valued field, `unit` and `aggregate` (`sum` or `average`) on a number-valued field, and `examples` on a text-, number-, date- or time-valued field, and a concept refining `Number` may declare `unit`, which a field or slot overrides. The bounds, lengths, `pattern` and `format` are constraints a runtime enforces and projects into each slot's JSON Schema, lengths counting Unicode code points and every format asserted; `unit`, `aggregate` and `examples` describe a value and never make it invalid. `format` is one of `email`, `uri`, `date-time`, `uuid`, `hostname`, `ipv4` and `ipv6`, and a unit is an ISO 4217 currency code, `percent`, or one of a short list of units of measure. A key on a field of the wrong type is refused, and so are contradictory bounds and an example or a default that breaks the field's own constraints.
- **Choice options with words and a tone** (`spec/mthds-format.md`, `language/concepts.md`): an option of `choices` may be written as a table carrying its `value` beside an optional `label`, `description` and `tone` (`positive`, `caution`, `negative` or `neutral`), mixed freely with string options. Only `value` is validated; the three others are presentation, an option without a tone reads as neutral, and a consumer never infers a tone from an option's words. An option table may not share its value with another option of its list, and no two options may share a label; an empty or repeated string option, which earlier bundles could hold, stays accepted with the new warning `method.choice_option_dubious`.
- **Input slots say what they are for** (`spec/mthds-format.md`, `language/pipes-operators.md`): the expanded input slot form accepts a `description` on every slot, shown in place of the concept's description, and, on a slot whose concept is text-, number-, date- or time-valued, the same contract facts and `choices` a field takes, applying to each item of a plural slot. On a slot whose concept is a structure, a document, an image or any other concept holding no plain value, those keys are refused.
- **The `role` and `part` hint keys and six intent words** (`spec/intent-hints.md`): `role` says what part an input slot plays in the job (`subject`, `context`, `guidance`, `reference`, `setting`), and `part` says what part of its record a structure field is (`title`, `summary`, `verdict`, `metric`, `body`, `evidence`, `detail`); a concept may declare either as the default for the sites it types. The intent vocabulary gains `code`, `identifier` and `question` for text and `photo`, `screenshot` and `scan` for pictures, `scan` also applying to documents. The vocabularies are re-pinned at 9.2.0, and the page states the test a new key or word must pass.
- **A pipe's `activity` and which steps a run shows** (`spec/mthds-format.md`, `language/pipes-operators.md`): every concrete pipe may carry `activity`, a present-tense phrase for a person watching a run, shown in place of the description. The standard classifies each pipe type as a step, plumbing or a group, so that a run view leaves out the steps that only reshape data, a PipeCompose, a binding step and a PipeFunc producing no file.
- **`output_filename` names the files a pipe writes** (`spec/mthds-format.md`, `language/pipes-operators.md`): an operator whose output is an `Image` or a `Document` may carry `output_filename`, a Jinja2 template over its inputs, and the name it renders, cleaned of characters no file system accepts and given the file's extension, becomes the `filename` of each produced file. An input read only by `output_filename` counts as read, and a naming failure falls back to the generated name without failing the run.
- **Labels on a condition's outcomes** (`spec/mthds-format.md`, `spec/library-crate.md`, `language/pipes-controllers.md`): an outcome of a PipeCondition, its `default_outcome` included, may be written as a table carrying its `pipe` beside an optional `label`, `description` and `tone`, so that a run reads "Detailed check" rather than an outcome code. The words change neither which outcome matches nor what it runs.
- **A result line and example inputs in the manifest** (`spec/manifest-format.md`, `spec/method-tree.md`, `packages/manifest.md`): `[package]` gains `result_line`, a Jinja2 template over the main pipe's `output` that the runtime renders once when a run succeeds and keeps with the run, falling back to a line derived from the output's `verdict` part, and `examples`, files of the method's tree each holding a complete, valid set of flat inputs for the main pipe, whose relative file URLs name files of the tree. Both require the manifest's `main_pipe`. Carrying the result line on the HTTP protocol's routes is left to a later protocol version.
- **The form descriptors carry the contract facts** (`spec/input-form-descriptor.md`, `spec/output-form-descriptor.md`): the constraint slots and `examples` are now derived from what the method authors, a `number` node gains `unit`, the site's effective unit, and `aggregate`, an `enum` node gains `options` carrying each option's words and tone beside the unchanged `choices`, and a top-level node's `description` is the slot's own when it declares one. An `intent` of `code` or `question` yields a `prose` node and `identifier` a `text` node. A method that authors none of these keeps the descriptor it had.
- **`method.contract_fact_invalid`** (`spec/openapi/mthds-error-registry.yaml`): a new core code for a contract fact or a choice option that is misplaced or invalid, with the reasons `inapplicable`, `not_value_slot`, `malformed`, `contradictory`, `value_breaks_contract` and `duplicate_option`.
- **`method.choice_option_dubious`** (`spec/openapi/mthds-error-registry.yaml`): a new warning for an empty string option, or two string options sharing a value, which a method may hold without being invalid.
- **A design note on anchor concepts** (`spec/anchor-concepts.md`): the shapes of `native.DocumentAnchor` and `native.ImageRegion`, which point into a document or a picture, are settled so that the language leaves room for them. They are not part of the pinned native set, and a bundle referencing them is still refused.

### Changed

- **Documentation versions served on mthds.ai**: this release stops serving `9.1.2`, so links into that version no longer resolve and should point at `/latest/`. The site serves `9.2.0`, which `/latest/` also serves, and `9.1.3`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.
- **The bundled schema `mthds_schema.json` does not describe this release's additions yet** (`mthds_schema.json`): the copy published at `https://mthds.ai/mthds_schema.json` is still the one pipelex v0.110.0 generates, so a tool validating bundles against it rejects what this release allows: the contract facts on structure fields, `unit` on a concept refining `Number`, the expanded input slot's `description`, contract facts and `choices`, choice options written as tables, a pipe's `activity`, `output_filename`, and a PipeCondition outcome written as a table with its `label`, `description` and `tone`. None of this release's rules makes the copy accept something the standard now rejects, since each new refusal concerns a key the copy rejects outright. A later release of this site publishes the schema of the pipelex release that implements these additions.
- **`method.hint_invalid` reports findings about `role` and `part` (Breaking)** (`spec/openapi/mthds-error-registry.yaml`): its `reason` gains `unknown_role`, `inapplicable_role`, `unknown_part`, `inapplicable_part` and `duplicate_part`, so a client that reads the reason as a closed list must accept them. The code stays a warning that never makes a method invalid.
- **The form descriptors gain members and narrow `format` (Breaking)** (`spec/input-form-descriptor.md`, `spec/output-form-descriptor.md`): a `number` node gains `unit` and `aggregate`, an `enum` node gains `options`, `format` is limited to the language's formats plus `time`, and a producer must state every contract fact the method authors. A strict consumer must accept the new members, and a producer must stop emitting any other format. Every authored document stays valid and keeps its meaning, so the release stays a minor one.
- **The namespace page no longer repeats the validation rules** (`spec/namespace-resolution.md`, `spec/library-crate.md`): its Validation Rule Summary, which had fallen behind, now points to the one consolidated checklist in `implementers/validation-rules.md`, each rule staying stated on the specification page of its construct.

## [v9.1.3] - 2026-11-20

**MTHDS standard 9.1.3 · MTHDS Protocol 2.0.1**

### Changed

- **Documentation versions served on mthds.ai**: this release stops serving `9.1.1`, so links into that version no longer resolve and should point at `/latest/`. The site serves `9.1.3`, which `/latest/` also serves, and `9.1.2`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.
- **The bundled schema `mthds_schema.json` checks a structure field's `item_type` and `value_type` (Breaking)** (`mthds_schema.json`): the copy published at `https://mthds.ai/mthds_schema.json` is now the one pipelex v0.110.0 generates, so a tool validating bundles against it accepts only `text`, `list`, `dict`, `integer`, `boolean`, `number`, `date`, `datetime`, `time`, `concept` or `Any` as a field's `item_type` or `value_type`, where it accepted any string. This makes the schema stricter than the standard's text, which declares both as strings without listing their values: a bundle that names a concept code in `item_type`, such as `item_type = "Stop"`, now fails schema validation, as it already fails in pipelex, and should declare `item_type = "concept"` with `item_concept_ref` instead. The schema also accepts `item_type = "Any"`, which the standard reserves only for `value_type`.

## [v9.1.2] - 2026-11-17

**MTHDS standard 9.1.2 · MTHDS Protocol 2.0.1**

### Changed

- **Documentation versions served on mthds.ai**: this release stops serving `9.1.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `9.1.2`, which `/latest/` also serves, and `9.1.1`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

### Fixed

- **The bundled schema `mthds_schema.json` accepts `sheet_range`** (`mthds_schema.json`): the copy published at `https://mthds.ai/mthds_schema.json` is now the one pipelex v0.108.0 generates, so a tool validating bundles against it accepts a `PipeStructure`'s `sheet_range`, allowed since `9.1.0`, with its optional `sheet` and `header_row`, and pipelex's `PipeDocGen` blueprint gains a `sheet_range` that also names, in its required `list`, the list of records filling the range. This closes the gap the `9.1.1` entry left open. It drops nothing it accepted before.

## [v9.1.1] - 2026-11-17

**MTHDS standard 9.1.1 · MTHDS Protocol 2.0.1**

### Changed

- **Documentation versions served on mthds.ai**: this release stops serving `9.0.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `9.1.1`, which `/latest/` also serves, and `9.1.0`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

### Fixed

- **The bundled schema `mthds_schema.json` describes the spreadsheet-reading `PipeStructure` and the workbook-editing `PipeDocGen`** (`mthds_schema.json`): the copy published at `https://mthds.ai/mthds_schema.json` is now the one pipelex v0.107.0 generates, so a tool validating bundles against it accepts a `PipeStructure`'s `table` and `row_field`, which the standard allows since `8.2.0`, and the `PipeDocGen` blueprint, which this specification does not define yet, gains pipelex's `template_input`, `table_fill` (`replace`, `append` or `update`), `match_on`, `match_row` and `cells` (`fill_empty` or `overwrite`). This closes most of the gap the `8.2.0`, `9.0.0` and `9.1.0` entries name; what stays open is `sheet_range`, allowed since `9.1.0`, which no pipelex release implements yet, so the copy still rejects it. The copy describes each field on its own, so it leaves to a validator the rules that tie a `PipeStructure`'s fields to its input: it accepts `table` and `row_field` on a step whose input is a `Text`, a `model` on a step whose input is a `Document`, and a `row_field` naming a field that is not an `integer` or a `number`, all of which this standard rejects. It drops nothing it accepted before.

## [v9.1.0] - 2026-11-17

**MTHDS standard 9.1.0 · MTHDS Protocol 2.0.1**

### Added

- **`PipeStructure` reads a range on a sheet** (`spec/mthds-format.md`, `spec/namespace-resolution.md`, `implementers/validation-rules.md`, `language/pipes-operators.md`): the new optional `sheet_range` reads a plain range on a worksheet: its optional `sheet` names the worksheet, compared ignoring case, and defaults to the workbook's only worksheet, and its optional `header_row` gives the header's sheet row, counted from one, and defaults to the sheet's first row holding a value, so `sheet_range = {}` is valid; it excludes `table` and is refused for a CSV file. A sheet holding exactly one Table reads as that Table, and one holding several is refused. On a sheet holding no Table, the runtime finds the range by stated rules, reading both the sheet's formulas and the values the workbook stores for them, and refuses the step, naming the sheet and the cell, whenever they cannot settle it. A cell holds a value when it holds a formula, whatever the workbook stores for it, or a value that is not a formula and is not an empty text. A cell holds data when it holds a value that is not a formula, or a formula whose stored value is not empty, so a sheet of formulas such as `=Source!A2` is read while a formula storing an empty text or no value holds none. The columns are the header row's contiguous run of cells holding a value, with no merged header cell, no header formula storing no value and no second block, and a header formula storing an empty text heads a column that matches no field. The data rows run from the row under the header to the first row holding no data in the columns, a merged range whose first cell holds data in a data row counting every row it spans, and every cell such a merge covers, in a sheet range or a named range, reads as its first cell's value. A row holding a lone aggregate of its column's cells from the first data row through the row above it, at least two of them, is a totals line, neither read nor counted toward the row position: `SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `COUNTA`, `PRODUCT`, `SUBTOTAL(n, range)` or `AGGREGATE(n, m, range)` and nothing else, outside a cumulative column such as `=SUM($D$2:D2)` filled down from `D3`. The totals line is the first such row among the data rows, which ends the data there, or else the row right after the data rows, or else, labelled or not, the row right after the pre-filled rows that follow them, and never one of the two rows under the header. The rows directly after the totals line each holding a label and no typed value but texts, one formula referring to cells of the totals line or of the footer rows above it, such as a VAT line or a grand total, are its footer rows, neither read nor counted, while a row holding a typed number, date or boolean, or holding no label, is data below the totals line and refused. A template's pre-filled rows, holding formulas and no data, are neither read nor refused, and a runtime should warn about pre-filled rows holding a formula that stores no value at all. Data in the columns below the range, its footer rows and its pre-filled rows is refused, a note after a blank row included, while a value outside the columns below the range is left alone. A value in the column just left or right of the columns on the header row, a data row, the totals line or a footer row is refused as a column with no header, and so is a merged range crossing the edge of the columns; only values farther out, past that empty adjacent column, are left alone. The sheet's filter, when it has one, must agree with the range found. A refusal for a workbook holding no Table suggests `sheet_range` when a step reads the workbook, and not when the workbook is a run input.

### Changed

- **A Table with no header row, or reaching outside the sheet's grid, is refused (Breaking)** (`spec/mthds-format.md`): a `PipeStructure` reading an Excel Table, whether `table` names it, it is the workbook's only Table, or it is the one Table on the sheet `sheet_range` names, refuses a Table whose header row is turned off, since no header names its columns, and a Table whose reference reaches outside the sheet's grid, which runs from `A1` to `XFD1048576`, since those cells do not exist. Every bundle keeps its meaning, but a runtime conforming to `9.0.0`, which reads every Table, must now refuse these two.
- **`table` also names a named range (Breaking)** (`spec/mthds-format.md`, `language/pipes-operators.md`): a `PipeStructure` reading a workbook reads, when the workbook holds no Excel Table of the name `table` gives, the named range of that name, compared ignoring case: a name the workbook defines for one rectangular range of cells, whose first row is the header and whose every other row is a data row. The name's reference may name its sheet bare in any script's letters, as Excel writes `Données!$A$1:$C$9`, or between quotes. Built-in names and LibreOffice's hidden database-range names are never named ranges, a name holding a formula, several ranges, whole columns or rows, cells outside the sheet's grid, or deleted cells, or defined more than once, is refused, and the default with neither `table` nor `sheet_range` still reads the workbook's only Table, counting Tables only. Every bundle keeps its meaning, but a runtime conforming to `9.0.0`, which refuses a `table` naming no Table, must now read the named range.
- **The bundled schema `mthds_schema.json` does not describe the spreadsheet-reading `PipeStructure` yet**: the copy this release publishes at `https://mthds.ai/mthds_schema.json` is the one `8.2.0` published, so it still rejects the `table` and `row_field` fields the standard allows on a `PipeStructure` since `8.2.0`, and the `sheet_range` field it allows since this release, and a tool validating bundles against it flags a `PipeStructure` that declares any of them. The copy accepts nothing the standard now rejects. A later release of the site publishes the schema of the implementation release that supports spreadsheet reading.
- **Documentation versions served on mthds.ai**: this release stops serving `8.2.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `9.1.0`, which `/latest/` also serves, and `9.0.0`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

## [v9.0.0] - 2026-11-15

**MTHDS standard 9.0.0 · MTHDS Protocol 2.0.1**

### Changed

- **`Text`, `Html` and `JSON` values may be stored (Breaking)** (`spec/native-concepts.md`, `spec/mthds-format.md`, `spec/cli-io-contract.md`, `spec/pipe-io-contracts.md`, `spec/openapi/mthds-error-registry.yaml`, `language/concepts.md`): `native.Text`'s `text`, `native.Html`'s `inner_html` and `native.JSON`'s `json_obj` are no longer required, and each of the three natives gains the optional `url` (a storage URI, an HTTP(S) URL, or a base64 data URL), `size` (the stored value's length in bytes, the stored bytes always being UTF-8), `mime_type` (`text/plain` or `text/markdown`, `text/html`, `application/json`) and `preview` (the value's first few hundred characters, always its true start). A compliant value carries exactly one of its inline value and `url`, `size`, `mime_type` and `preview` accompany `url` only, and `Html`'s `css_class` stays inline in both forms; the stored value is the value itself, so a runtime reads it from `url` wherever it reads the value, and a consumer reading a `Text`, `Html` or `JSON` content now handles both forms. The native set is re-pinned at 9.0.0, so every crate that materializes `native.Text`, `native.Html` or `native.JSON`, directly or through `native.TextAndImages` or `native.Page`, gets a new fingerprint when re-normalized. `Text` and `JSON` stay leaves for a binding's path, and a path through `Html`'s `inner_html` is no more likely to be absent than before.
- **The bundled schema `mthds_schema.json` still does not describe the spreadsheet-reading `PipeStructure`**: the copy this release publishes at `https://mthds.ai/mthds_schema.json` is the one `8.2.0` published, so it still rejects the `table` and `row_field` fields the standard allows on a `PipeStructure` since `8.2.0`, and a tool validating bundles against it flags a `PipeStructure` that declares either. This release's change to `Text`, `Html` and `JSON` adds no lag, since the copy describes bundles and holds no native concept's definition, and the copy accepts nothing the standard now rejects. A later release of the site publishes the schema of the implementation release that supports spreadsheet reading.
- **Documentation versions served on mthds.ai**: this release stops serving `8.1.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `9.0.0`, which `/latest/` also serves, and `8.2.0`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

## [v8.2.0] - 2026-11-15

**MTHDS standard 8.2.0 · MTHDS Protocol 2.0.1**

### Added

- **`PipeStructure` reads a spreadsheet into a list without a model** (`spec/mthds-format.md`, `spec/namespace-resolution.md`, `implementers/validation-rules.md`, `language/pipes-operators.md`, `language/model-references.md`): the single input of a `PipeStructure` may now be a `Document`, or a concept refining it, holding an Excel workbook (`.xlsx`) or a CSV file, and the step then reads one table of the file into its output list, one item per data row, calling no model. On that path the input does not use multiplicity, the output is a variable list (`Foo[]`) of a concept with a structure, never `Dynamic`, `Anything`, `Composite` or a concept declared with neither `structure` nor `refines`, whose fields are all `text`, `integer`, `number`, `boolean`, `date`, `datetime` or enumeration fields, and `model` is not allowed. The optional `table` names the Excel Table to read; without it the workbook's only Table is read, and several Tables, or none, fail the step, while a CSV file is one implicit table and refuses `table`. The optional `row_field` names an `integer` or `number` field of the output concept that receives each row's position among the data rows, counted from one. The runtime identifies the file's format from its content, falling back to its media type and then its file name. A header spelling a field's name exactly matches that field alone, and any other header matches the fields it equals ignoring case, spaces, dots and underscores, so fields `unit_price` and `unitprice` read under those exact headers while a `Unit Price` header matches both; a column whose header matches no field is ignored, so a table may carry columns the concept does not declare; a header matching several fields, several headers matching one field, a header matching the `row_field` field, or a `required` field other than the `row_field` field that no header matches fail the step. In a CSV file a blank line is skipped and does not count toward the row position, while in a workbook every row of the Table counts, an empty one included. Cells are read typed and converted to the field's type by stated rules: a text cell, which every CSV cell is, converts only from an integer literal, a decimal number with `.` as its separator and no grouping, a boolean word such as `true`, `yes` or `1`, an ISO 8601 date or datetime, or exactly one of a field's `choices`, so a locale form such as `1,5` or `03/04/2026` fails the step. An empty cell holds no value, and a formula cell reads the value the workbook last calculated for it. A runtime may refuse a file or a Table that exceeds its own size limits, such as the file's uncompressed size or the Table's number of cells, with `input.too_large`; the standard fixes no limit. With a `Text` input, `table` and `row_field` are not allowed, and the rule that `PipeStructure` accepts no document input becomes a rule that it accepts no image input.

### Changed

- **The bundled schema `mthds_schema.json` does not describe the spreadsheet-reading `PipeStructure` yet**: the copy this release publishes at `https://mthds.ai/mthds_schema.json` predates this release's change to `PipeStructure`, so it rejects the `table` and `row_field` fields the standard now allows on that pipe, and a tool validating bundles against it flags a `PipeStructure` that declares either. It accepts nothing the standard now rejects. A later release of the site publishes the schema of the implementation release that supports spreadsheet reading.
- **Documentation versions served on mthds.ai**: this release stops serving `8.0.1`, so links into that version no longer resolve and should point at `/latest/`. The site serves `8.2.0`, which `/latest/` also serves, and `8.1.0`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

## [v8.1.0] - 2026-11-06

**MTHDS standard 8.1.0 · MTHDS Protocol 2.0.1**

### Added

- **A manifest declares the categories a method belongs to** (`spec/manifest-format.md`, `spec/namespace-resolution.md`, `implementers/validation-rules.md`, `packages/manifest.md`): `[package]` gains the optional `categories`, an array of lowercase slugs matching `^[a-z0-9]+(-[a-z0-9]+)*$`, such as `["legal", "customer-support"]`, and a manifest holding an entry that breaks the pattern is invalid. Duplicates and the order of the entries mean nothing. The standard lists no values: each catalog decides which it knows and ignores the others, and a compliant tool that does not display categories simply carries them.

### Changed

- **Documentation versions served on mthds.ai**: this release stops serving `8.0.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `8.1.0`, which `/latest/` also serves, and `8.0.1`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

## [v8.0.1] - 2026-10-29

**MTHDS standard 8.0.1 · MTHDS Protocol 2.0.1**

### Changed

- **A files map's collision and entry checks read only the keys it has not refused** (`spec/method-tree.md`, `spec/protocol.md`, `spec/openapi/mthds-protocol.openapi.yaml`, `spec/openapi/mthds-error-registry.yaml`, `implementers/validation-rules.md`): the File Entry section, the protocol's method files section, its OpenAPI document and the core registry's `request.blobs_missing` entry now say that the collision check reads only the keys that are tree paths the membership rule could admit, reading a key given twice once, and that the entry checks, an entry's form, its validity within that form and whether the receiver holds the bytes a hash entry names, read the entries of those keys alone, the bytes being checked last, so `request.blobs_missing` answers only a map that breaks no other rule. A key refused as not a tree path, or as a name the membership rule could never admit, therefore collides with nothing and never has its entry checked, so a map holding `inputs.json` beside `Inputs.json`, or holding `inputs.json` with a malformed entry or a hash entry the runner lacks, is refused naming `inputs.json` for its name alone, never as a collision, for its entry or with `request.blobs_missing`, and a sender never uploads blobs for a map that would be refused anyway, while which maps are accepted and which are refused is unchanged. This clarification moves the protocol to `2.0.1`.
- **The site's development Python is pinned in `.python-version`** (`.python-version`, `make install`, the documentation workflows): the repository names the interpreter it builds the site on, `3.13`, in a `.python-version` at its root, which the Makefile and the documentation workflows read instead of each naming a version, so the next `make install` moves an environment built on another Python to the pin, and `PYTHON_VERSION=<version> make install` builds it on another one.
- **Problem titles in plain words** (`spec/error-registry.md`, `spec/openapi/mthds-error-registry.yaml`, `spec/protocol.md`): the core registry now says who a title is written for, any reader of the code, someone following a run of a method they did not write included, and the titles and `other` steps of the codes a run can raise say what happened in plain words rather than in the language's terms, so `pipe.output_invalid` is titled "A step's result does not have the structure the method declares" where it read "A pipe's output does not fit its concept". The codes of the `method` family that describe a fault in the method as written keep naming the language's constructs, and no code, domain, retry verdict, step kind or parameter changes.
- **Documentation versions served on mthds.ai**: this release stops serving `7.0.1`, so links into that version no longer resolve and should point at `/latest/`. The site serves `8.0.1`, which `/latest/` also serves, and `8.0.0`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

## [v8.0.0] - 2026-10-18

**MTHDS standard 8.0.0 · MTHDS Protocol 2.0.0**

### Highlights

**Every error is a problem document a program can act on.** A runner answers every error, and a CLI writes every failure, as an RFC 9457 problem document carrying a registry `code`, the `domain` of who must act, a `retry` verdict and a `next_step`, so a client branches on `code` rather than on a status or a message, and the protocol moves to `2.0.0`. **The core error registry is part of the standard.** It declares every core code with its meaning, parameters and steps, is published as a JSON snapshot with each release, and gives each code a page at `https://mthds.ai/errors/<code>`. **A lost answer can be recovered.** A runner that keeps a run store serves reads of a run's status and results and honours an `Idempotency-Key`, so a client repeats a request instead of starting a second run.

### Added

- **Suggested fixes** (`spec/protocol.md`, `spec/openapi/mthds-protocol.openapi.yaml`): an error item may carry `suggested_fix`, a semantic patch over a bundle rather than a text diff: a `fix_code`, a `description`, a `safety` of `safe` or `unsafe`, an optional `file`, and a list of `ops` discriminated on `kind` (`set_key`, `ensure_table`, `delete_key`, `delete_table`, `rename_table_key`, `move_key`, `remap_value`), each addressing a table by its TOML key path. A deletion, a rename, a move or a remap whose target is absent is skipped, while `ensure_table` creates its absent table and `set_key` its absent key, each skipped when the table that would hold its target is absent, so a fix that needs a missing table puts an `ensure_table` before it. An operation that would overwrite a key or a table other than its own target, such as a rename or a move onto a key its destination table already holds, is a conflict that changes nothing, as is a `set_key` whose key holds a table or an `ensure_table` whose path names a value other than a table, while `set_key` replaces a scalar or array value and `remap_value` rewrites its value by design. An applier that meets an operation kind it does not know applies none of the fix, which still validates against the reader-side catch-all `UnknownFixOp`.
- **The core error registry** (`spec/error-registry.md`, `spec/openapi/mthds-error-registry.yaml`, `spec/openapi/mthds-error-registry.schema.json`, `spec/openapi/mthds-error-registry.json`, `spec/versioning.md`, `about/contributing.md`): the MTHDS core registry lists every core code, the `client.` family of failures a client detects itself and the catch-all `runtime.unexpected` among them, and declares for each its title, domain, retry verdict, HTTP status, the templates of its detail and of its two steps, its typed parameters, and what it means and what to do, while a JSON Schema refuses an entry with a member missing. Its JSON snapshot is published with every release of the standard, in the repository at the release's tag and as an asset of the release, and a consumer vendors that file. It lists the registered extension prefixes, `pipelex` among them, the contributing guide says how to register another, and a change to the registry moves the standard version.
- **A page for every error code** (`errors/`): each core code has a page at the URL its problem's `type` names, `https://mthds.ai/errors/<code>`, which resolves to the page of the current standard and says what the code means, who acts, what to do, and its steps, parameters and templates, and an index lists every code by family.
- **Run reads and idempotency keys** (`spec/protocol.md`, `spec/openapi/mthds-protocol.openapi.yaml`, `spec/versioning.md`): a runner that keeps a run store declares `run_store: true` in `GET /version`, serves `GET /runs/{pipeline_run_id}/status`, which answers a run's `status` (`pending`, `running`, `completed`, `failed`) and its problem as `error` once it has failed, and `GET /runs/{pipeline_run_id}/results`, which answers a completed run with the body `/execute` answers with and any other run with `run.not_finished`, `run.failed`, carrying the run's own problem as the new core member `run_error`, or `run.results_not_stored`, and honours an `Idempotency-Key` header on `/execute` and `/start`. The runner holds each key for at least 24 hours after the first request under it: the same request repeated under a key it holds runs at most once and is answered from the first execution, a different request under it is refused with `request.idempotency_conflict`, and one arriving while the first is still being handled with `request.idempotency_key_in_use`. A repeat on `/execute` whose run has ended, when the runner kept neither the first answer nor the run's output, is answered with `run.answer_not_kept`, and the client reads the run's status instead. So a client whose answer was lost sends the request again under its key within those 24 hours, against a runner declaring `run_store: true`, instead of starting a second run, and past them, where the protocol promises nothing about a repeat, it reads the run when it knows its `pipeline_run_id` or treats the outcome as unknown. The protocol still requires no run store.

### Changed

- **Run inputs files are out of the method tree (Breaking)** (`spec/method-tree.md`, `spec/protocol.md`, `spec/openapi/mthds-protocol.openapi.yaml`, `spec/cli-io-contract.md`): the membership rule keeps a file named `inputs.json` or `inputs.toml` out of every tree at any depth, so a run's inputs written into a method's folder never travel with the method, and a receiver refuses a map of file entries holding such a key. A method ships example inputs under any other name, and a tree that held such a file has a new digest.
- **Errors are RFC 9457 problem documents carrying the MTHDS core members (Breaking)** (`spec/protocol.md`, `spec/openapi/mthds-protocol.openapi.yaml`, `spec/versioning.md`): every error a runner answers is an RFC 9457 `application/problem+json` document, where the protocol named RFC 7807, and carries beside `type`, `title`, `status` and `detail` a registry `code`, the `domain` of who must act (`input`, `method`, `account`, `operator`, `runtime`), a `retry` verdict (`no`, `yes`, `outcome_unknown`) with an optional `retry_after`, a `next_step` whose `kind` is one of a closed list of steps and whose `detail` is a sentence, the code's typed `params`, a `location`, one item per fault in `errors`, and the `pipeline_run_id` when a run exists, while the protocol no longer declares `instance`. Core codes are bare, every other code starts with a prefix its owner registers with the standard, `type` is derived from the code (`https://mthds.ai/errors/<code>` for the core), and a reader that meets a code, a domain or a step kind it does not know falls back on the code's family, then on `runtime` and `report`. A runner now emits these members on every error and a client branches on `code`, and the protocol moves to `2.0.0`.
- **`/validate` reports its faults as problem items (Breaking)** (`spec/protocol.md`, `spec/openapi/mthds-protocol.openapi.yaml`): the invalid verdict's `validation_errors`, whose items carried a `category` and a `message`, is now `errors`, a non-empty list of problem items each carrying its own `code`, `detail`, `params` and `location` and optionally `suggestions` and `suggested_fix`, and either arm may carry `warnings` in the same item schema. The verdict is still a `200` discriminated on `is_valid`, and an unset member is left out rather than written as `null` on every arm, warnings included. A client reads `errors` and each item's `code` where it read `validation_errors` and `category`.
- **`missing_blobs` moves into `params` (Breaking)** (`spec/protocol.md`, `spec/openapi/mthds-protocol.openapi.yaml`): a `422` refusing hash entries the runner does not hold is coded `request.blobs_missing` and lists the hashes in `params.missing_blobs` rather than in a top-level `missing_blobs` member. A sender reads `params.missing_blobs`, which the OpenAPI document's `ProblemParams` types as a list of lowercase SHA-256 hashes, uploads each blob listed to a runner that keeps a blob store or sends those files inline to one that keeps none, and sends the request again.
- **The validation names are registry codes (Breaking)** (`spec/mthds-format.md`, `language/optionality.md`, `implementers/validation-rules.md`, `spec/namespace-resolution.md`): `binding_step_invalid` is now `method.binding_step_invalid`, `binding_path_unresolved` is `method.field_path_unresolved`, `invalid_input_name` is `method.identifier_invalid` and `optional_marker_invalid` is `method.optional_marker_invalid`. The optionality diagnostics `optional_not_handled`, `optional_output_required`, `optional_input_unguarded` and `optional_branch_required_field` are one code, `method.optional_unhandled`, whose `site` parameter says where the absent value escapes, and a step carrying neither `pipe` nor `from` is `method.schema_violation`.
- **A CLI's error is the protocol's problem document (Breaking)** (`spec/cli-io-contract.md`, `spec/versioning.md`): a method that fails on the command line writes on stderr the problem document of the protocol version that its release of the standard names, without its `status` member, in place of the envelope of `error: true`, `error_type`, `message`, `hint`, `error_domain` and `retryable`, so a program reads `code`, `domain`, `retry`, `next_step` and `location` where it read `error_type`, `error_domain`, `retryable` and `hint`, and never branches on the exit code. A CLI read by a person or an agent may write a rendering of the problem, such as Markdown, while every CLI that runs a method writes the JSON form under `--error-format json`. A downstream method whose declared inputs the upstream's working memory cannot satisfy fails with an `input.missing` problem naming the input, where it raised an error listing what the upstream held and what the downstream expected, and when it cannot satisfy several inputs, the problem names the first in authored input order and its `errors` lists every one in that order.
- **A failed output validation is a `pipe.output_invalid` problem (Breaking)** (`implementers/runtime.md`): a runtime whose validation of a pipe's output against its declared concept fails reports a `pipe.output_invalid` problem whose `location.pipe` is the failing pipe's code and whose `location.path` lists the pipe codes from the run's main pipe down to it, where it reported the pipe code and the step index in a form of its own.
- **Documentation versions served on mthds.ai**: this release stops serving `7.0.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `8.0.0`, which `/latest/` also serves, and `7.0.1`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

## [v7.0.1] - 2026-10-16

**MTHDS standard 7.0.1 · MTHDS Protocol 1.0.0**

### Changed

- **The bundled MTHDS schema does not check every `function_name` segment yet** (`mthds_schema.json`): the published schema, generated by pipelex v0.87.0, rejects nothing this standard allows, but it still accepts a `function_name` segment that is not a Python identifier or is a Python keyword, and one that NFKC normalization would change, such as one holding the ligature `ﬁ`, all of which this standard rejects. A later release of this site publishes the schema of the pipelex release that checks them.
- **Documentation versions served on mthds.ai**: this release stops serving `6.0.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `7.0.1`, which `/latest/` also serves, and `7.0.0`, and keeps both numbered directories out of search indexes, so that only `/latest/` is indexed.

### Fixed

- **The bundled MTHDS schema describes `function_name` as an import path (Breaking)** (`mthds_schema.json`): the published schema is now the one generated by pipelex v0.87.0, which describes a `PipeFunc`'s `function_name` as the function's import path from the root of the method tree and refuses one with no dot, such as `capitalize`, or with an empty segment, so a tool validating against it now flags a name it used to accept. This closes the first part of the gap the v7.0.0 entry names. The schema also describes a PipeDocGen's `template_file` as a path relative to the bundle's file that names a file inside the method tree, written with forward slashes.

## [v7.0.0] - 2026-10-15

**MTHDS standard 7.0.0 · MTHDS Protocol 1.0.0**

### Highlights

**A method is the tree of files under its root, and it travels whole.** A new specification page defines which files belong to a method beside its bundles, among them its Python modules, templates, images and `requirements.txt`, and how they are named, referenced and digested. A `PipeFunc` now names a function of that tree by its import path, the run and validate routes carry the whole tree as `files`, sending a file the runner already holds by its hash, and the lock records each package's tree digest. Because a `function_name` with no dot, a request carrying `mthds_contents` and a lock carrying `hash` are no longer valid, the standard moves to `7.0.0`, and **the protocol moves to `1.0.0`**.

### Added

- **The method tree** (`spec/method-tree.md`): a new specification page defines a method as the tree of files under its root, so its Python modules, templates, images, `requirements.txt` and `README.md` travel with its bundles. A file belongs unless a path segment starts with a dot, it lies in a `__pycache__`, `node_modules`, Python virtual environment, nested repository (a directory below the root holding any entry named `.git`) or nested package (a directory below the root holding its own `METHODS.toml`, which travels as a tree of its own), or the tree's own `.gitignore` files or the manifest's `exclude` ignore it, and a symbolic link, like a `.gitignore` file whose bytes are not UTF-8, is an error; the page also defines tree paths, file references resolved inside the tree with `..` allowed, the tree digest with its `LC_ALL=C` and `sha256sum` reference pipeline, and the file entry that carries a file as text, as `{ "base64" }` or as `{ "sha256", "size" }`. Two tree paths whose Unicode full case foldings are equal, such as `straße.txt` and `STRASSE.txt`, never share a tree; patterns and file references are normalized to NFC before they are used, a reference resolving to the root, with or without a trailing `/`, is refused as not in the tree, and a URL in a template with a scheme, an authority or no path is not a file reference; and a map of file entries refuses a key not already in NFC, a key given twice inside an entry object, Base64 whose pad bits are not zero and a `size` written `13.0`.
- **`[package] exclude`** (`spec/manifest-format.md`): a manifest may list patterns in `.gitignore` syntax naming files to keep out of the method tree without keeping them out of git.
- **`requirements.txt`** (`spec/method-tree.md`): a method declares the third-party Python packages its functions import in a `requirements.txt` at its root, one PEP 508 requirement per line, with no URL, option or include, and a runtime that cannot satisfy it should refuse the method when it loads, naming the packages.
- **The blob routes** (`spec/protocol.md`): a runner that keeps a blob store declares `blob_store: true` in `GET /version` and serves `POST /blobs/missing`, which answers which of a sender's blobs it lacks and where to upload each, and a runner that stores the bytes itself serves `PUT /blobs/{sha256}` as that upload target, so an unchanged method is sent by hash and uploads nothing.

### Changed

- **Run and validate requests carry the method's files (Breaking)** (`spec/protocol.md`, `spec/openapi/mthds-protocol.openapi.yaml`): `POST /execute`, `POST /start` and `POST /validate` take `files`, a map from tree path to file entry holding the method's whole tree, in place of `mthds_contents`, and a request without `pipe_code` starts at the manifest's `main_pipe` or the one `main_pipe` its bundles declare rather than at the first bundle's. A hash entry the runner does not hold is a `422` whose `missing_blobs` lists the hashes; a client sends `{ "main.mthds": "<contents>" }` where it sent `["<contents>"]`, and the protocol moves to `1.0.0`.
- **`function_name` is an import path (Breaking)** (`spec/mthds-format.md`): a `PipeFunc` names its function by its Python import path from the root of the method tree, normalized to NFC and split at its last dot into a module of the tree and the function's name, so a name with no dot, which named a function registered with the runtime, is rejected, and so is a segment that NFKC normalization would change, such as one holding the ligature `ﬁ`, since Python would import another file than the tree holds. An author moves the function into a module of the method's folder and writes, for example, `function_name = "funcs.text_utils.capitalize"`.
- **The root of a `.mthds` file named alone (Breaking)** (`spec/method-tree.md`, `spec/manifest-format.md`): a bundle or a directory handed over is rooted at the nearest directory holding `METHODS.toml`, found by Manifest Discovery, which now stops at an entry named `.git` of any kind, a submodule's or a worktree's file and a symbolic link included; with none, a directory is its own root and a bundle named alone is a tree of that one file, so a file reference from it to a file beside it is refused. An author runs the method's directory instead, or adds a `METHODS.toml`.
- **The lock records tree digests (Breaking)** (`spec/lock-format.md`): a locked entry's `hash` is now `digest`, the tree digest of the fetched package, replacing a byte hash that concatenated paths and contents with no separator and so could give two different directories one hash. A lock carrying `hash` is refused when parsed, with a message that `lock` regenerates it, and no old hash is ever verified.
- **A fetched package is read from its commit (Breaking)** (`packages/distribution.md`, `spec/namespace-resolution.md`): a fetched package's tree is read from the resolved commit's git objects as stored, with no checkout filter, line-ending conversion or `export-ignore` applied, and filtered by the membership rule with that commit's own `.gitignore` files, so its digest is the same on every machine and a file committed despite a pattern that matches it is out of the package. The global cache holds each package's tree and nothing else, and a reader takes a cached copy's files as the tree, as written, without applying the membership rule again.
- **The bundled MTHDS schema does not describe `function_name` as an import path yet** (`mthds_schema.json`): the published schema is still the one generated by pipelex v0.82.0, which predates this release's PipeFunc change and accepts any string as `function_name`, described as the name of the function to call. It rejects nothing this standard now allows, but it still accepts a `function_name` with no dot, such as `capitalize`, a segment that is not a Python identifier or is a Python keyword, and a segment that NFKC normalization would change, such as one holding the ligature `ﬁ`, all of which this standard rejects. A later release of this site publishes the schema of the pipelex release that implements the change.
- **Documentation versions served on mthds.ai**: this release retires no version, so every link into `6.0.0` keeps resolving. The site serves `7.0.0`, which `/latest/` also serves, and `6.0.0`, and keeps the numbered `7.0.0` directory out of search indexes as it does `6.0.0`, so that only `/latest/` is indexed.

## [v6.0.0] - 2026-10-11

**MTHDS standard 6.0.0 · MTHDS Protocol 0.7.0**

### Changed

- **Stored names are plain input names (Breaking)** (`spec/mthds-format.md`): every name under which a step stores a value in working memory, namely a pipe step's or a PipeParallel branch's `result`, the `batch_as` of a step or a branch, and a PipeBatch's `input_item_name`, must now take the form of a plain input name matching `[a-z][a-z0-9_]*`, as a binding step's `result` already did, and a name in any other form, such as `Pages` or `a.b`, is rejected as `invalid_input_name`. An author renames such a name to a plain one, such as `pages`, along with every input, binding path, `batch_over` and PipeParallel output field that reads it.
- **The bundled MTHDS schema checks stored names (Breaking)** (`mthds_schema.json`): the published schema now refuses a stored name that is not a plain input name matching `[a-z][a-z0-9_]*`, namely a PipeSequence step's or a PipeParallel branch's `result` and `batch_as`, and a PipeBatch's `input_item_name`, where it refused only the reserved `_bound_` prefix before, so a tool validating against it now flags a name such as `result = "Pages"` or `batch_as = "a.b"` that it used to accept. The schema has carried this rule since pipelex v0.80.0.
- **The bundled MTHDS schema describes the new PipeJudge (Breaking)** (`mthds_schema.json`): the published schema, now the one generated by pipelex v0.82.0, carries the PipeJudge of standard 5.0.0, which closes the gap the v5.0.0 entry names. It requires `prompt`, the evidence template, beside exactly one of `question` and `questions`, and requires both `yes` and `no` in a `criteria` table, so a PipeJudge with no `prompt`, one that wrote its question in `prompt` alone, and a `criteria` table declaring one side no longer validate. It accepts a rating level written as a table of `label` and `description` (`JudgeRatingLevel`), every level of one scale carrying a label or none of them, and the multi form's `questions`, a table of at least one question keyed by name whose values are closed `JudgeQuestionBlueprint` tables of a required `question` and optional `options`, `levels`, `criteria` and `threshold`, those four fields being refused on the pipe itself beside `questions`. It does not enforce the value rules the standard sets on those fields yet, on the pipe or on each of its `questions`: it still accepts `options` beside `levels`, `criteria` or `threshold` beside either, fewer than two options or levels, empty option keys, levels and criteria, a level table carrying neither `label` nor `description`, and a `threshold` outside the open interval from 0 to 1, all of which the standard rejects. A later release of this site publishes the schema of the pipelex release that enforces them.
- **Documentation versions served on mthds.ai**: the site no longer serves any version older than `6.0.0`, the first built with the cookie consent banner, through a new `[tool.mthds.docs] floor` in `pyproject.toml` that retires every published version below it, the release before the current one included. This release stops serving `5.0.0`, `4.0.0` and the formerly pinned `0.10.0`, so links into those versions no longer resolve and should point at `/latest/`. The site serves `6.0.0` alone.

### Fixed

- **Analytics on mthds.ai wait for consent**: the site asks for consent before loading PostHog and before fetching the repository's star and fork counts from GitHub, with no purpose ticked in advance, and clears what PostHog stored in the browser when consent is refused or withdrawn. Its footer links the privacy policy and a "Cookie settings" link that reopens the choice.

## [v5.0.0] - 2026-10-09

**MTHDS standard 5.0.0 · MTHDS Protocol 0.7.0**

### Highlights

**A PipeJudge judges the evidence its prompt presents, and can ask several questions about it at once.** `prompt` is now the evidence template, written like a PipeLLM's prompt, and the closed question is always written in `question`, or as several `questions` whose verdicts fill one structured output. Rating levels may carry labels, which the `Rating` native reports, so the native set is re-pinned at `5.0.0`. Because a PipeJudge written for 4.0.0 is no longer valid, the standard moves to `5.0.0`, and the protocol stays at `0.7.0`.

### Added

- **Several questions in one PipeJudge** (`spec/mthds-format.md`): a PipeJudge may set `questions`, a table keyed by question name, instead of `question`, and each question carries its own `options`, `levels`, `criteria` and `threshold`. Every question is answered independently over the same evidence, and the output is a structured concept whose fields are exactly the question names, each declared as the verdict native of its question's kind or a concept that refines it.
- **Refusals** (`spec/mthds-format.md`): a judging model may refuse a question, and a refusal never becomes a verdict. With `question`, a refused question fails the run; with `questions`, it leaves its field absent when the field is optional and fails the run when the field is required.
- **Labelled rating levels and `Rating.label` (Breaking)** (`spec/native-concepts.md`, `spec/mthds-format.md`): a rating level may be a table carrying a `label`, a `description` or both, the labels of a scale being all present or all absent and distinct, and the `Rating` native gains an optional `label` holding the label of the selected level, copied from the declaration. The native set is re-pinned at 5.0.0, so a crate normalized at 5.0.0 materializes the new `Rating` and gets a new fingerprint.

### Changed

- **PipeJudge judges an evidence prompt (Breaking)** (`spec/mthds-format.md`): `prompt` is now a required template presenting the evidence, and the question is always written in `question`, which `prompt` no longer stands for. The judging model sees only what the templates read, so every declared input must be read by `prompt` or by a question and an unread input is rejected, as on the other inference operators; an image or a document the prompt reads is presented with it, and a question may read neither. A PipeJudge written for 4.0.0 adds a `prompt` that presents its inputs, such as `prompt = "@message"`, and one that spelled its question `prompt` renames that field `question`.
- **Yes/no criteria declare both answers (Breaking)** (`spec/mthds-format.md`): a `criteria` table now carries both `yes` and `no`, each non-empty, and a table declaring one side is rejected. An author who knows only when the answer is no writes the yes side as its complement.
- **The bundled MTHDS schema does not describe the new PipeJudge yet** (`mthds_schema.json`): the published schema is still the one generated by pipelex v0.75.0, which predates this release's PipeJudge changes. It rejects a `prompt` set beside `question`, a `questions` table and a rating level written as a table, all of which this standard allows, and it still accepts a PipeJudge with no `prompt`, a `prompt` standing in for the question, and `criteria` declaring only one side, all of which this standard rejects. A later release of this site publishes the schema of the pipelex release that implements these changes.
- **Documentation versions served on mthds.ai**: this release stops serving `3.0.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `5.0.0`, `4.0.0` and the pinned `0.10.0`.

### Fixed

- **What the hosted schema describes** (`tooling/json-schema.md`): the JSON Schema page no longer says that the hosted `mthds_schema.json` always matches the latest standard. It now says that the schema is generated by the reference implementation, so it can lag a release of the standard that changes the language, and that the changelog entry of such a release names the changes the hosted schema does not describe yet.

## [v4.0.0] - 2026-10-06

**MTHDS standard 4.0.0 · MTHDS Protocol 0.7.0**

### Highlights

**A pipe's inputs name whole concepts, and a sequence binds the fields its steps read.** An input name is a plain name on every pipe, so a dotted input such as `"page.page_view" = "Image"` is refused, and a PipeSequence gains the binding step, which copies the value at a path into working memory under a new name, its concept derived from the declared structure the path walks. A dotted `batch_over` becomes a binding followed by a batch. Because a bundle that declared a dotted input is no longer valid, the standard moves to `4.0.0`; the native set stays pinned at `3.0.0`, and the protocol stays at `0.7.0`.

### Added

- **The binding step** (`spec/mthds-format.md`): a PipeSequence step is now either a pipe step or a binding step, `{ from = "invoice.total", result = "total_amount" }`, which stores a deep copy of the value at a path in working memory under a new name, its concept derived before any run from the declared structure the path walks. A path crossing a list maps over every item and flattens into one list, a path reaching nothing records an absence under the optionality model rather than failing, and a bare name such as `from = "departure_board"` binds a renamed copy. A PipeParallel branch stays a pipe step, and a compliant implementation reports a malformed binding step, or one placed in a branch, as `binding_step_invalid`, and a path the declared structures cannot walk as `binding_path_unresolved`.

### Changed

- **Dotted `batch_over` (Breaking)** (`spec/mthds-format.md`): a dotted `batch_over` such as `catalog.pages` is now defined as a binding of that path followed by a batch over the bound list, so it derives its concept, crosses lists and records absences exactly as a binding step does. A dotted `batch_over` that breaks the binding step's path grammar, or that sits on a PipeParallel branch, since a branch cannot bind, is now rejected as `binding_step_invalid`, and one whose path derives a single value is rejected before any run. An author writes the path as field names separated by single dots, points the batch at a path that crosses a list, and binds the field a branch needs in the calling sequence, in a step before the PipeParallel step, so that the branch's plain `batch_over` names the bound list. Names starting with `_bound_` are reserved for the private names an implementation binds a dotted `batch_over` under, so a pipe step's or branch's `result`, `batch_as` or plain `batch_over`, or a PipeBatch's `input_item_name`, taking that prefix is now rejected as `invalid_input_name`, and an author renames it.
- **The bundled MTHDS schema (Breaking)** (`mthds_schema.json`): a PipeSequence step is now either a pipe step or a binding step, the binding step being a closed table of `from`, which follows the path grammar, and `result`, a plain input name; a PipeParallel branch is a pipe step whose `batch_over` carries no dot; a sequence step's dotted `batch_over` follows the path grammar; and every `inputs` table, like a PipeBatch's `input_list_name`, accepts only plain input names matching `[a-z][a-z0-9_]*`. The schema also refuses the reserved `_bound_` prefix on the fields the specification reserves it on, and it now carries the PipeJudge blueprint, which the previous copy predated, and the PipeDocGen blueprint, which this specification does not define yet. This copy is the schema generated by pipelex v0.75.0, the release that carries these changes.
- **Documentation versions served on mthds.ai**: this release stops serving `2.1.1`, the last version left on the 2.x line, so links into that version no longer resolve and should point at `/latest/`. The site serves `4.0.0`, `3.0.0` and the pinned `0.10.0`.

### Removed

- **Dotted input names (Breaking)** (`spec/mthds-format.md`): an input name is a plain `snake_case` name on every pipe, so a dotted key such as `"page.page_view" = "Image"` is rejected as `invalid_input_name`, and so is a dotted `input_list_name` on a PipeBatch; every operator now matches a template variable to a declared input by its root alone. Every operator that handles a value according to its concept now handles a template variable according to the concept its path reaches through the root's declared concept, so PipeLLM attaches `@page.page_view` on `page = "Page"` as an image and PipeImgGen injects it as a reference image. A bundle that declared a dotted input declares the root with its whole concept instead and reads the field through it in the template (`page = "Page"`, read as `@page.page_view`), or has the calling sequence hand the field over under a plain name with a binding step.

## [v3.0.0] - 2026-10-04

**MTHDS standard 3.0.0 · MTHDS Protocol 0.7.0**

### Highlights

**A method can ask a model for a verdict, and get its uncertainty back with it.** `PipeJudge` puts one closed question to a judging model and returns a `YesNo`, `Choice` or `Rating`, the native set being re-pinned at 3.0.0 to carry those verdicts. **The protocol moves to `0.7.0`** to list the models that serve it under a new `judgment` category, and a client reading a model list now keeps going when it meets a category it does not recognize.

### Added

- **PipeJudge** (`spec/mthds-format.md`): a new operator asks a judging model one closed question about its inputs — yes or no, one key out of its `options`, or one index into its `levels` — and returns the verdict as a `YesNo`, `Choice` or `Rating` carrying whatever uncertainty the model reports, with an optional `threshold` deciding a yes. Its template field is `question`, with `prompt` read as a synonym, and its inputs reach the model by name as the material to judge, so unlike the other inference operators it does not reject an input its question never references.
- **The verdict natives `Choice` and `Rating`, and `YesNo`'s `probability` (Breaking)** (`spec/native-concepts.md`): the native set is re-pinned at 3.0.0, adding `Choice` (a required `choice`, optional `confidence` and `probabilities`) and `Rating` (a required `level`, optional `confidence`, `probabilities` and `position`), and an optional `probability` on `YesNo`. A bundle declaring its own `Choice` or `Rating` concept must rename it, since native codes are reserved, and a crate normalized at 3.0.0 materializes the new `YesNo` and so gets a new fingerprint. The input-form descriptor keeps `YesNo` a `boolean`, the output-form descriptor now states a `YesNo` as an `object` carrying `yes_no` and `probability`, and both state `Choice` and `Rating` as `object`s.
- **The `judgment` model category (Breaking)** (`spec/protocol.md`): `GET /models` lists a model that serves `PipeJudge` under the category `judgment`, and its `?type=` filter accepts the value; a client that checks a deck entry's `type` against the previous closed set fails on such an entry until it follows the reader rule below. The protocol page now defines a model category as a settings family of the language, with a table giving each category's settings family and the pipes that name its models, and the protocol adds a category in its next minor version whenever the standard adds a settings family.

### Changed

- **A client accepts a model category it does not recognize (Breaking)** (`spec/protocol.md`): a client reading a model list must not fail it because an entry carries a category it does not recognize; it keeps that entry with its raw value or leaves it out. A runner still emits only the protocol's categories, reports a vendor's own model family under an extension property, and answers an undefined `?type=` value with a `422`. `spec/versioning.md` now counts a new value of an enumerated response field as a minor protocol change, so this release's `judgment` category moves the protocol to `0.7.0` rather than to `1.0.0`.
- **PipeImgGen, PipeSearch and PipeCompose reject a declared input they never read (Breaking)** (`spec/mthds-format.md`): as for PipeLLM, every declared input must be referenced by the fields that read the pipe's inputs — `prompt` or `negative_prompt` for PipeImgGen, `prompt` for PipeSearch, the template for PipeCompose, and in construct mode every `from` path and field template, nested constructs included — and an optional input is not exempt. A new section, Inputs Read Through Templates, states when a template variable reads an input, including a dotted input name. A bundle declaring an input one of these pipes never reads must reference it or remove it from `inputs`.
- **Documentation versions served on mthds.ai**: this release stops serving `2.1.0`, so links into that version no longer resolve and should point at `/latest/`. The site serves `3.0.0`, `2.1.1` and the pinned `0.10.0`.

## [v2.1.1] - 2026-09-19

**MTHDS standard 2.1.1 · MTHDS Protocol 0.6.0**

### Changed

- **Documentation versions served on mthds.ai**: the site now serves the current standard, the release before it and each version pinned under `[tool.mthds.docs] retain` in `pyproject.toml` — today `0.10.0`, the last 0.x standard — and every deploy retires the rest, while `make docs-retention` prints what the next deploy would keep and retire. This release stops serving `2.0.0`, `0.9.0`, `0.8.0`, `0.7.0`, `0.6.0`, `0.5.0`, `0.4.1`, `0.4.0` and the unlisted `0.1.2` directory, so links into those versions no longer resolve and should point at `/latest/`.

## [v2.1.0] - 2026-09-19

**MTHDS standard 2.1.0 · MTHDS Protocol 0.6.0**

### Highlights

**A stuff has one shape wherever it travels, and the standard now says so.** Every surface that carries a value — the CLI's `--inputs` and stdin, the `--with-memory` envelope, a runner's `pipe_output`, a file written from a working memory — spells it `{"concept": "<key>", "content": …}`, where the key is the string the library crate files the concept under. The concept's definition stays in the library and never travels beside the value it describes.

### Changed

- **A stuff's `concept` on the wire is its crate key (Breaking)** (`spec/cli-io-contract.md`): the CLI I/O Contract now states the shape a stuff takes wherever it travels — `--inputs`, stdin, the `--with-memory` envelope, a runner's `pipe_output` and any file written from a working memory — as `{"concept": "<key>", "content": …}`, `concept` being the string the library crate keys the concept under: `<domain>.<Code>` for the method's own and native concepts, `<package_address>::<domain>.<Code>` for a dependency's. The concept's definition belongs to the library and never travels beside a stuff. A runtime must emit that string and must not emit an object in its place; on input it may also accept a package-qualified reference, a bare code or a bare value as a convenience. The `--with-memory` example, which showed `concept` as an object, now agrees with the rule, and the protocol page says the same of `pipe_output`.
- **Versioning** (`spec/versioning.md`): the CLI I/O contract joins what the standard version governs, with the reading that a wire rule leaving every authored document valid is a MINOR change marked breaking for implementations; and the shape of a stuff inside the protocol's inputs and `pipe_output` is the standard's, so a change to it moves no protocol number.

### Fixed

- **The `RunRequest` example on the protocol page** (`spec/protocol.md`): its `Document` input named the concept by its bare code and gave the content a `file_path` field the native concept does not have. It now reads `native.Document` with a `url`, the concept's one required field.

## [v2.0.0] - 2026-09-14

**MTHDS standard 2.0.0 · MTHDS Protocol 0.6.0**

### Highlights

**The standard version and the specification's release version are now one number, cut at `2.0.0`.** The breaking changes shipped in `v0.8.0`, `v0.9.0` and `v0.10.0` were made while the standard still read `1.0.0`; this release accounts for them with a major cut, writes down the rule every later release follows, and adds a check that keeps every stated copy of the two numbers in agreement. **A pipe's output gets a presentation descriptor of its own**, the counterpart of the input-form descriptor, so a result can be shown or typed without schema heuristics.

### Added

- **Versioning** (`spec/versioning.md`): New specification page defining how MTHDS is versioned — the standard version, which covers the language, the native set and the manifest, lock, crate and namespace formats, and the protocol version, which covers the HTTP runner contract alone and moves independently. It states what bumps each and where each is written, that a recommended extension field on the validate response does not move the protocol version, and that every changelog heading from `v2.0.0` onward names the standard and protocol versions of its release.
- **A version-consistency check** (`make version-check`): every written copy of the standard and protocol versions — the versioning page, the manifest specification and guides with the `mthds_version` constraints in their example manifests, the roadmap, the agent guide, the OpenAPI document, the protocol page and the changelog's topmost heading — must agree, or the check names each disagreeing site and fails. It runs in `make docs-check` on every documentation pull request and in the `changelog-check` and `version-check` release gates; the versions at which the native set and the intent vocabulary are pinned are excluded, since each lags the current version by design.
- **Output-Form Descriptor** (`spec/output-form-descriptor.md`): New specification for the presentation view of what a pipe resolves to — one field descriptor per pipe, stating its output's kind, nesting and constraints, so that showing a result or generating a type for it needs no schema heuristics. It reuses the input-form descriptor's field descriptor and states only what an output position changes: no `presence` and no `gating`, the fixed node name `output`, `required` always `true` with possible absence left to the contract's `optional`, and the plural wrap that makes a `Concept[]` output a `list` node whose `item` is the element. Pipe I/O Contracts, the Input-Form Descriptor, the Library Crate Format and the `.mthds` File Format now point at it.
- **`output_form` on the validate response**: a recommended extension field, on the same terms as `pipe_io_contracts` and `input_form` — a runner reporting it uses this shape under this name, and a runner omitting it is still conformant. No base field and no route changes, so the protocol version does not move.

### Changed

- **The standard version is the specification's release version, cut at `2.0.0` (Breaking)**: the specification's release, its changelog heading and `MTHDS_STANDARD_VERSION` in every implementation are one number, so an implementation of this release reports `2.0.0`. The version moves forwards rather than down to the `0.x` line, so a manifest constraint of `>=1.0.0` stays satisfiable; a crate stamped `1.0.0` predates native-set pinning, and re-normalizing it restamps it at the set pinned in `2.0.0`.
- **Pinned sets are identified by the version in which they last changed**: an implementation of standard version `V` materializes the native set, and resolves the intent vocabulary, of the greatest pinned version less than or equal to `V`, so implementations on different patch or minor versions still byte-agree on materialized natives and on crate fingerprints. The intent vocabulary, which named itself only as "this version", is now pinned at `2.0.0`.
- **The protocol version is reconciled at `0.6.0`**: the conformance statement in `spec/protocol.md` said v0.1 beside a `0.6.0` example, and now agrees with the OpenAPI document and the shipped client libraries. The protocol page states the protocol's own bump rule.
- **`mthds_version` examples require `>=2.0.0`** in the manifest specification, the manifest guide and the package-creation guide, so a package created by following the documentation declares the standard it was written against.

### Fixed

- **The reference runner's license on the runtime page**: `implementers/runtime.md` called `pipelex-api` MIT. It now says the runner is source-available under the Elastic License 2.0, and that the license is the implementation's alone: the standard and its OpenAPI document stay MIT, and any runtime may implement the protocol under its own terms.
- **The version-check workflow passes pull requests into `main` that are not releases**: `exit 0` in its branch-detection step ended that step rather than the job, so a non-release pull request went on to compare `pyproject.toml` against an empty release version and failed.
- **Archived 2.x documentation versions are kept out of search indexes**: the root `robots.txt` and the `noindex` headers matched `/0.` only, so `/2.0.0/` would have been indexed as a duplicate of `/latest/`. Both lists now cover each major release line.

## [v0.10.0] - 2026-09-02

### Added

- **Future Directions** (`packages/future-directions.md`): New page preserving the package ecosystem's ambitions — typed signature search, the Know-How Graph, signed manifests, and registry proxy/mirror chains — explicitly as non-normative directions, kept distinct from the specified system.
- **Schema updates for pipelex v0.55.0:** `docs/mthds_schema.json` gains the `hints` members on concepts and structure fields, the `InputSlotBlueprint` (the expanded input slot form), and `PipeLLMBlueprint.templating_style`. The pipe-level `templating_style` is now documented in the `.mthds` file format specification, in both its accepted forms.

### Changed

- **The package system specification is rewritten to the decided design.** The packaging corpus — manifest, lock, resolution, crate, distribution, and registry pages — now describes one coherent, committed system rather than a mix of live rules and speculative plans.
- **The package management CLI group is renamed** from `mthds pkg` to `mthds package` (breaking).
- **Manifest (`METHODS.toml`) rules (breaking):** `name` is strictly required and serves as the package identity (the directory-name-match rule is deleted), and `main_pipe` is auto-exported rather than requiring an explicit `[exports]` entry.
- **Version resolution commits to Minimum Version Selection (breaking):** Constraints are read strictly as floors. `update` raises floors to the latest available versions and re-locks; `add` records the added dependency's latest version as the new floor.
- **Lock file semantics:** `methods.lock` is specified as a regenerable verification record with semantic identity. Entries pin a semantic `fingerprint`, the resolved `commit` SHA, and a `source` clone URL that consistently carries its `.git` suffix.
- **Library crate keyspace:** The multi-package keyspace uses host-relative `::` address keys. Dependency-contributed entries are keyed by package address (`github.com/acme/legal-tools::legal.ContractClause`), so no two packages can collide.
- **Cross-package visibility:** A reference to a dependency's non-exported pipe is diagnosed as a validation error naming the export surface, instead of being silently omitted at load time.
- **Distribution and caching:** The versioned reference grammar (`<address>[@<tag>]`) is formalized, along with the two-cache system — the global VCS cache and the project-local method cache.
- **The registry specification is re-scoped** to its implemented surface: index, package pages, text search, validation badges, and freshness signals.

### Fixed

- **The VCS fetching algorithm derives the clone URL from the repository segments.** The implementer guide told implementations to prepend `https://` and append `.git` to the whole package address, which produces a nonexistent URL for a package in a library repository; it now follows the Clone URL Derivation rule and uses the hostname plus the first two path segments.
- **`LLMSetting.prompting_target` is gone from the language and format documentation.** The field was removed from a schema whose `LLMSetting` is closed, so the pages that still advertised it described input the schema rejects.
- **The export surface in the language guide includes manifest main pipes.** A pipe made public solely by `[package].main_pipe` was public per the specification and private per the guide.
- **The determinism and regeneration guarantees state their real precondition.** Resolution and lock regeneration were described as holding under an "unchanged published tag set" and "regardless of when you run the resolver"; both are conditioned on which version tags exist *and* which commits they point at, since tags may be added, deleted or re-pointed. The lock file is regenerable and still the record of what was fetched — not "regenerable rather than load-bearing".
- **The documentation build is gated on the pull requests that carry the work.** `docs-check` now triggers on pull requests targeting `dev` as well as `main`, and `CHANGELOG.md`, `CODE_OF_CONDUCT.md` and `LICENSE` join the path filters, so an edit to any snippet-included repo-root file triggers the strict build.

### Removed

- **Deprecated schema fields:** `LLMSetting.prompting_target` and its `PromptingTarget` definition are gone from the MTHDS schema, having already been dropped from the language.
- **Speculative registry pages:** `packages/registry-search.md` and `packages/registry-distribution.md` are removed; their implemented content merged into the registry overview and their speculative content moved to Future Directions.
- **Speculative registry CLI commands:** `search`, `graph`, `inspect` and `index` are removed from the CLI reference, which now documents only the live manifest and dependency lifecycle.

## [v0.9.0] - 2026-08-26

### Added

- **Pipe I/O Contracts** (`spec/pipe-io-contracts.md`): New specification for the per-pipe map of declared input and output slots, stating each slot's concept reference, presence, multiplicity, and JSON schema. A plural slot's schema is an array wrapper carrying `minItems`/`maxItems` exactly on the fixed arm, so a stock validator enforces a declared count; concept identity is read from `concept_ref`, never sniffed out of the schema.
- **Input-Form Descriptor** (`spec/input-form-descriptor.md`): New specification for the ordered presentation view of a method's inputs — the artifact a renderer turns into a fill-in form with no schema heuristics, no hardcoded native table, and no description matching. Field kinds are assigned by ordered tables rather than inference, with a mandatory `unknown` escape hatch, and `gating` is kept deliberately distinct from `required`.
- **Intent Hints** (`spec/intent-hints.md`): New specification for an optional, non-normative presentation intent layer. A `hints` table attaches to a concept, a structure field, or a pipe input slot, with one defined key `intent` over a closed vocabulary (`prose`, `label`, `rating`, `quantity`). Execution and validation never read hints, and consumers that ignore them stay correct.
- **Library Crate Format** (`spec/library-crate.md`): New specification for the flat, fully-qualified, self-contained, fingerprinted snapshot a library resolves into — closure assembly, the normalization pass, the semantic-hash fingerprint, both encodings, and the sufficiency guarantee.
- **Native Concept Definitions** (`spec/native-concepts.md`): New specification pinning the normative blueprint form of every native concept per standard version. Implementations MUST materialize natives by lookup into the pinned set, never by reflection over their own runtime types — which is what makes crate fingerprints byte-agree across implementations.
- **Optionality** (`language/optionality.md`): Documented first-class presence markers for pipe inputs and outputs (`?` optional, `!` forced), recorded absences, liftable pipes, guarded template requirements, and the matching diagnostics.
- **Native concepts `YesNo`, `Date`, `Time` and `Composite`:** All four now appear in the documented native set. `Time` (a time of day, optionally with a UTC offset) is new to the standard and joins the reserved native codes — **breaking** for a bundle that declared its own `Time`. The other three already existed and gained the documentation they were missing.
- **Field types `datetime` and `time`:** The concept structure language gains `datetime` (a point in time, already accepted by the reference implementation but absent from the field-type table) and `time` (a time of day), completing the temporal triple alongside `date`.
- **Expanded input slot form:** An input slot may now be written as a table, `name = { concept = "Ref", hints = { ... } }`, to carry intent hints and future per-slot authoring fields. The string form is unchanged and exactly equivalent to a `concept`-only table.
- **Contract-only pipe signatures:** A `[pipe.*]` section may declare inputs and outputs with no implementation by omitting `type`.

### Changed

- **`native.Image`, `native.Date`, `native.Html` (breaking):** `Image` flattens its nested size object into paired optional `width`/`height` integers; `Date` declares real structure (`date` required, `time` optional) instead of being structureless; `Html` makes `css_class` optional, leaving `inner_html` as its only required field — the requirement was a modeling accident that forced every generating pipe to invent a class name for content needing no wrapper.
- **PipeParallel output model:** Branch results are now always combined into the pipe's declared `output`, which must be `Composite` or a structured concept whose fields match the branch `result` names. `combined_output` is removed; `add_each_output` only exposes branch outputs individually.
- **`Concept[1]` is a single value:** The multiplicity suffix table read `[N]` as a fixed-length list for N ≥ 1, making `Concept[1]` a one-item list on paper while every artifact reporting multiplicity treats it as a plain single value. `[N]` is now a list for N ≥ 2, `[1]` is a way of writing `Concept`, and `[0]` is invalid — so a fixed count on any wire is always greater than one.
- **Structure-field validation:** A field blueprint's keys are a closed set, so a hopeful key (`minimum`, `examples`, `unit`, …) is rejected rather than validating green and being silently dropped. A field MUST NOT declare both `required = true` and `default_value` — two contradictory instructions on one field. The long-accepted bare-string field form (`summary = "A one-line summary"`) is now documented.
- **Library crate normalization:** Native materialization is transitively closed — a crate carries exactly the least native set covering every native the library references and the references inside the pinned definitions themselves, since both a missing and a padded entry are wrong for a hashed member. Corrected the merged-keyspace and schema-scope claims: two packages may declare the same domain, so a bare `domain_path.Code` key is not a global identity, and a crate document is not an instance of `mthds_schema.json`.
- **HTTP runner protocol:** The validate response's `is_valid: true` arm SHOULD carry `pipe_io_contracts` and `input_form`. Base fields are unchanged and a conformant runner may omit both; what is fixed is that a runner reporting them reports those shapes under those names.
- **Bundled MTHDS schema:** Updated the committed `mthds_schema.json` to pipelex `v0.41.0` — `PipeSignatureBlueprint`, image-size additions, removal of `PipeParallelBlueprint.combined_output`, and the `datetime` and `time` field types. That last pair is the user-visible half: a `.mthds` declaring either was valid at runtime but rejected by this copy.
- **Bare pipe references (clarification):** Namespace Resolution now explains why no-fall-through is load-bearing — bare references are exempt from the export visibility check precisely because they cannot leave their own domain, so a resolver falling through to other domains would make `[exports]` unenforceable. The rule itself is unchanged.

### Removed

- **`type = "PipeSignature"`:** No longer author-facing syntax. A contract-only signature omits `type` instead.

## [v0.8.0] - 2026-06-22

### Removed

- **Native concept `ImgGenPrompt` (breaking):** Dropped `ImgGenPrompt` from the built-in native concepts. It was structurally identical to `Text` — a built-in concept with no distinct content payload — and `PipeImgGen` never depended on it. **Migration:** replace `ImgGenPrompt` (or `refines = "ImgGenPrompt"`) with `Text` in any `.mthds` bundle.

### Changed

- **PipeImgGen documentation:** Clarified the input model across the language reference and the normative spec. `PipeImgGen` carries a required `prompt` string template (plus an optional `negative_prompt`) and injects its declared `inputs` into that template — `Text` inputs via `$variable`/Jinja2 interpolation, and `Image` inputs (single or list) as reference images rendered to `[Image N]` tokens for image-to-image and editing workflows — rather than consuming a dedicated prompt concept. Added reference-image examples. The `negative_prompt` is a full template like `prompt`: its variables are subject to the same validation (every referenced variable must be a declared input) and the same `$`/`@` shorthand preprocessing.

### Fixed

- **Native-concept lists:** Completed and aligned the inline native-concept lists in the validation rules, namespace resolution, and registry indexing references — they were missing `SearchResult`. All native-concept lists across the docs now share one canonical order (`Dynamic`, `Text`, `Image`, `Document`, `Html`, `TextAndImages`, `Number`, `YesNo`, `Date`, `Page`, `JSON`, `SearchResult`, `Anything`, `Composite`).

## [v0.7.0] - 2026-06-17

### Added

- **Docs analytics:** Add Vercel Web Analytics to the documentation site — a deferred `/_vercel/insights/script.js` snippet that is suppressed on the 404 page (like the existing PostHog snippet) and 404s harmlessly under local `mkdocs serve`.
- **OpenAPI schemas:** Add `ValidationResult`, `InvalidValidationReport`, and `ValidationError` schemas to the normative OpenAPI document to model the new `/validate` diagnostic response.

### Changed

- **Protocol version:** Bump the MTHDS Protocol OpenAPI document version from `0.1.0` to `0.6.0`.
- **`/validate` endpoint:** Redesign as a pure diagnostic endpoint that always returns `200 OK` for a successfully evaluated bundle, whether valid or invalid. The response is a discriminated union (`ValidationResult`) keyed on a mandatory `is_valid` boolean:
    - `is_valid: true` — requires runnability facts (`is_runnable` and `pending_signatures`); implementations may append custom artifacts (e.g. `pipe_io_contracts` in the Pipelex reference implementation).
    - `is_valid: false` — carries `is_runnable: false` and a non-empty `validation_errors` array of structured diagnostics (each with at least a `category` and a `message`).
- **422 semantics:** On `/validate`, a `422 Unprocessable Entity` now strictly indicates a request-shape problem (e.g. malformed JSON) or transport failure — never an invalid bundle. `/execute` and `/start` still return 422 for a bad bundle.
- **Documentation:** Update `protocol.md` and `runtime.md` to explain the new `/validate` behavior and distinguish validation failures from runnability facts; update `CLAUDE.md` to reflect the analytics setup.

## [v0.6.0] - 2026-06-11

- Add the **MTHDS Protocol** — the minimal HTTP contract every MTHDS runner implements: `POST /execute`, `POST /start`, `POST /validate`, `GET /models`, `GET /version`. Normative OpenAPI document at `docs/spec/openapi/mthds-protocol.openapi.yaml` (v0.1.0), prose specification page at `docs/spec/protocol.md`. Paths are version-agnostic (the version segment belongs to the server base URL); errors are RFC 7807 problems; `/start` takes the same `RunRequest` body as `/execute`; `/execute` 200 answers with `RunResultExecute` (`pipeline_run_id` + `pipe_output`, both required — a completed run has output); `/start` 202 (and the optional `/execute` 202 degrade) answers with `RunResultStart` (`pipeline_run_id` only). No run store in the protocol; completion delivery is implementation-defined. The protocol defines base request/response fields only — anything an implementation adds or returns on top (a client-supplied run identifier, run states, timestamps) is an extension.
- The protocol page embeds a rendered route reference — every protocol route with its parameters, request bodies, and response schemas, generated at build time from the normative OpenAPI document via the `neoteroi.mkdocsoad` plugin.
- Add "Exposing a Runner over HTTP" section to the implementers runtime guide.
- Add `make spec-check` (OpenAPI validation, wired into `docs-check`).

## [v0.5.0] - 2026-05-12

- Add `PipeStructure` operator: turns `Text` (or a concept refining `Text`) into a structured concept — typically via an LLM call. Accepts a single input and an optional `model` reference; supports multiplicity on the output.
- Clarify `structuring_method = "preliminary_text"` on `PipeLLM` as a runtime directive — the standard does not prescribe HOW a runtime implements it. The reference runtime expands the pipe at load time into a `PipeSequence` of `PipeLLM` (producing `Text`) and `PipeStructure` (producing the declared output).
- Document `PipeStructure` across the language reference, normative spec, validation rules, runtime guide, model references, and JSON schema pages.
- Document `render_js` and `include_raw_html` on `PipeExtract` (boolean optional flags for web-page extraction: JS rendering and raw-HTML inclusion).
- Document `xhigh` value on `LLMSetting.reasoning_effort` (sits between `high` and `max`, maps to provider-specific xhigh values where supported).

## [v0.4.1] - 2026-03-30

- Fix README links to point to versioned `/latest/` docs URLs
- Update agent skills reference to agent plugins with correct repo URL
- Change `plxt` install instruction from `pip` to `uv tool install`

## [v0.4.0] - 2026-03-29

- Expand Document concept and PipeExtract operator to support web page URLs alongside file paths
- Add PipeExtract web page extraction example
- Define SearchResult sources: a list of source citations, each a Document with `title`, `url`, and `snippet`
- Add `title` and `snippet` fields to Document native concept docs
- Migrate docs deployment from GitHub Pages to Vercel with versioned routing and redirects
- Add `/know-how-graph/` redirect to `/latest/`
- Inject `<base>` tags for versioned directory roots to fix asset loading
- Add docs version pruning script for cleaning up old deployed versions
- Add Lighthouse performance baseline and comparison scripts

## [v0.3.8] - 2026-03-19

- Enrich root index.html with real content for AI agents and scrapers (browsers still redirect instantly)
- Copy llms.txt and llms-full.txt to domain root for AI agent discovery
- Add llms.txt paths to robots.txt allowlist

## [v0.3.7] - 2026-03-17

- Refine robots.txt to block specific paths (/0., /pre-release/, /404.html) instead of broad disallow
- Add multi-size favicon support (32, 128, 180, 192px) with Apple Touch Icon and Android/PWA sizes
- Support multi-version deletion in docs-delete make target

## [v0.3.6] - 2026-03-17

- Add visible H1 heading and emphasize key terms on index page
- Add Pipelex reference runtime line to site footer

## [v0.3.5] - 2026-03-16

- Fix sitemap.xml double-path bug (`/latest/latest/page/`) by setting `site_url` to bare domain
- Add root-level `sitemap.xml` generation for Google crawling (rewritten from versioned copy)
- Fix `robots.txt` to allow `/sitemap.xml` and point `Sitemap:` to root copy
- Override `site_meta` block in `main.html` to hardcode `/latest/` canonical URLs
- Suppress OG tags, JSON-LD, and analytics on 404 page

## [v0.3.4] - 2026-03-15

- Fix sitemap URLs to include `/latest/` prefix (was generating broken URLs without version path)
- Add conditional `og:type` (website on homepage, article on all other pages), `og:site_name`, and `og:locale` meta tags
- Restructure JSON-LD: WebSite schema on homepage only, TechArticle on article pages only
- Replace indexable `404.md` page with proper MkDocs 404 override (`noindex`, canonical, visible content)
- Style root 404 fallback with grayscale palette and dark mode support
- Improve on-site search tokenization for hyphenated and dotted identifiers

## [v0.3.3] - 2026-03-13

- Improve root redirect page styling for better appearance during redirect
- Add runtime requirement note to first-method getting-started guide

## [v0.3.2] - 2026-03-13

- Document PipeCompose template mode: shorthand syntax (`$`, `@`, `@?`), template categories, available filters, and template context
- Add `@?` conditional insertion pattern to PipeLLM prompt syntax reference
- Add normative shorthand expansion rules to the specification
- Add preprocessor guidance and filter-per-category table to implementers runtime docs

## [v0.3.1] - 2026-03-09

- Expand language docs: file naming conventions, bundle-level system prompt, refinement vs. new concept guidance, and structuring_method details
- Fix docs quality issues: nb_output example, cross-references, concept headers, and item_type

## [v0.3.0] - 2026-03-04

- Add OpenGraph and Twitter Card meta tags to mike redirect template for social link previews
- Add mike plugin configuration with custom redirect template

## [v0.2.1] - 2026-03-03

- Add PipeSearch operator to JSON Schema

## [v0.2.0] - 2026-03-03

- Add documentation for PipeSearch operator

## [v0.1.4] - 2026-03-02

### Changed

- **Method names: strict snake_case** — the `name` field specification updated from kebab-case to snake_case (pattern `[a-z][a-z0-9_]*`). Directory name must match the `name` field exactly — no conversion needed.
- Updated CLI I/O contract examples to use snake_case method names.

## [v0.1.3] - 2026-02-26

- Add PostHog analytics to docs site
- Add Hub link to navigation

## [v0.1.2] - 2026-02-26

- Update homepage with overview content

## [v0.1.1] - 2026-02-25

- Change favicon and logo

## [v0.1.0] - 2026-02-22

- Add hosted JSON Schema and document inline model settings and enum values
- Add update-schema make target to download latest JSON Schema from S3

## [v0.0.4] - 2026-02-20

- Added github release workflow
- Fix deploy doc workflow

## [v0.0.3] - 2026-02-20

- Renamed Home section first page to Overview
- Quieted check-uv and env targets for operational commands
- Refined project description
- Added /release skill and gitignore .skill artifacts

## [v0.0.2] - 2026-02-19

- Polished documentation

## [v0.0.1] - 2026-02-10

- Initial release
