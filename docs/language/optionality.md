---
description: "Declare values that may legitimately be absent with MTHDS presence markers, tolerate the failure of a pipe with `??`, keep the place of the missing items of a list with `X?[]`, and see how recorded absences, skipped pipes and validation checks work."
---

# Optionality

Optionality lets a method say that a value may legitimately be absent. This is different from a missing field or a silent `null`: absence is a declared part of the pipe contract and is carried through the run as data, with the reason why the value is missing.

A pipe that fails is a different case, and by default it stops the run. A method can also say that it carries on without the result of a pipe that fails: that pipe then gives an absence too, which records the failure (see [Tolerating a Failure](#tolerating-a-failure)).

## Presence Markers

A concept reference in a pipe's `inputs` or `output` can carry a presence marker:

| Declaration | Meaning |
|-------------|---------|
| `note = "Note"` | Plain. The value is required by this pipe. If it is absent at run time, the pipe is skipped: a single output is then a recorded absence, and an open list output, `Concept[]`, is an empty list. |
| `note = "Note?"` | Optional. The pipe runs even when the value is absent and must handle that case. On an output, the pipe may produce a recorded absence instead of a value. |
| `output = "Note??"` | Tolerant. Outputs only. The pipe may produce a recorded absence, as with `?`, and when it fails, its output is an absence that carries the failure, instead of the failure stopping the run. |
| `note = "Note!"` | Force. Inputs only. The pipe asserts the value must be present; an absent value fails the run loudly. |
| `notes = "Note?[]"` | A list whose items may be absent. Each missing item keeps its place, with the reason it is missing (see [Lists With Gaps](#lists-with-gaps)). |

Markers apply only to pipe `inputs` and `output`. They do not apply to concept definitions, `refines`, or structure fields.

## Grammar Rules

- Presence markers come after the concept reference: `Concept?`, `Concept??`, `domain.Concept!`. A reference carries one marker at most.
- A marker never follows the brackets. `Concept[]?`, `Concept[3]?`, `Concept[]!` and `Concept[]??` are invalid: a list as a whole is never absent, and is empty when there are no items.
- Before the brackets, the marker speaks of the items, and `Concept?[]` is the only combination. `Concept?[3]` and `Concept![]` are invalid, and so is `Concept??[]`: write `??` on the pipe that the batch runs, and declare the list `Concept?[]`.
- Outputs accept `?` and `??`. `Concept!` is invalid on `output` because a pipe cannot force its own result into existence.
- Inputs accept `?` and `!`. `Concept??` is invalid on an input because the failure to tolerate is that of the pipe giving the value. The pipe that reads the value declares it `?`, whatever the reason it may be missing.

`!` and `??` are opposites: `!` turns an absence into a failure, and `??` turns a failure into an absence.

## Runtime Behavior

When a pipe is about to run and an input slot is absent:

1. A plain input skips the pipe. A single output is recorded as a skipped absence, with provenance pointing to the upstream absence. An open list output, `Concept[]`, is an empty list instead, never an absence. This version of the standard does not settle what a skipped pipe gives when its output declares a fixed count of 2 or more, such as `Concept[3]`. The reference runtime currently gives an empty list.
2. An optional input lets the pipe run. Template-rendering pipes must guard optional references, and a construct field that reads the absent input through `from` gets nothing (see [Absence in a Construct](#absence-in-a-construct)).
3. A force input fails the run with an explicit absence error and provenance.

A pipe that fails stops the run, unless its output, or the output of a pipe that runs it, is declared `??` and the failure is one that `??` tolerates (see [Tolerating a Failure](#tolerating-a-failure)).

A completed pipe always resolves its declared output: either a value or a recorded absence. An open list output, `Concept[]`, always resolves to a list, which may be empty. If a method's main output is absent, the run is still successful and the result carries an explicit [absence document](../spec/cli-io-contract.md#the-absence-document) rather than an empty or missing output.

## Tolerating a Failure

Some steps can fail for reasons the method cannot prevent, such as a provider that refuses the content of one product, while the rest of the method can do without their result. The marker `??` on a pipe's output says so:

```toml
[pipe.write_product_sheet]
type        = "PipeSequence"
description = "Write a product's sheet, with a picture when one can be made"
inputs      = { product = "Product" }
output      = "Text"
steps = [
    { pipe = "make_visual", result = "visual" },
    { pipe = "write_sheet", result = "sheet" },
]

[pipe.make_visual]
type        = "PipeImgGen"
description = "Make the picture of a product"
inputs      = { product = "Product" }
output      = "Image??"
prompt      = "A studio photograph of $product"

[pipe.write_sheet]
type        = "PipeLLM"
description = "Write the sheet of a product"
inputs      = { product = "Product", visual = "Image?" }
output      = "Text"
prompt      = """
Write the sheet of this product.

@product

{% if visual %}
Refer to the picture that illustrates it: $visual
{% endif %}
"""
```

If the provider refuses to make the picture, `visual` is an absence that says so, and `write_sheet` runs without it. Had `make_visual` declared `Image` or `Image?`, the refusal would have stopped the run.

The marker decides what each of the two cases gives:

| Written on the output | The pipe gives nothing | The pipe fails |
|---|---|---|
| `X` | Refused by validation when it can happen | The run stops |
| `X?` | An absence | The run stops |
| `X??` | An absence | An absence that carries the failure |

The rules:

- **The output is an absence of the kind `failed`.** It carries the [problem](../spec/protocol.md#errors) the run would have failed with, and its reason is that problem's `detail` (see [The Absence Document](../spec/cli-io-contract.md#the-absence-document)). Nothing the pipe produced before it failed is kept.
- **From there it is an absence like any other.** A pipe reading it through a plain input is skipped, one declaring it `?` runs and guards the read, and one declaring it `!` fails. When a pipe is skipped because of it, the skipped pipe's own absence points back to it, so the original reason is never lost. A skipped pipe that gives an open list is the exception, in a batch as elsewhere: its output is an empty list, and the reason stays in the run's trace. A method that has to handle the failure declares the input `?`.
- **A failure is tolerated by the nearest pipe that declares `??`.** It goes up from the pipe that failed through the controllers that run it, until it reaches a pipe whose output is declared `??`, and it fails the run when it meets none. Nothing is inherited: declaring a sequence `??` tolerates the failure of the sequence as a whole, and its remaining steps do not run.
- **A failure is tolerated once the runtime has given up,** after any retries of its own. The marker adds no retry and removes none.
- **A list as a whole tolerates nothing.** `??` belongs to a pipe that gives one value. A step that asks the pipe for several items, with `nb_output` or `multiple_output`, gets a list, and a failure of that run is not tolerated.
- **Only a failure of the pipe's run is tolerated.** A request refused before the run starts, such as one that omits a required input, is refused as always, even when the main pipe declares `??`.
- **The run succeeds.** When the method's main output is such an absence, the run is completed and its result is the absence document. The run's trace should still show that the pipe failed.

To keep the results of a batch when some of its items fail, declare `??` on the pipe that the batch runs (see [Lists With Gaps](#lists-with-gaps)).

To tolerate the failure of a pipe you cannot change, such as another package's, run it from a `PipeSequence` of one step whose output is declared `??`.

### Which Failures Are Tolerated

`??` accepts the failures that say something about this run's content or about a service that did not serve it, and never those that say the method is wrong. Each code of the [error registry](../spec/error-registry.md) states which it is, in its `tolerable` member, so that a method behaves alike on every runtime. A code that does not state it is not tolerable. The [Error Codes](../errors/index.md) page shows the answer for every core code.

| Tolerated: the output is an absence | Never tolerated: the run fails |
|---|---|
| The model on this content: it refused it, found nothing, or gave an answer that could not be used | A mistake in the method: an unknown model, a template that does not render, an output of the wrong structure |
| The provider, whatever its reason for not serving the request, once the runtime's own retries are over, or another service the runtime depends on when it is down | A deployment that is misconfigured before any provider is asked, or that serves no backend for the model |
| A quota or a credit that ran out during the run | The end of the run: cancelled, stopped, or past its time limit |
| A value the pipe cannot handle: an unreadable file, an empty prompt, a condition that refuses it | A refusal made for security |
| An error raised by the method's own function, or its time limit | A fault of the runtime itself |

An error raised by the author's function is tolerated because functions often reject a malformed value that way. Every refusal by a provider is tolerated, that of the deployment's credential included: the run then succeeds with an absence whose problem names the credential, so whoever operates the deployment should watch for that problem in the runs' results.

## Guarding Templates

Templates that reference optional inputs must guard those references. Valid guard forms include:

- `@?note` shorthand in fields that run shorthand preprocessing: `PipeLLM.prompt`, `PipeLLM.system_prompt`, `PipeImgGen.prompt`, `PipeImgGen.negative_prompt`, `PipeSearch.prompt`, `PipeJudge.prompt`, every PipeJudge question, `PipeSpeechGen.text`, `PipeCompose.template`, and the `template` of each field of a PipeCompose construct, nested constructs included. It renders content only when present.
- Raw Jinja2 `{% if note %}...{% endif %}` blocks for Jinja2-rendered fields, including fields where shorthand preprocessing does not run.
- Inline conditionals such as `{{ note.text if note else "" }}`.

Unguarded optional references are validation errors.

Being optional does not exempt an input from being read: `PipeLLM`, `PipeImgGen`, `PipeSearch`, `PipeJudge`, `PipeSpeechGen` and `PipeCompose` reject a declared input they never read, whether it is optional or not. A guarded reference such as `@?note` counts as a read.

### Lists With Gaps in Templates

A template reading an input declared `X?[]` meets [gaps](#lists-with-gaps) among the items:

```toml
[pipe.write_catalogue]
type        = "PipeLLM"
description = "Write the catalogue from the visuals that could be made"
inputs      = { visuals = "Image?[]" }
output      = "Text"
prompt      = """
Write the catalogue that goes with these visuals.

{% for visual in visuals %}
{% if visual %}
Visual {{ loop.index }}, {{ visual.caption }}: $visual
{% else %}
Visual {{ loop.index }} is missing: {{ visual }}
{% endif %}
{% endfor %}
"""
```

- **A gap prints its reason.** Inserted whole, as `@visuals`, the list prints each value as usual and each gap's reason in its place. Inserted alone, as `{{ visual }}` in the `else` above, a gap prints its reason too. The reason is that of the first absence of the gap's chain, which says why the item is really missing.
- **A gap counts as false.** `{% if visual %}` tells a value from a gap.
- **A read of a field of an item must be guarded,** since a gap has no fields. The guards are `{% if visual %}`, an inline conditional, a loop that passes over the gaps, `{% for visual in visuals if visual %}`, and the filter `select`, which keeps the items that exist: `{% for visual in visuals | select %}`. The rule holds however the template reaches the field: `visuals[0].caption` needs a guard on `visuals[0]`, and `visuals | map(attribute="caption")` needs `visuals | select | map(attribute="caption")`. An unguarded read is refused as `method.optional_unhandled` with the site `template`.
- **The list needs no guard,** since it is never absent. `visuals | length` counts the gaps, and `visuals | select | list | length` counts the items that exist.
- **A read that validation could not see fails the run.** It never prints an empty text in the place of the field.

A pipe that has no use for the reasons declares `Image[]`, and its template needs no guard.

## Absence in a Construct

A [construct](pipes-operators.md#construct-mode) handles an absent input field by field, so a PipeCompose can assemble a result from values that may be missing:

```toml
[concept.Sender]
description = "Who is sending a parcel"

[concept.Sender.structure]
name = { type = "text", description = "The sender's name", required = true }

[concept.ParcelLabel]
description = "The label stuck on a parcel"

[concept.ParcelLabel.structure]
destination = { type = "text", description = "Where the parcel goes", required = true }
handling    = { type = "text", description = "How to handle the parcel", default_value = "standard" }
from_name   = { type = "text", description = "The sender's name, when it is known" }
remark      = { type = "text", description = "A remark that names the sender's note when there is one" }

[pipe.write_label]
type        = "PipeCompose"
description = "Put the label together from what the sender gave"
inputs      = { destination = "Text", handling = "Text?", sender = "Sender?", note = "Text?" }
output      = "ParcelLabel"

[pipe.write_label.construct]
destination = { from = "destination" }
handling    = { from = "handling" }
from_name   = { from = "sender.name" }
remark      = { template = "To $destination{% if note %}, note: $note{% endif %}" }
```

Given a destination and nothing else, the pipe runs: `handling` takes its default, `standard`, `from_name` holds no value, and `remark` leaves the note out.

The rules:

- **A `from` path over an absent input gives the field nothing,** whether the path names the input alone or goes further, as `sender.name` does. The field takes its `default_value` when it declares one, and holds no value otherwise.
- **An optional input cannot feed a required field.** Had `from_name` been `required`, the method would be refused when it is validated, even if every run supplied a sender. Remove `required` from the field (and give it a `default_value` if you want one), drop the `?` so that the pipe is skipped when the value is absent, or write the field as a template that guards the read.
- **An optional input cannot be read under `list_to_dict_keyed_by`,** whatever field it feeds, since the transform needs a list to convert.
- **A field's template guards its optional references,** like any other template.
- **A `from` path cannot read a list with gaps,** an input declared `X?[]`, since a field cannot hold a gap. Declare the input `X[]` to feed the field with the items that exist.

The same rules hold in a nested construct, whose fields are those of the concept its parent field names.

## Lists With Gaps

A batch runs one pipe per item. When the pipe gives nothing for an item, or fails on it, the list keeps the item's place, with the reason the item is missing. That place is a **gap**, and `X?[]` declares a list that may have some:

```toml
[pipe.illustrate_products]
type        = "PipeSequence"
description = "Make one visual per product, and a caption for each"
inputs      = { products = "Product[]" }
output      = "Text?[]"
steps = [
    { pipe = "draw_product", batch_over = "products", batch_as = "product", result = "drawings" },
    { pipe = "write_caption", batch_over = "drawings", batch_as = "drawing", result = "captions" },
]

[pipe.draw_product]
type        = "PipeImgGen"
description = "Draw one product"
inputs      = { product = "Product" }
output      = "Image??"
prompt      = "A line drawing of $product"

[pipe.write_caption]
type        = "PipeLLM"
description = "Write the caption of one drawing"
inputs      = { drawing = "Image" }
output      = "Text"
prompt      = "Write a caption for this drawing: $drawing"
```

If the provider refuses to draw the second of three products, `drawings` holds an image, a gap and an image. `write_caption` is skipped for the gap, and nothing is spent on it, so `captions` holds a text, a gap and a text. The third caption is still that of the third product, and the gap says that the provider refused the second.

The marker is written on the pipe that does the work, `draw_product`, never on the batch. `??` there says that the failure of one drawing is acceptable, and `?[]` on the sequence says that its caller may find items missing.

What a pipe reads of a list with gaps depends on what it declares:

| The pipe declares | It reads |
|---|---|
| `drawings = "Image[]"` | The images that exist. The gaps are left out for this pipe, and stay in the list for the steps that come after. |
| `drawings = "Image?[]"` | The images and the gaps, with their reasons. Its [template guards](#lists-with-gaps-in-templates) what it reads of an item. |
| `drawing = "Image"`, as the item of a batch | One image. It is skipped for a gap, whose slot holds a gap in the new list too. |
| `drawing = "Image?"`, as the item of a batch | One image, or an absent value that it must handle. |

What a pipe gives follows two rules:

- **A list that may hold failed items is declared `X?[]`** where it leaves a sequence, a `PipeBatch` or a condition. Validation knows it from the declarations: such a list comes from a batch over a pipe declared `X??`, from a pipe or an input declared `X?[]`, or from a batch that is skipped for the gaps of such a list. A `PipeParallel` cannot put one in a field of a structure.
- **A list whose gaps mean that there was nothing to give may be declared either way.** A batch over a pipe declared `X?` that keeps some items and passes over others, given as `X[]`, holds the items it kept.

A failure is never hidden behind `X[]`. When an item is missing because of a failure that a pipe further down tolerated, which the declarations cannot show, the sequence or the `PipeBatch` declaring `X[]` fails with that failure's problem. The same happens when every item was skipped because a value they all read is missing after a tolerated failure. Declare the output `X?[]` to give the list with its gaps, or read the value `?` and handle its absence.

Three rules keep a batch from going on for nothing, or from passing for a success:

- **A batch whose every item failed fails,** with the problem of the first one. An item with nothing to give is not a failure, and an item skipped because of an earlier gap is not counted.
- **A batch stops when a quota or a credit is spent,** since the items left would be refused too. The items already running finish, and each item that was never started is a gap that says so.
- **A failure that is not [tolerable](#which-failures-are-tolerated) still fails the run,** and so does any failure of a pipe that is not declared `??`.

`X?[]` can be declared on an input of the pipes that read their inputs through templates, of `PipeFunc` and of the controllers, and on the output of a sequence, a `PipeBatch` or a condition. The normative rules are in [Lists With Gaps](../spec/mthds-format.md#lists-with-gaps) and [What a Batch Takes and Returns](../spec/mthds-format.md#what-a-batch-takes-and-returns).

### Batches Inside Batches

A batch over a pipe that gives a list joins the lists into one, so it has no place to keep for an item whose pipe failed. **That failure fails the whole batch,** even when the pipe runs a batch of its own that tolerates failures:

```toml
[pipe.illustrate_catalog]
type             = "PipeBatch"
description      = "Draw the products of every brand"
inputs           = { brands = "Brand[]" }
output           = "Image?[]"
branch_pipe_code = "illustrate_brand"
input_list_name  = "brands"
input_item_name  = "brand"

[pipe.illustrate_brand]
type        = "PipeSequence"
description = "Draw the products of one brand"
inputs      = { brand = "Brand" }
output      = "Image?[]"
steps = [
    { pipe = "draw_product", batch_over = "brand.products", batch_as = "product", result = "drawings" },
]
```

Suppose there are five brands, drawn one after the other, and the credit is spent while the second is being drawn. The second brand keeps the drawings it has, with a gap for each of the others. For the third brand, the first drawing fails and no other is started, so its batch has nothing to give and fails, `illustrate_brand` fails with it, and so does `illustrate_catalog`. The drawings of the first two brands are lost with the run. The same happens to a brand whose every drawing fails for a reason of its own.

`illustrate_brand` cannot be declared `??`, since a list as a whole is never absent. The way out is to **have the pipe of the outer batch give one structure, and declare it `??`**:

```toml
[pipe.illustrate_catalog]
type             = "PipeBatch"
description      = "Make a lookbook for every brand"
inputs           = { brands = "Brand[]" }
output           = "Lookbook?[]"
branch_pipe_code = "make_lookbook"
input_list_name  = "brands"
input_item_name  = "brand"

[pipe.make_lookbook]
type        = "PipeSequence"
description = "Draw the products of one brand and gather them in a lookbook"
inputs      = { brand = "Brand" }
output      = "Lookbook??"
steps = [
    { pipe = "draw_product", batch_over = "brand.products", batch_as = "product", result = "drawings" },
    { pipe = "assemble_lookbook", result = "lookbook" },
]

[pipe.assemble_lookbook]
type        = "PipeCompose"
description = "Gather the drawings of one brand"
inputs      = { brand = "Brand", drawings = "Image[]" }
output      = "Lookbook"

[pipe.assemble_lookbook.construct]
title    = { from = "brand.name" }
drawings = { from = "drawings" }
```

The run now gives the lookbooks of the first two brands, a gap for the third that says the credit was spent, and a gap for each of the last two, which the batch never starts.

## Controllers Under Absence

- `PipeSequence` propagates the absence of a skipped step's single output through later steps, while a skipped step whose output is an open list, `X[]`, gives an empty list, which later steps read as any list. If the final output is a single value that can be absent, the sequence output must be declared `?` or `??`.
- `PipeCondition` with a `continue` outcome resolves its output as absent; such outputs must be declared `?` or `??`. A `fail` outcome is a failure, which `??` tolerates. A list is never absent, so a condition whose outcomes give lists cannot also `continue`, unless it declares `Anything?` or `Dynamic?`: declare its output as an open list, `X[]`, and route the no-op case to a pipe that returns an empty list.
- A single value that may be absent does not fulfil a list. A `PipeCondition` or a `PipeSequence` declaring `X[]` accepts a pipe giving one `X`, which becomes [a list of one item](multiplicity.md#one-item-where-a-list-is-declared), but refuses one whose single output is `X?` or `X??` or may be skipped, since an absent single value is never turned into an empty list. The refusal is `method.output_multiplicity_mismatch`. A pipe giving an open list fulfils `X[]` even when it may be skipped, since its output is then an empty list.
- `PipeParallel` omits absent components from `Composite` outputs, absorbs absent branches into non-required structured fields, and rejects maybe-absent branches feeding required fields. A branch's list keeps its gaps in a `Composite`. Feeding a field, it loses the gaps that mean nothing to give, and is rejected when it may hold failed items.
- A batch keeps a gap in the place of each item whose pipe gave no value, as [Lists With Gaps](#lists-with-gaps) describes. This holds for a `PipeBatch` and for `batch_over`.
- A [binding step](pipes-controllers.md#binding-steps) in a `PipeSequence` lifts when its root is absent, and records an absence when its path reaches nothing, as described below.

## Absence Through a Binding Step

A binding step reads a field of a value, and the data may not hold that field. The step introduces no new kind of absence: like a pipe's output, a single result is either a value or a recorded absence, and a list result is never absent.

```toml
[concept.Delivery]
description = "A parcel delivery"

[concept.Delivery.structure]
address = { type = "text", description = "The delivery address", required = true }
note    = { type = "text", description = "A note the sender left for the courier" }

[pipe.brief_courier]
type        = "PipeSequence"
description = "Write the courier's briefing for a delivery"
inputs      = { delivery = "Delivery" }
output      = "Text"
steps = [
    { from = "delivery.address", result = "address" },
    { from = "delivery.note", result = "courier_note" },
    { pipe = "write_briefing", result = "briefing" },
]

[pipe.write_briefing]
type        = "PipeLLM"
description = "Write a short briefing for the courier"
inputs      = { address = "Text", courier_note = "Text?" }
output      = "Text"
prompt      = """
Write a one-paragraph briefing for a courier delivering to $address.

@?courier_note
"""
```

`note` is not required, so `courier_note` may be absent: for a delivery with no note, the binding records an absence whose provenance names `note` as the segment that held nothing. `write_briefing` declares the input optional and guards the read with `@?`, so it runs either way. Had it declared `courier_note = "Text"`, it would be skipped when the note is missing, and the sequence, whose output it produces, would have to declare its output `Text?` or `Text??`. `address` is required, so its binding is never absent.

The rules:

- **An absent root lifts the step.** The root is read like a plain input. When it is absent, the binding step is skipped and a single result is recorded as a skipped absence, with provenance pointing to the root's absence. A list result is an empty list instead, since a list is never absent.
- **A path reaching nothing records an absence.** When the result is a single value and a segment holds nothing, at the leaf or at any segment before it, the result is a recorded absence whose provenance names that segment. This is not an error.
- **A list result is never absent.** When the path crosses a list, an item that holds nothing contributes nothing, nor does a gap, and the result is a shorter list, or an empty one.
- **Statically,** a single result may be absent when its root may be, or when its path walks a field that is not `required` and has no `default_value`. Structure fields default to `required = false`, so most single-value bindings may be absent unless the concept marks the field required.

From there the usual rules apply: a plain consumer lifts, an optional consumer runs and guards the read, and a maybe-absent result reaching the sequence's output requires the output to be declared `?` or `??`, which a list cannot be.

## Validation Surface

Compliant runtimes should surface optionality problems with these codes of the [core error registry](../spec/error-registry.md):

| Code | Meaning |
|------|---------|
| [`method.optional_marker_invalid`](../errors/method/optional_marker_invalid.md) | Invalid marker grammar: a marker beside brackets in any form but `X?[]`, `X?[]` on a pipe that cannot use it, `!` on an output, `??` on an input, or two markers on one reference. |
| [`method.optional_unhandled`](../errors/method/optional_unhandled.md) | A maybe-absent value reaches a place that needs a value, and its `site` parameter says where: `sequence_step` or `condition` when the value escapes through a step, a sequence or a condition whose boundary is not optional, `condition_output` when a `PipeCondition` can continue without producing a value but its output is neither `?` nor `??`, `template` when a template reads an optional input, or a field of an item that may be a gap, without a guard, `parallel_branch` when a maybe-absent `PipeParallel` branch feeds a required structured field, or a list that may hold failed items feeds any field, `construct_field` when a `from` path of a `PipeCompose` construct reads an optional input into a required field or under `list_to_dict_keyed_by`, or reads a list with gaps, and `batch_result` when the result of a `PipeBatch` may hold failed items but its output is not `X?[]`. A list that may hold failed items and leaves a sequence or a condition not declared `X?[]` has the site `sequence_step` or `condition`. |

Valid reports may also include `liftable_pipes`, listing pipes that may be skipped at run time, and advisory `warnings`, such as [`method.optional_force_redundant`](../errors/method/optional_force_redundant.md) for a redundant force marker and [`method.input_presence_vacuous`](../errors/method/input_presence_vacuous.md) for a presence check that always holds.

A binding step's absences are reported with the diagnostics above. Its own faults are `method.binding_step_invalid`, for a malformed binding step or one placed in a `PipeParallel` branch, and `method.field_path_unresolved`, for a path the declared structures cannot walk; both are specified in [Binding Steps](../spec/mthds-format.md#validation-surface).
