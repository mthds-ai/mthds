---
description: "Formal specification of MTHDS intent hints — optional, non-normative presentation intent attached to concepts, structure fields, pipe input slots, and pipes."
---

# Intent Hints

Intent hints let a bundle author state what a value *is* to the person providing or reading it, and what part a step plays in the method — so any consumer rendering the method (a fill-in form, a result view, a drawing of the method, a documentation page) can present it well without guessing.

```toml
[concept.Instructions]
description = "Steering instructions for how the work should be done"
refines     = "native.Text"
hints       = { intent = "prose" }
```

A hint names **intent, never a widget**. `prose` says the value is flowing natural language; it does not say `textarea`. Intent survives design systems and decades; widget names do not — the same lesson HTML's input types encode, where `type="tel"` names what the value is and each platform decides what that means for presentation.

Hints are strictly optional and strictly presentational. Everything a value *is* structurally — its type, its structure, its allowed choices, its presence, its multiplicity — belongs to the semantic layer of the language, and hints never carry any of it.

## Specification Status

This document specifies a forward contract, and the reference implementation now realizes the **authoring surface** of the hints: its blueprint models carry the `hints` members of a concept, a structure field, an input slot and a pipe, and the expanded input slot form, and the published MTHDS schema (`mthds_schema.json`), generated from those models, describes all of them, the hints on a pipe that standard 11.2.0 adds included. The schema checks only that a `hints` table maps keys to strings: the vocabularies and content rules this document states are applied by a validator, never by the schema. This document follows the same convention as the not-yet-implemented sections of the [Library Crate Format](./library-crate.md#specification-status) — implementations are brought into conformance with this document, and conformance is asserted as each piece lands — so an authoring surface that exists is not the whole contract realized: a consumer must still accept the expanded slot form before it can honour a hint, and not every one does. The published schema is generated from a release of an implementation and [can lag the standard](../tooling/json-schema.md), so it never decides which hints a bundle or a crate may carry: the [Library Crate Format](./library-crate.md#crate-structure) holds a crate's concept and pipe objects to the members the specification of the crate's `mthds_version` defines, the specification governing where the schema lags, so a producer carries a member the specification defines in a crate even while the schema it holds does not describe it yet, and a tool validating bundles against such a schema rejects that member until mthds.ai serves a schema that describes it.

## The Two Governing Rules

Every hint, present and future, is bound by two rules:

1. **Hints are non-normative.** An implementation MUST NOT consult hints when executing a pipe, validating a payload, deciding whether an input blocks a run, or producing any verdict about a bundle, library, or method. The presence, absence, or content of any well-formed hint MUST NOT change any of those outcomes. A *verdict* here is the validity outcome — whether a bundle, library, or method is valid, whether a payload conforms, whether a run proceeds. Advisory diagnostics are outside it: hint content may produce a warning (see the content rules below) and nothing stronger.
2. **Consumers that ignore hints stay correct.** Every site is presentable with no hint. Where a hint is absent, the method's [default readings](./default-readings.md) apply to what they cover, a step's stage, task and focus and an input's role, each derived from the semantic layer by a rule the standard names; everywhere else, the consumer's own defaults apply, derived from the semantic layer too. A consumer that presents a reading the default readings define presents the stated one where a hint states it. A hint refines a presentation the semantics already determine; it MUST NOT be the only source of any fact a consumer needs.

A corollary the vocabulary below obeys, and every future addition MUST obey: **a hint never carries a semantic fact.** A bound, a unit, an example, a description, a set of allowed values — anything that changes what a value *is* — belongs to the language's semantic surface, where it serves validation, documentation, and tool-calling at once, not only rendering.

A runtime that reads a hint for presentation stays within the first rule. Deriving a run's [result line](./manifest-format.md#result-line) from the field whose `part` is `verdict` words a finished run for people; it changes no execution, no payload's validity and no verdict, and a method whose hints are all removed runs, validates and succeeds exactly as before.

## The `hints` Table

A hint attachment is a TOML table named `hints`:

```toml
hints = { intent = "prose" }
```

**Shape rules (strict):**

- `hints` MUST be a table.
- Every value in the table MUST be a string.
- A `hints` member violating this shape is a structural error in the bundle, exactly like any other field-type violation.

**Content rules (lenient):**

- This version of the standard defines seven keys. Three describe a value: `intent`, whose value is a word from the [intent vocabulary](#the-intent-vocabulary); `role`, whose value is a word from the [role vocabulary](#the-role-vocabulary); and `part`, whose value is a word from the [part vocabulary](#the-part-vocabulary). Four describe a step, and their words are the [pipe vocabularies](#the-pipe-vocabularies): `stage`, `task`, `focus` and `stakes`.
- An unknown key, or an unknown word of a defined key, MUST NOT be rejected. A validating implementation SHOULD report it as a warning, on whatever advisory diagnostics channel it provides. Well-formed unknown entries MUST be preserved when producing a [library crate](./library-crate.md).
- An empty `hints` table is equivalent to no `hints` at all.

The split is deliberate, and the two governing rules explain it: they bind the *meaning* of hints, not the well-formedness of the bundle. A malformed `hints` member is not a hint — it is broken structure, and it fails loudly at author time. A well-formed hint an implementation does not recognize is content from a newer vocabulary, and it passes through untouched.

**The flatness invariant:** the `hints` table is, and will remain, a flat map of string keys to string values. Future versions of the standard MAY define new keys and new intent words; they will not change the shape. This is what lets an implementation validate the shape strictly while staying lenient about content it does not know — a bundle authored against a newer standard version never fails an older implementation's shape check because of its hints.

## The Intent Vocabulary

The `intent` key takes one word from a closed vocabulary, pinned per standard version like the [native concept definitions](./native-concepts.md). The vocabularies on this page — the intent words, the [role words](#the-role-vocabulary), the [part words](#the-part-vocabulary), the [pipe words](#the-pipe-vocabularies) and the set of defined keys — were pinned together at MTHDS `11.2.0`, and are normative for every standard version from `11.2.0` until a later version pins new ones: an implementation of standard version `V` reads the vocabularies pinned at the greatest version less than or equal to `V` (see [Versioning](./versioning.md#the-pinned-native-set-under-one-number)). How they differ from the vocabulary pinned before is recorded under [Changes Between Pinned Vocabularies](#changes-between-pinned-vocabularies). The intent vocabulary defines:

| `intent` | Applies to | Declares |
|----------|------------|----------|
| `prose` | text-valued sites | The value is flowing natural language — sentences meant to be written and read as running text. |
| `label` | text-valued sites | The value is a short designation — a name, a title, a heading; a few words on a single line. |
| `rating` | number-valued sites | The value is a subjective score on a scale — a judgment, not a measurement. |
| `quantity` | number-valued sites | The value is an amount of something — a count or a measured magnitude. |
| `code` | text-valued sites | The value is source code or another formal text a machine reads, such as a query or a configuration, where every character counts and nothing is spelled out in words. |
| `identifier` | text-valued sites | The value is a short reference that names one thing exactly — an order number, a SKU, an account number — copied rather than written. |
| `question` | text-valued sites | The value is a request addressed to the method, in the person's own words — the question it answers or the task it carries out. |
| `photo` | image-valued sites | The value is a picture taken of the world with a camera. |
| `screenshot` | image-valued sites | The value is a capture of a screen. |
| `scan` | image-valued and document-valued sites | The value is a paper document captured by a scanner or a camera. |
| `webpage` | document-valued sites | The value is a page on the web, given by its address. |

**Applicability:**

- A **text-valued site** is a structure field with `type = "text"`; a concept that is `native.Text`, whose refinement chain reaches `native.Text`, that declares neither `structure` nor `refines` (a description-only concept is text-valued), or whose refinement chain reaches such a description-only concept (refining one specializes its meaning, not its shape, so the specialization is text-valued too); a structure field with `type = "concept"` whose `concept_ref` names such a concept; or an input slot whose concept is such a concept.
- A **number-valued site** is a structure field with `type = "integer"` or `type = "number"`; a concept that is `native.Number` or whose refinement chain reaches `native.Number`; a structure field with `type = "concept"` whose `concept_ref` names such a concept; or an input slot whose concept is such a concept.
- An **image-valued site** is a concept that is `native.Image` or whose refinement chain reaches `native.Image`; a structure field with `type = "concept"` whose `concept_ref` names such a concept; or an input slot whose concept is such a concept. A **document-valued site** is the same with `native.Document` in place of `native.Image`.
- On a **plural site** — an input slot or an `output` with `[]` or `[N]` multiplicity, or a structure field with `type = "list"` — applicability is judged against the item as if it stood alone: a slot's or an output's item is its concept; a list field's item is a field of its `item_type`, which for `item_type = "concept"` is the concept its `item_concept_ref` names. An applicable word refines the presentation of each item. The collection's own presentation follows from its semantics. An item that is itself plural is judged by the same rule again. A site with no type, a `dict` field, an enumeration field (one declaring `choices` and no `type`, whose value is a text all the same), and any site of a type not named above is of none of these classes, and no intent word of this version applies to it.
- An intent word attached to a site it does not apply to has no defined meaning: a consumer ignores it, and a validating implementation SHOULD report it as a warning, never as an error.

How a consumer honors a word is the consumer's decision, and this specification deliberately names no controls. A consumer might give `prose` room to write, keep `label` to a single line, present a `rating` against its bounds where the semantic layer provides them, set `code` and `identifier` in a monospace face without spell-checking, make a `question` the main box of the page, offer the camera first for a `photo`, a paste from the clipboard for a `screenshot` and a document capture for a `scan`, ask for the page's address first for a `webpage` — or do none of that and remain conformant.

## The Role Vocabulary

The `role` key says what part an input plays in the job the method does:

```toml
[pipe.review_nda.inputs]
nda          = { concept = "legal.Nda", hints = { role = "subject" } }
counterparty = { concept = "Text", description = "Who the NDA is with", hints = { role = "context", intent = "label" } }
focus        = { concept = "Text?", description = "What to look at most closely", hints = { role = "guidance", intent = "prose" } }
playbook     = { concept = "legal.NegotiationPlaybook", hints = { role = "reference" } }
language     = { concept = "OutputLanguage?", hints = { role = "setting" } }
```

| `role` | The input is | How often it changes |
|--------|--------------|----------------------|
| `subject` | the material the method works on: the NDA to review, the photos of the flat, the invoices | every run |
| `context` | a fact about this case the method needs: the counterparty's name, the deal size, the recipient | most runs |
| `guidance` | how the person wants the work done: "focus on liability", steering instructions | sometimes |
| `reference` | the yardstick the method applies: the company playbook, a checklist, a template, a style guide | rarely: set once, reused |
| `setting` | a choice with a sensible default: the output language, the depth, the number of options | rarely |

**Applicability:** `role` applies to **input slot sites** only. A concept MAY declare a `role` as the default for every slot it types, since some concepts nearly always play the same part — a `NegotiationPlaybook` is usually a reference — and a slot overrides it under the ordinary [precedence](#precedence-and-inheritance): the same `Checklist` concept is the subject of a method that improves checklists and the reference of a method that audits a document against one. A `role` a concept declares means nothing where that concept types a structure field or an output, and a consumer ignores it there. A `role` written in a structure field's own `hints` applies to nothing: a consumer ignores it, and a validating implementation SHOULD report it as a warning, never as an error.

A role describes the job, and so it holds whatever the slot's value class: a document, a text or a structure may each be the subject. Absent a role, a method input takes its [default reading](./default-readings.md#the-role-of-an-input): the method's first file input is its subject, another file input a reference and any other input context, or, when the method takes no file, its first input is the subject and the others context, and an input read alike with an earlier one takes that input's role. An input of a pipe that is not the main pipe has no role reading of its own. A slot that is honestly two things, such as an earlier version of a contract that is both context and reference, takes the role that should decide how it is presented.

## The Part Vocabulary

The `part` key says what part of its record a structure field is:

```toml
[concept.ClauseReview.structure]
heading  = { type = "text", description = "The clause heading", required = true, hints = { part = "title" } }
verdict  = { description = "What to do with the clause", required = true, hints = { part = "verdict" }, choices = [
  { value = "accept",    label = "Accept",    tone = "positive" },
  { value = "negotiate", label = "Negotiate", tone = "caution" },
  { value = "refuse",    label = "Refuse",    tone = "negative" },
] }
why      = { type = "text", description = "Why, in one sentence", required = true, hints = { part = "summary", intent = "prose" } }
proposal = { type = "text", description = "The wording to propose instead", hints = { part = "body" } }
quote    = { type = "text", description = "The clause as the NDA words it", required = true, hints = { part = "evidence" } }
```

| `part` | The field is | Applies to |
|--------|--------------|------------|
| `title` | the words that name the record | a text-valued field |
| `summary` | the record in one or two sentences | a text-valued field |
| `verdict` | the answer the reader came for: a decision, a status, a score | an enumeration field, a `boolean` field, a number-valued field, or a `concept` field whose concept is `native.YesNo`, `native.Choice` or `native.Rating` or refines one of them |
| `metric` | a headline number that is not a verdict: the total of an invoice check, a count of findings | a number-valued field |
| `body` | the main content to read or take away: the sections of a report, a letter, a clause's wording | any field |
| `evidence` | what supports the verdict: quotes, citations, page references | any field |
| `detail` | anything else worth showing | any field |

**Applicability:** `part` applies to **structure field sites** only, and is judged against the field itself, never against a list field's item: `title`, `summary`, `verdict` and `metric` do not apply to a `list` field, while `body`, `evidence` and `detail` apply to any field. A concept MAY declare a `part` as the default for every field it types — a `ClauseHeading` concept is a title wherever it is a field — and a field overrides it under the ordinary [precedence](#precedence-and-inheritance). A `part` a concept declares means nothing where that concept types an input slot or an output, and a consumer ignores it there. A `part` written in an input slot's own `hints`, or a word attached to a field it does not apply to, has no defined meaning: a consumer ignores it, and a validating implementation SHOULD report it as a warning, never as an error.

A part describes the record, not the side of the contract it sits on, so it holds wherever the record appears: as a method's result, as the input of the next method, as a row in a step's panel. Within one structure, `title`, `summary` and `verdict` SHOULD each be held by one field at most, and a validating implementation SHOULD warn about a second. A consumer reading a structure where two fields hold one of them takes the first in declared order, so two consumers pick the same field. A field without a `part` keeps the consumer's defaults, which a consumer derives from the semantic layer, such as the first text field as the title.

## The Pipe Vocabularies

Four keys describe a step rather than a value. They sit in a pipe's own `hints` table:

```toml
[pipe.split_clauses]
type        = "PipeLLM"
description = "Split the NDA's text into its clauses"
hints       = { stage = "intake", task = "extraction" }
inputs      = { nda_text = "Text" }
output      = "legal.Clause[]"
prompt      = "Split this NDA into its clauses: $nda_text"

[pipe.decide_on_nda]
type        = "PipeLLM"
description = "Weigh the clause reviews and decide whether to sign, negotiate or refuse"
hints       = { task = "decision", focus = "key", stakes = "high" }
inputs      = { reviews = "legal.ClauseReview[]" }
output      = "legal.NdaDecision"
prompt      = "Decide whether to sign the NDA, given these clause reviews: @reviews"

[pipe.brief_reviewer]
type        = "PipeCompose"
description = "Put the playbook's positions and the NDA's clauses into one brief"
hints       = { focus = "minor" }
inputs      = { playbook = "legal.Playbook", clauses = "legal.Clause[]" }
output      = "Text"
template    = "@playbook\n\n@clauses"
```

Where a pipe states none of them, the method's [default readings](./default-readings.md#the-readings-of-a-step) derive its stage, its task and its focus from the semantics, each by a named rule: a PipeExtract takes material in, a step producing a verdict judges, a PipeCompose only supports other steps. Stakes are never derived. A pipe hint overrides the derived reading where the method's author knows better, which is why each key is optional and none is needed for a method to be presented well.

### `stage`

The `stage` key says where the step sits in the method's arc: take the material in, understand it, reach an answer, produce the deliverable.

| `stage` | The step |
|---|---|
| `intake` | takes the material in and puts it in a workable form: reading a PDF, transcribing a recording, splitting a contract into clauses |
| `research` | brings in knowledge from outside the inputs, such as a search of the web |
| `analysis` | works out what the material says or means: profiling, comparing, measuring |
| `judgment` | reaches the answer the reader came for |
| `drafting` | writes the content of the deliverable |
| `delivery` | lays the deliverable out as a file, or hands it over |
| `review` | checks the work of another step |
| `support` | assembles what other steps need: a brief, a template, a binding |

### `task`

The `task` key says what kind of work the step does. The pipe type says how a step runs, and for most types also what it does, as a PipeExtract reads and a PipeSearch searches; a step that calls a language model may classify, score, summarize or write, and nothing in the semantics says which. `task` takes one word.

| `task` | The step |
|---|---|
| `extraction` | pulls named facts out of a material |
| `classification` | sorts something into one of given kinds |
| `scoring` | rates something on a scale |
| `comparison` | holds one thing against another: a clause against a playbook, a CV against requirements |
| `decision` | chooses what to do |
| `summarization` | says the material in fewer words |
| `writing` | writes new text for a person to read |
| `translation` | says the same in another language |
| `transformation` | reshapes data without judging it |
| `consolidation` | merges several partial results into one, resolving where they overlap or conflict |
| `planning` | lays out steps or a schedule |
| `verification` | checks that something is right |
| `ranking` | orders a list, best first |
| `calculation` | computes a number from others |
| `inspection` | looks at an image or a document and says what it shows |

### `focus`

The `focus` key says how much the step matters to a person reading the method. The stage does not settle it: drafting is the heart of a copywriting method and incidental when it writes a cover note.

| `focus` | The step |
|---|---|
| `key` | is one the method exists for, which a reader looks at first |
| `standard` | is an ordinary step of the method |
| `minor` | is one a reader can pass over |

On a controller, `focus` applies to the group as a whole: a `minor` batch is one a reader can pass over with every step it runs, and a `key` parallel is one a reader opens.

### `stakes`

The `stakes` key says what a mistake at the step costs.

| `stakes` | The step |
|---|---|
| `high` | is one whose error matters most, such as the decision that pays out money or the patch that ships, so that a reader reviewing the method, or a run of it, knows where to look first |

`high` is the only word. A step with no `stakes` states nothing about what its mistakes cost. Whether a person must approve a step before a run goes on is an execution fact, not a hint, and no `stakes` word says it.

### Applicability of the Pipe Keys

`stage`, `task`, `focus` and `stakes` apply to **pipe sites** only, on any concrete pipe, operator or controller. One of them written in a concept's, a structure field's or an input slot's `hints` applies to nothing, and `intent`, `role` and `part` written in a pipe's `hints` apply to nothing: a consumer ignores them, and a validating implementation SHOULD report them as a warning, never as an error. Whether `stage` on a controller names a phase that the steps of its group belong to is left to a later version of the standard. A consumer that presents stages presents a controller's stated `stage` as that controller's reading; how it draws it is its own.

## Attachment Sites

Value hints attach at three sites, forming two levels. A concept and its structure fields carry **concept-level** knowledge that travels with the concept wherever it is used; a pipe input slot carries a **slot-level** override local to one use. A structure field is both at once: its hints travel with the concept that owns it, and they refine the concept its `concept_ref` or `item_concept_ref` names, when it has one (see [Precedence and Inheritance](#precedence-and-inheritance)). A pipe is a fourth site, which describes the step rather than a value, and stands alone: nothing inherits its hints and it inherits none.

### On a Concept

The concept blueprint accepts an optional `hints` field beside `description`, `structure`, and `refines` (see [Concept Blueprint Fields](./mthds-format.md#concept-blueprint-fields)):

```toml
[concept.Instructions]
description = "Steering instructions for how the work should be done"
refines     = "native.Text"
hints       = { intent = "prose" }
```

A concept's hints apply wherever the concept is presented — as an input slot's value, as a structure field's referenced concept, as a list item, or in a rendered result. They describe the concept's own presentation as a value; they never distribute to the concept's structure fields, each of which is its own site.

A refining concept inherits its base's hints along the refinement chain, a nearer declaration winning key by key. The pinned native concept definitions carry no hints in this version of the standard; a refinement of a native is the natural way to author a reusable hinted concept.

### On a Structure Field

Each field blueprint accepts an optional `hints` key (see [Field Blueprint](./mthds-format.md#field-blueprint)):

```toml
[concept.CandidateProfile.structure]
full_name = { type = "text", description = "Full name", required = true, hints = { intent = "label" } }
bio       = { type = "text", description = "Short biography", hints = { intent = "prose" } }
```

### On a Pipe Input Slot

An input slot declared in the expanded form accepts an optional `hints` key (see [Input slot declarations](./mthds-format.md#input-slot-declarations)):

```toml
[pipe.summarize]
type        = "PipeLLM"
description = "Summarize a contract, following optional steering instructions"
output      = "Summary"

[pipe.summarize.inputs]
contract     = "legal.Contract"
instructions = { concept = "Text?", hints = { intent = "prose" } }
```

Slot-level hints exist on inputs only. Result presentation is served by concept-level hints on the output concept.

### On a Pipe

Every concrete pipe accepts an optional `hints` key beside its `description` (see [What a Step Does](./mthds-format.md#what-a-step-does)), which carries the [pipe vocabularies](#the-pipe-vocabularies):

```toml
[pipe.review_clause]
type        = "PipeLLM"
description = "Hold one clause against the playbook's position on it"
hints       = { task = "comparison" }
inputs      = { clause = "legal.Clause", playbook = "legal.Playbook" }
output      = "legal.ClauseReview"
prompt      = "Compare this clause with the playbook: @clause\n\n@playbook"
```

A pipe's hints are its own. They do not reach the pipes a controller runs, the pipe's input slots or its output concept, and a contract-only signature carries none, the pipe implementing it carrying them instead.

## Precedence and Inheritance

The effective hints of a site are assembled **key by key** from at most two layers:

1. the hints of the concept that types the site — an input slot's concept, a `concept`-typed field's `concept_ref`, or a list field's `item_concept_ref` — where a refining concept inherits its base's hints along the refinement chain, a nearer declaration winning key by key; a site typed by a field type rather than a concept (`text`, `integer`, `number`, …) has no concept layer;
2. the site's own hints — a structure field's `hints`, or an input slot's `hints` in the expanded form.

The site layer wins, key by key. A key absent at every layer is absent, and the [default reading](./default-readings.md) applies where the standard defines one, the consumer's defaults elsewhere. A pipe's hints have one layer, the pipe's own.

A key declared at a farther layer can be **overridden** at a nearer one, but not **cleared**: there is no syntax to unset an inherited key. An empty `hints` table is equivalent to no hints and so inherits everything; an empty string is an unknown word, not a clearing mark. An unknown word at a nearer layer still replaces the inherited one — the nearer layer wins — and a consumer then ignores it and falls back to the default reading, or to its own defaults where the standard defines none; that is a warning-bearing accident, not a clearing mechanism. A refinement or site that wants a different presentation names the intent it wants. Should a later version of the standard define a clearing mark, it is a vocabulary addition under [Vocabulary Growth and Versioning](#vocabulary-growth-and-versioning).

```toml
[concept.Summary]
description = "A summary of the source material"
refines     = "native.Text"
hints       = { intent = "prose" }

[pipe.make_tagline]
type        = "PipeLLM"
description = "Condense a summary into a one-line tagline"
output      = "Text"

[pipe.make_tagline.inputs]
summary = { concept = "Summary", hints = { intent = "label" } }
```

`Summary` is prose everywhere it appears — except in `make_tagline`, whose slot declares that *this use* of a summary is a one-liner. The slot's `label` overrides the concept's `prose` for that site only.

## Hints in the Library Crate

Hints ride the concept and pipe objects of the [normalized library crate](./library-crate.md) — they are blueprint content like any other. Normalization gives them their canonical form, each rule attached to the step that applies it:

- Each concept carries its **effective hints** — the key-by-key merge along its refinement chain — assembled when refinement is flattened (see [Flatten Refinement](./library-crate.md#3-flatten-refinement)), the same pass that gives a flattened concept its complete effective field set. A consumer reads a concept's hints without walking any chain. A merge that yields nothing leaves the concept without a `hints` member. A structure field's and an input slot's `hints` are carried **as authored**: the site-over-concept merge of [Precedence and Inheritance](#precedence-and-inheritance) is the consumer's to perform, both layers being present in the crate. A pipe's `hints` are carried as authored too, on the pipe object.
- Empty `hints` tables are removed when defaults and multiplicity are materialized (see [Materialize Defaults and Multiplicity](./library-crate.md#5-materialize-defaults-and-multiplicity)). Absent hints are an absent member — never `null`, never an empty table. An input slot carrying no hints, `description`, [contract fact](./mthds-format.md#contract-facts) or `choices` normalizes exactly as the string form does, whichever form authored it: `x = { concept = "S" }` and `x = "S"` are the same slot in the crate and hash identically; a slot carrying any of them is carried in the expanded form, those members beside the slot's concept reference, whose multiplicity and presence markers are materialized exactly as a string-form slot's are. In canonical serialization a `hints` table's entries are emitted sorted by key, like every map whose keys the schema does not fix. A slot, field, or concept carrying no hints therefore normalizes exactly as it did before hints existed, so a library that authors no hints keeps its fingerprint.

Hints live inside the crate's hashed members and are therefore part of its [fingerprint](./library-crate.md#fingerprint): a hint edit is a change to the method's authored presentation, and two crates differing only in hints are distinct artifacts — the same reasoning that fingerprints a domain's `description`.

## The Hints Test

A key or a word belongs in the hints table, rather than in the semantic layer, only when it passes three tests, and every addition to the vocabularies MUST pass all three:

1. **It names what a value is or what part it plays, never a widget.** `prose`, not `textarea`; `setting`, not `collapsible`; `title`, not `bold`.
2. **It changes no verdict.** A method computes the same output, validates the same payloads and starts the same runs whatever the hint says.
3. **A consumer can ignore it.** Every site stays presentable without it, from the [default readings](./default-readings.md) and the consumer's defaults, and a consumer that presents a reading the default readings define presents the stated one where the hint states it.

The keys and words of this version pass them. A `role` changes nothing a method computes, so a slot keeps its meaning without one; a `part` changes no field's type or validity; and the picture, document and text words refine how a value is offered or shown, never what it may hold: a `webpage` is a document like any other, and its address is one way of providing it. The pipe keys pass them one by one:

- **`stage`** names the chapter of the method a step belongs to, `intake` or `judgment`, never a band, a colour or a lane. It changes nothing the step does, and a method without it still reads a [stage](./default-readings.md#stage) derived from the pipe type and the step's output, and a consumer may draw no stages at all.
- **`task`** names the kind of work, `comparison` or `ranking`, never an icon. The step's prompt and output decide what it computes, whatever its task says, and a method without it reads the [task](./default-readings.md#task) derived from the pipe type and the step's output, or none.
- **`focus`** names how much a step matters to a reader, `key` or `minor`, never `expanded` or `collapsed`. It changes no run and no verdict, and a method without it reads the [focus](./default-readings.md#focus) derived from the step's stage.
- **`stakes`** names what a mistake costs, `high`, never a red outline. It asks for no approval and changes nothing a run does; a step a person must approve before a run goes on would be an execution fact, and would belong to the semantic layer. A consumer that ignores it marks no step.

What fails the tests goes elsewhere: a bound, a unit, a text format or a file's [formats](./mthds-format.md#file-formats) change what a value is and belong to the [contract facts](./mthds-format.md#contract-facts); the words of a choice option and its `tone` sit on the [option table](./mthds-format.md#choice-options), where a flat hints map has no place; and a pipe's [`activity`](./mthds-format.md#what-a-run-shows) and [`action`](./mthds-format.md#what-a-step-does) are free text, as a description is, not words from a vocabulary.

## Changes Between Pinned Vocabularies

### From the Vocabulary Pinned at 11.1.0

- The `stage`, `task`, `focus` and `stakes` keys are defined, with the [pipe vocabularies](#the-pipe-vocabularies), and a pipe becomes a site of hints.

A pipe carried no `hints` table before `11.2.0`, so no earlier bundle carries these keys on a pipe. A bundle that carried one of them on a concept, a field or an input slot carried it as an unknown key, which an implementation warned about and preserved; under `11.2.0` it is a key that applies to nothing there, still warned about and preserved, and the bundle validates as before.

### From the Vocabulary Pinned at 9.2.0

- The intent word `webpage` is added, applying to document-valued sites.

A bundle that used `webpage` under a standard version from `9.2.0` to `11.0.0` carried it as an unknown word, which an implementation warned about and preserved, so its meaning was the consumer's defaults. Under `11.1.0` the same bundle means what this page defines, and it validates as before.

### From the Vocabulary Pinned at 2.0.0

- The `role` key is defined, with the words `subject`, `context`, `guidance`, `reference` and `setting`.
- The `part` key is defined, with the words `title`, `summary`, `verdict`, `metric`, `body`, `evidence` and `detail`.
- The intent words `code`, `identifier`, `question`, `photo`, `screenshot` and `scan` are added, with the image-valued and document-valued sites they apply to.

A bundle that used one of these keys or words under a standard version from `2.0.0` to `9.1.3` carried it as an unknown key or word, which an implementation warned about and preserved, so its meaning was the consumer's defaults. Under `9.2.0` the same bundle means what this page defines, and it validates as before.

## Vocabulary Growth and Versioning

- The vocabulary and the set of defined keys are pinned per standard version. Any change to either [bumps the standard version](./versioning.md#what-bumps-the-standard-version) and re-pins the vocabulary at that version. Additions are minor versions of the standard.
- A word, once defined, is never reused with a different meaning. Removing a word is a major version.
- The content-leniency rule above is what makes growth non-breaking in practice: an implementation built against this version warns on, preserves, and otherwise ignores words and keys from a later one.

## Non-Goals

- **No widget vocabulary.** `textarea`, `slider`, `dropdown`, and their kin are not, and will never be, hint values.
- **No layout or styling.** Field order is the authored order, not a hint's to set. Sizing, grouping, and theming belong to consumers.
- **No validation semantics.** A hint never participates in any verdict; the semantic layer alone decides what a valid payload is.
- **No per-consumer targeting.** A hint states intent once, for every consumer; there is no syntax to address a hint to one kind of surface.
