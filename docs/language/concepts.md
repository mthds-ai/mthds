---
description: "Define typed data structures in MTHDS using concepts — with fields, inheritance, and template-powered defaults."
---

# Concepts

Concepts are typed data declarations. They define the vocabulary of a domain — the kinds of data that pipes accept as input and produce as output.

## Simple Concepts

The simplest form of concept declaration uses a flat `[concept]` table. Each key is a concept code, and the value is a description string:

```toml
[concept]
ContractClause = "A clause extracted from a legal contract"
UserProfile    = "A user's profile information"
```

These concepts exist as named types. They have no internal structure — they are semantic labels that give meaning to data flowing through pipes.

**Naming rule:** Concept codes must be `PascalCase`, matching the pattern `[A-Z][a-zA-Z0-9]*`. Examples: `ContractClause`, `UserProfile`, `CVAnalysis`.

### Naming Guidelines

Beyond the PascalCase rule, follow these principles for clear, reusable concept names:

**1. Define what it is, not what it's for.**

```toml
[concept]
# Avoid — includes usage context
TextToSummarize = "Text that needs to be summarized"

# Prefer — defines the essence
Article = "A written composition on a specific topic"
```

A concept should describe the nature of the data, not the role it plays in a particular pipe.

**2. Use singular forms.**

```toml
[concept]
# Avoid — plural form
Invoices = "Commercial documents from sellers"

# Prefer — singular form
Invoice = "A commercial document issued by a seller to a buyer"
```

Concepts are always singular. Use [multiplicity](multiplicity.md) to express quantity.

**3. Avoid unnecessary adjectives.**

```toml
[concept]
# Avoid — includes subjective qualifier
LongArticle = "A lengthy written composition"

# Prefer — neutral description
Article = "A written composition on a specific topic"
```

Keep concept names factual and neutral. Qualitative distinctions belong in the pipe logic, not in the concept name.

## Structured Concepts

When a concept needs internal structure — specific fields with types — use a `[concept.<ConceptCode>]` sub-table:

```toml
[concept.LineItem]
description = "A single line item in an invoice"

[concept.LineItem.structure]
product_name = { type = "text", description = "Name of the product", required = true }
quantity     = { type = "integer", description = "Quantity ordered", required = true }
unit_price   = { type = "number", description = "Price per unit", required = true }
```

The `structure` table defines the fields of the concept. Each field has a type and a description.

Both simple and structured forms can coexist in the same bundle:

```toml
[concept]
ContractClause = "A clause extracted from a legal contract"

[concept.LineItem]
description = "A single line item in an invoice"

[concept.LineItem.structure]
product_name = { type = "text", description = "Name of the product", required = true }
quantity     = { type = "integer", description = "Quantity ordered", required = true }
unit_price   = { type = "number", description = "Price per unit", required = true }
```

## Concept Blueprint Fields

When using the structured form `[concept.<ConceptCode>]`:

| Field | Required | Description |
|-------|----------|-------------|
| `description` | Yes | Human-readable description of the concept. |
| `structure` | No | Field definitions. If a string, it is a shorthand description (equivalent to a simple declaration). If a table, each key is a field name mapped to a field blueprint. |
| `refines` | No | A concept reference indicating specialization of another concept. |
| `hints` | No | Optional [intent hints](../spec/intent-hints.md) — non-normative presentation intent that travels with the concept. |
| `unit` | No | The [unit](../spec/mthds-format.md#units) a number of this concept is counted in, such as `"EUR"` or `"percent"`. Only on a concept that refines `Number`. |
| `file_formats` | No | The [file formats](../spec/mthds-format.md#file-formats) a file of this concept may be, such as `["xlsx", "csv"]`. Only on a concept that refines `Document`, `Image` or `Audio`. |

`refines` and `structure` cannot both be present on the same concept. A concept either refines another concept or defines its own structure, not both.

## Field Types

Each field in a concept's `structure` is defined by a field blueprint. The `type` field determines the kind of data:

| Type | Description | Example `default_value` |
|------|-------------|------------------------|
| `text` | A string value. | `"hello"` |
| `integer` | A whole number. | `42` |
| `number` | A numeric value (integer or floating-point). | `3.14` |
| `boolean` | A true/false value. | `true` |
| `date` | A calendar date value. | *(datetime)* |
| `datetime` | A date with a time of day (a point in time). | *(datetime)* |
| `time` | A time of day, optionally with a UTC offset. | *(time)* |
| `list` | An ordered collection. Use `item_type` to specify element type. | `["a", "b"]` |
| `dict` | A key-value mapping. Requires `key_type` and `value_type`. | *(table)* |
| `concept` | A reference to another concept. Requires `concept_ref`. Cannot have a `default_value`. | *(not allowed)* |

When `type` is omitted and `choices` is provided, the field becomes an enumeration — its value must be one of the listed values (see [Choices With Words](#choices-with-words)).

## Field Blueprint Reference

The complete set of attributes available on each field in a concept's `structure`:

| Attribute | Required | Description |
|-----------|----------|-------------|
| `description` | Yes | Human-readable description. |
| `type` | Conditional | The field type (see table above). Required unless `choices` is provided. |
| `required` | No | Whether the field is required. Default: `false`. |
| `default_value` | No | Default value, must match the declared type. |
| `choices` | No | Fixed set of allowed values, each a string or an option table with a `label`, a `description` and a `tone`. When set, `type` must be omitted. |
| `key_type` | Conditional | Key type for `dict` fields. Required when `type = "dict"`. |
| `value_type` | Conditional | Value type for `dict` fields. Required when `type = "dict"`. |
| `item_type` | No | Item type for `list` fields. When `"concept"`, requires `item_concept_ref`. |
| `concept_ref` | Conditional | Concept reference for `concept`-typed fields. Required when `type = "concept"`. |
| `item_concept_ref` | Conditional | Concept reference for list items when `item_type = "concept"`. |
| `hints` | No | Optional [intent hints](../spec/intent-hints.md) for the field — non-normative presentation intent. |
| `minimum`, `maximum`, `exclusive_minimum`, `exclusive_maximum` | No | Bounds of a number field. |
| `min_length`, `max_length`, `pattern`, `format` | No | The length, the shape and the format of a text field. |
| `unit` | No | The unit a number field is counted in. |
| `aggregate` | No | `sum` or `average`: how the values of a number field combine across records. |
| `examples` | No | Examples of a good value. |
| `file_formats` | No | The formats a file field's file may be, on a field whose concept is or refines `Document`, `Image` or `Audio`. |

## A Complete Example

This concept demonstrates every field type:

```toml
[concept.CandidateProfile]
description = "A candidate's profile for job matching"

[concept.CandidateProfile.structure]
full_name        = { type = "text", description = "Full name", required = true }
years_experience = { type = "integer", description = "Years of professional experience" }
gpa              = { type = "number", description = "Grade point average" }
is_active        = { type = "boolean", description = "Whether actively looking", default_value = true }
graduation_date  = { type = "date", description = "Date of graduation" }
last_seen_at     = { type = "datetime", description = "Last activity timestamp" }
preferred_slot   = { type = "time", description = "Preferred interview time of day" }
skills           = { type = "list", item_type = "text", description = "List of skills" }
metadata         = { type = "dict", key_type = "text", value_type = "text", description = "Additional metadata" }
seniority_level  = { description = "Seniority level", choices = ["junior", "mid", "senior", "lead"] }
address          = { type = "concept", concept_ref = "Address", description = "Home address" }
references       = { type = "list", item_type = "concept", item_concept_ref = "ContactInfo", description = "Professional references" }
```

## Contract Facts

A field can say more about its value than its type: the range a number lies in, how long a text may be, the format it is written in, the unit a number counts and examples of a good value.

```toml
[concept.SupplierReview]
description = "A review of one supplier"

[concept.SupplierReview.structure]
score    = { type = "integer", description = "Overall score", required = true, minimum = 1, maximum = 5 }
budget   = { type = "number", description = "Budget for the year", minimum = 0, unit = "EUR", aggregate = "sum" }
contact  = { type = "text", description = "Who to write to", format = "email" }
headline = { type = "text", description = "The review in one line", max_length = 120, examples = ["Reliable but slow to invoice"] }
```

The bounds, the lengths, `pattern` and `format` are checked: a score of 6 or a malformed email address is an invalid value. `unit`, `aggregate` and `examples` describe the value without constraining it: a result view shows `budget` as an amount in euros and may add a total row to a table of reviews, and a form offers the example as a suggestion. Each key applies to one kind of field — a bound to a number, a length to a text — and a key on the wrong kind of field is an error. The [specification](../spec/mthds-format.md#contract-facts) lists the formats, the units and every rule.

A unit can also sit on a concept that refines `Number`, so that every use of it is counted the same way:

```toml
[concept.Amount]
description = "An amount of money in euros"
refines     = "Number"
unit        = "EUR"
```

A field or an input slot typed by `Amount` is counted in euros unless it declares a `unit` of its own.

A concept that refines `Document`, `Image` or `Audio` can say which files it may be:

```toml
[concept.SalesWorkbook]
description  = "The quarter's sales figures, as a spreadsheet"
refines      = "Document"
file_formats = ["xlsx", "csv"]
```

A `SalesWorkbook` is an Excel workbook or a CSV file, and a run given a PDF in its place is refused, before it starts when the runtime reads the file then, and otherwise at the step that first reads it, such as a file given by an address fetched only then. A file's type is the one learned when its bytes are read, such as the type a web address answers with, and the `mime_type` the value declares counts only when that read gives none. A form offers only those files, and a drawing of the method shows a spreadsheet. A field or an input slot typed by `SalesWorkbook` takes the same formats unless it declares a `file_formats` list of its own, which replaces them and may only narrow them, as a concept refining `SalesWorkbook` may: a file outside a `SalesWorkbook`'s formats is not a `SalesWorkbook`, wherever it is used. The [specification](../spec/mthds-format.md#file-formats) lists every format token with its media types.

## Choices With Words

An option of `choices` can be written as a table that gives it a label, a description and a tone:

```toml
[concept.ClauseReview.structure]
verdict = { description = "What to do with the clause", required = true, choices = [
  { value = "accept",    label = "Accept",    tone = "positive" },
  { value = "negotiate", label = "Negotiate", tone = "caution", description = "Acceptable once the wording changes" },
  { value = "refuse",    label = "Refuse",    tone = "negative" },
] }
```

Only `value` is checked: the output holds `"negotiate"`, never `"Negotiate"`. The label, the description and the tone are for the people reading the result — a badge reading "Negotiate" in the colour a design gives to `caution`. The tone is one of `positive`, `caution`, `negative` and `neutral`, and an option without one is shown as neutral, never coloured from its words. See [Choice Options](../spec/mthds-format.md#choice-options).

## Concept Refinement

Refinement establishes a specialization relationship between concepts. A refined concept inherits the semantic meaning of its parent and can be used anywhere the parent is expected.

```toml
[concept.NonCompeteClause]
description = "A non-compete clause in an employment contract"
refines     = "ContractClause"
```

`NonCompeteClause` is a specialization of `ContractClause`. Any pipe that accepts `ContractClause` also accepts `NonCompeteClause`.

!!! note "Type Compatibility — Substitutability"
    Refined concepts are **substitutable** for their parent. If a pipe declares `inputs = { clause = "ContractClause" }`, you can pass a `NonCompeteClause` (or any other concept that refines `ContractClause`) as the `clause` input. This follows the standard subtyping rule: a specialized type is always valid where the general type is expected.

The `refines` field accepts three forms of concept reference:

- **Bare code:** `"ContractClause"` — resolved within the current bundle's domain.
- **Domain-qualified:** `"legal.ContractClause"` — resolved within the current package.
- **Cross-package:** `"acme_legal->legal.contracts.NonDisclosureAgreement"` — resolved from a dependency.

Cross-package refinement is how you build on another package's vocabulary without merging namespaces. See [Namespace Resolution](namespace-resolution.md) for the full resolution rules.

## When to Refine vs. When to Create a New Concept

Choosing between refinement and a new concept depends on the semantic relationship and whether you need custom structure.

**Refine** when the new concept is genuinely a specialized version of an existing one and the parent's structure is sufficient:

```toml
[concept.Invoice]
description = "A commercial document issued by a seller to a buyer"
refines = "Document"

[concept.VIPCustomer]
description = "A high-value customer with special privileges"
refines = "Customer"
```

Refinement is the right choice when you want substitutability — an `Invoice` can be used wherever a `Document` is expected.

**Create a new concept** when the data needs its own structure, or when it does not naturally fit as a subtype of any existing concept:

```toml
[concept.InvoiceData]
description = "Extracted data from an invoice"

[concept.InvoiceData.structure]
invoice_number = { type = "text", description = "Invoice identifier", required = true }
total_amount   = { type = "number", description = "Total amount due" }
line_items     = { type = "list", item_type = "concept", item_concept_ref = "LineItem", description = "Invoice line items" }
```

!!! tip "Don't over-refine"
    Avoid creating refinements for distinctions that belong in processing logic rather than in the type system. For example, `SmallInvoice` and `LargeInvoice` are better handled as a single `Invoice` concept with the pipe deciding how to process different amounts.

## Native Concepts

MTHDS provides a set of built-in concepts that are always available in every bundle without declaration. They belong to the reserved `native` domain.

| Code | Description |
|------|-------------|
| `Dynamic` | A dynamically-typed value. |
| `Text` | A text string. |
| `Image` | An image (binary). |
| `Document` | A document (e.g., PDF, web page). |
| `Audio` | An audio recording, or generated speech. |
| `Html` | HTML content. |
| `TextAndImages` | Combined text and image content. |
| `Number` | A numeric value. |
| `YesNo` | The answer to a yes/no question. |
| `Choice` | One option picked out of a declared set. |
| `Rating` | A position on an ordered scale of described levels. |
| `Date` | A calendar date, optionally with a time of day. |
| `Time` | A time of day, optionally with a UTC offset. |
| `Page` | A single page extracted from a document. |
| `JSON` | A JSON value. |
| `SearchResult` | A web search result with answer and sources. |
| `Transcript` | The text of a recording, in segments. |
| `TranscriptSegment` | A stretch of a transcript, with its speaker and times when known. |
| `Anything` | Accepts any type. |
| `Composite` | A named composition of contents. |

Native concepts can be referenced by bare code (`Text`, `Image`) or by qualified reference (`native.Text`, `native.Image`). Bare native codes always take priority during name resolution.

A bundle cannot declare a concept with the same code as a native concept. For example, defining `[concept] Text = "My custom text"` is an error.

### Native Concept Fields

The most commonly used native concepts have the following fields. A native that carries several values, such as `Image`, `Html` or `Page`, has its fields reached in prompts via dot notation (e.g., `$page_content.page_view`). `Text`, `Number`, `Time` and `JSON` each hold a single value and are reached only whole (`$note`): a path never reads one of their fields, so `$note.text` or `$note.url` is rejected as `method.field_path_unresolved`.

**Text** — `text`, the string value. A large text may be stored rather than carried inline: it then carries `url` (where the text is stored: a storage URI, an HTTP(S) URL, or a base64 data URL) in place of `text`, with `size` (its length in bytes), `mime_type` (`text/plain` or `text/markdown`) and `preview` (its first few hundred characters) beside it. A value holds exactly one of `text` and `url`. `url`, `size`, `mime_type` and `preview` describe the stored form and are not readable by dot notation: `$note` in a prompt renders the text whichever form it takes.

**Image** — `url` (location of the image: a storage URI, an HTTP(S) URL, or a base64 data URL), `source_prompt` (the prompt used to generate it, if applicable), `caption` (descriptive text), `width` / `height` (pixel dimensions, present together or not at all).

**Document** — `url` (location of the document file or web page), `mime_type` (e.g., `"application/pdf"`), `title` (optional display name), `snippet` (optional text excerpt).

**Audio** — `url` (location of the audio file), `mime_type` (e.g., `"audio/mpeg"`), `filename`, `title` (optional display name), `duration_seconds` (optional length in seconds, never negative), and `source_text` (the text that was spoken, present only on generated speech). An `Audio` carrying `source_text` is generated speech, and a surface playing it says that the voice is generated; one without it states nothing either way. An `Audio` is not a `Document`, and neither is accepted where the other is expected.

**Transcript** — `text` (the whole transcript), `segments` (a list of `TranscriptSegment`, in the order spoken, always present), `language` (optional language tag) and `duration_seconds` (optional length of the recording, in seconds, never negative). A model that does not split its text gives one segment, and a silent recording gives an empty list.

**TranscriptSegment** — `text` (the words of the segment), plus `speaker` (a label such as `Speaker 1`, or a name), `start_seconds` and `end_seconds` when the model gives them, never negative, the start never after the end. Nothing the model does not give is filled in.

**Number** — a single `number` field (integer or floating-point).

**YesNo** — `yes_no` (boolean), and `probability` (optional, the probability that the answer is yes, from 0 to 1) when the producer reports one. Renders as `yes` when true and `no` when false.

**Choice** — `choice` (the key of the selected option), plus `confidence` (from 0 to 1) and `probabilities` (one per option key) when the producer reports them. Renders as its key, so `$team` in a later prompt reads `billing`, and `$team.confidence` reaches the confidence.

**Rating** — `level` (the index of the selected level, counted from 0), `label` (the label of the selected level, when the scale declares labels), plus `confidence`, `probabilities` (one per level index) and `position` (a continuous position on the scale) when the producer reports them. Renders as its label when it has one, and as its level otherwise.

`YesNo`, `Choice` and `Rating` are the verdicts a [PipeJudge](pipes-operators.md#pipejudge) produces. Each requires its verdict and nothing else: a producer that reports no uncertainty leaves those fields out, and a language model writing one, as a PipeLLM does, may fill them with its own estimate.

**Date** — `date` (ISO 8601 calendar date), `time` (optional ISO 8601 time, with UTC offset when the source states one). A Date never uses numeric epoch input and never invents a midnight time.

**Time** — a single `time` field (ISO 8601 time of day, with UTC offset when the source states one).

**TextAndImages** — `text` (the text content), `images` (a list of images associated with the text).

**Page** — `text_and_images` (the extracted text and embedded images from the page), `page_view` (a screenshot or rendering of the entire page as an image).

**SearchResult** — `answer` (the synthesized answer text), `sources` (a list of source citations, each a Document with `title`, `url`, and `snippet`).

**Html** — `inner_html` (the markup) and `css_class` (an optional class for a wrapper). Like a Text, the markup may be stored at `url` instead of carried in `inner_html`, with `size`, `mime_type` (`text/html`) and `preview` beside it; `css_class` stays inline either way.

**JSON** — `json_obj`, the JSON object, or, when it is stored, `url` in its place with `size`, `mime_type` (`application/json`) and `preview` beside it. As with a Text, these fields describe the stored form and are not readable by dot notation: a JSON value is reached only whole.

**Composite** — dynamically named component fields. PipeParallel uses this when branch results are combined without a bespoke structured output concept.

## See Also

- [Specification: Concept Definitions](../spec/mthds-format.md#concept-definitions) — normative reference for all concept fields and validation rules.
- [Pipes — Operators](pipes-operators.md) — how concepts are used as pipe inputs and outputs.
- [Native Concepts table](../spec/mthds-format.md#native-concepts) — full list with qualified references.
- [Native Concept Definitions](../spec/native-concepts.md) — the version-pinned normative blueprint form of every native concept.
