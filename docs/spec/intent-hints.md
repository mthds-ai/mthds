---
description: "Formal specification of MTHDS intent hints — optional, non-normative presentation intent attached to concepts, structure fields, and pipe input slots."
---

# Intent Hints

Intent hints let a bundle author state what a value *is* to the person providing or reading it — so any consumer rendering the method (a fill-in form, a result view, a documentation page) can present it well without guessing.

```toml
[concept.Instructions]
description = "Steering instructions for how the work should be done"
refines     = "native.Text"
hints       = { intent = "prose" }
```

A hint names **intent, never a widget**. `prose` says the value is flowing natural language; it does not say `textarea`. Intent survives design systems and decades; widget names do not — the same lesson HTML's input types encode, where `type="tel"` names what the value is and each platform decides what that means for presentation.

Hints are strictly optional and strictly presentational. Everything a value *is* structurally — its type, its structure, its allowed choices, its presence, its multiplicity — belongs to the semantic layer of the language, and hints never carry any of it.

## Specification Status

This document specifies a forward contract, and the reference implementation now realizes its **authoring surface**: as of `pipelex` v0.55.0 the blueprint models carry the `hints` members and the expanded input slot form, and the published MTHDS schema (`mthds_schema.json`), regenerated from those models, describes both. It follows the same convention as the not-yet-implemented sections of the [Library Crate Format](./library-crate.md#specification-status) — implementations are brought into conformance with this document, and conformance is asserted as each piece lands — so an authoring surface that exists is not the whole contract realized: a consumer must still accept the expanded slot form before it can honour a hint, and not every one does. The [Library Crate Format](./library-crate.md#crate-structure) rule that crate objects carry no members outside that schema is read against this regenerated schema. The copy committed here describes hints; mthds.ai serves it from the next site deploy.

## The Two Governing Rules

Every hint, present and future, is bound by two rules:

1. **Hints are non-normative.** An implementation MUST NOT consult hints when executing a pipe, validating a payload, deciding whether an input blocks a run, or producing any verdict about a bundle, library, or method. The presence, absence, or content of any well-formed hint MUST NOT change any of those outcomes. A *verdict* here is the validity outcome — whether a bundle, library, or method is valid, whether a payload conforms, whether a run proceeds. Advisory diagnostics are outside it: hint content may produce a warning (see the content rules below) and nothing stronger.
2. **Consumers that ignore hints stay correct.** Every site is presentable with no hint: absence means the consumer's own defaults apply, derived from the semantic layer. A hint refines a presentation the semantics already determine; it MUST NOT be the only source of any fact a consumer needs.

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

- This version of the standard defines three keys: `intent`, whose value is a word from the [intent vocabulary](#the-intent-vocabulary); `role`, whose value is a word from the [role vocabulary](#the-role-vocabulary); and `part`, whose value is a word from the [part vocabulary](#the-part-vocabulary).
- An unknown key, or an unknown word of a defined key, MUST NOT be rejected. A validating implementation SHOULD report it as a warning, on whatever advisory diagnostics channel it provides. Well-formed unknown entries MUST be preserved when producing a [library crate](./library-crate.md).
- An empty `hints` table is equivalent to no `hints` at all.

The split is deliberate, and the two governing rules explain it: they bind the *meaning* of hints, not the well-formedness of the bundle. A malformed `hints` member is not a hint — it is broken structure, and it fails loudly at author time. A well-formed hint an implementation does not recognize is content from a newer vocabulary, and it passes through untouched.

**The flatness invariant:** the `hints` table is, and will remain, a flat map of string keys to string values. Future versions of the standard MAY define new keys and new intent words; they will not change the shape. This is what lets an implementation validate the shape strictly while staying lenient about content it does not know — a bundle authored against a newer standard version never fails an older implementation's shape check because of its hints.

## The Intent Vocabulary

The `intent` key takes one word from a closed vocabulary, pinned per standard version like the [native concept definitions](./native-concepts.md). The vocabularies on this page — the intent words, the [role words](#the-role-vocabulary), the [part words](#the-part-vocabulary) and the set of defined keys — were pinned together at MTHDS `11.1.0`, and are normative for every standard version from `11.1.0` until a later version pins new ones: an implementation of standard version `V` reads the vocabularies pinned at the greatest version less than or equal to `V` (see [Versioning](./versioning.md#the-pinned-native-set-under-one-number)). How they differ from the vocabulary pinned before is recorded under [Changes Between Pinned Vocabularies](#changes-between-pinned-vocabularies). The intent vocabulary defines:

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
- On a **plural site** — an input slot or an `output` with `[]` or `[N]` multiplicity, or a structure field with `type = "list"` — applicability is judged against the item as if it stood alone: a slot's or an output's item is its concept; a list field's item is a field of its `item_type`, which for `item_type = "concept"` is the concept its `item_concept_ref` names. An applicable word refines the presentation of each item. The collection's own presentation follows from its semantics. An item that is itself plural is judged by the same rule again. A site with no type, a `dict` field, and any site of a type not named above is of none of these classes, and no intent word of this version applies to it.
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

A role describes the job, and so it holds whatever the slot's value class: a document, a text or a structure may each be the subject. Absent a role, a consumer applies its own defaults derived from the semantic layer; a sensible one reads a file input as the subject, an optional prose text as guidance, an optional slot holding a choice or a number as a setting and anything else as context. A slot that is honestly two things, such as an earlier version of a contract that is both context and reference, takes the role that should decide how it is presented.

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

## Attachment Sites

Hints attach at three sites, forming two levels. A concept and its structure fields carry **concept-level** knowledge that travels with the concept wherever it is used; a pipe input slot carries a **slot-level** override local to one use. A structure field is both at once: its hints travel with the concept that owns it, and they refine the concept its `concept_ref` or `item_concept_ref` names, when it has one (see [Precedence and Inheritance](#precedence-and-inheritance)).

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

## Precedence and Inheritance

The effective hints of a site are assembled **key by key** from at most two layers:

1. the hints of the concept that types the site — an input slot's concept, a `concept`-typed field's `concept_ref`, or a list field's `item_concept_ref` — where a refining concept inherits its base's hints along the refinement chain, a nearer declaration winning key by key; a site typed by a field type rather than a concept (`text`, `integer`, `number`, …) has no concept layer;
2. the site's own hints — a structure field's `hints`, or an input slot's `hints` in the expanded form.

The site layer wins, key by key. A key absent at every layer is absent, and the consumer's defaults apply.

A key declared at a farther layer can be **overridden** at a nearer one, but not **cleared**: there is no syntax to unset an inherited key. An empty `hints` table is equivalent to no hints and so inherits everything; an empty string is an unknown word, not a clearing mark. An unknown word at a nearer layer still replaces the inherited one — the nearer layer wins — and a consumer then ignores it and falls back to its own defaults; that is a warning-bearing accident, not a clearing mechanism. A refinement or site that wants a different presentation names the intent it wants. Should a later version of the standard define a clearing mark, it is a vocabulary addition under [Vocabulary Growth and Versioning](#vocabulary-growth-and-versioning).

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

- Each concept carries its **effective hints** — the key-by-key merge along its refinement chain — assembled when refinement is flattened (see [Flatten Refinement](./library-crate.md#3-flatten-refinement)), the same pass that gives a flattened concept its complete effective field set. A consumer reads a concept's hints without walking any chain. A merge that yields nothing leaves the concept without a `hints` member. A structure field's and an input slot's `hints` are carried **as authored**: the site-over-concept merge of [Precedence and Inheritance](#precedence-and-inheritance) is the consumer's to perform, both layers being present in the crate.
- Empty `hints` tables are removed when defaults and multiplicity are materialized (see [Materialize Defaults and Multiplicity](./library-crate.md#5-materialize-defaults-and-multiplicity)). Absent hints are an absent member — never `null`, never an empty table. An input slot carrying no hints, `description`, [contract fact](./mthds-format.md#contract-facts) or `choices` normalizes exactly as the string form does, whichever form authored it: `x = { concept = "S" }` and `x = "S"` are the same slot in the crate and hash identically; a slot carrying any of them is carried in the expanded form, those members beside the slot's concept reference, whose multiplicity and presence markers are materialized exactly as a string-form slot's are. In canonical serialization a `hints` table's entries are emitted sorted by key, like every map whose keys the schema does not fix. A slot, field, or concept carrying no hints therefore normalizes exactly as it did before hints existed, so a library that authors no hints keeps its fingerprint.

Hints live inside the crate's hashed members and are therefore part of its [fingerprint](./library-crate.md#fingerprint): a hint edit is a change to the method's authored presentation, and two crates differing only in hints are distinct artifacts — the same reasoning that fingerprints a domain's `description`.

## The Hints Test

A key or a word belongs in the hints table, rather than in the semantic layer, only when it passes three tests, and every addition to the vocabularies MUST pass all three:

1. **It names what a value is or what part it plays, never a widget.** `prose`, not `textarea`; `setting`, not `collapsible`; `title`, not `bold`.
2. **It changes no verdict.** A method computes the same output, validates the same payloads and starts the same runs whatever the hint says.
3. **A consumer can ignore it.** Every site stays presentable without it, from the consumer's defaults.

The keys and words of this version pass them. A `role` changes nothing a method computes, so a slot keeps its meaning without one; a `part` changes no field's type or validity; and the picture, document and text words refine how a value is offered or shown, never what it may hold: a `webpage` is a document like any other, and its address is one way of providing it. What fails the tests goes elsewhere: a bound, a unit or a format changes what a value is and belongs to the [contract facts](./mthds-format.md#contract-facts); the words of a choice option and its `tone` sit on the [option table](./mthds-format.md#choice-options), where a flat hints map has no place; and a pipe's [`activity`](./mthds-format.md#what-a-run-shows) is free text, as a description is, not a word from a vocabulary.

## Changes Between Pinned Vocabularies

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
