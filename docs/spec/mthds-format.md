---
description: "Complete specification of the .mthds file format — TOML sections for concepts, pipes, domains, and metadata."
---

# .mthds File Format

The `.mthds` file is a TOML document that defines typed data (concepts) and typed transformations (pipes) within a single domain. This page is the normative reference for every field, validation rule, and structural constraint of the format.

## File Encoding and Syntax

A `.mthds` file MUST be a valid TOML document encoded in UTF-8. The file extension MUST be `.mthds`. Parsers MUST reject files that are not valid TOML before any MTHDS-specific validation occurs.

## Top-Level Structure

A `.mthds` file is called a **bundle**. It consists of:

1. **Header fields** — top-level key-value pairs that identify the bundle.
2. **Concept definitions** — a `[concept]` table and/or `[concept.<ConceptCode>]` sub-tables.
3. **Pipe definitions** — `[pipe.<pipe_code>]` sub-tables.

All three sections are optional in the TOML sense (an empty `.mthds` file is valid TOML), but a useful bundle will contain at least one concept or one pipe.

## Header Fields

Header fields appear at the top level of the TOML document, before any `[concept]` or `[pipe]` tables.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `domain` | string | Yes | The domain this bundle belongs to. Determines the namespace for all concepts and pipes defined in this file. |
| `description` | string | No | A human-readable description of what this bundle provides. |
| `system_prompt` | string | No | A default system prompt applied to all `PipeLLM` pipes in this bundle that do not define their own `system_prompt`. |
| `main_pipe` | string | No | The pipe code of the bundle's primary entry point. If set, this pipe is auto-exported when the bundle is part of a package. |

**Validation rules:**

- `domain` MUST be a valid domain code (see [Domain Naming Rules](#domain-naming-rules)).
- `main_pipe`, if present, MUST be a valid pipe code (`snake_case`) and MUST reference a pipe defined in this bundle.

**Example:**

```toml
domain      = "legal.contracts"
description = "Contract analysis methods for legal documents"
main_pipe   = "extract_clause"
```

## Domain Naming Rules

Domain codes define the namespace for all concepts and pipes in a bundle.

**Syntax:**

- A domain code is one or more `snake_case` segments separated by `.` (dot).
- Each segment MUST match the pattern `[a-z][a-z0-9_]*`.
- Domains MAY be hierarchical: `legal`, `legal.contracts`, `legal.contracts.shareholder`.

**Reserved domains:**

The following domain names are reserved and MUST NOT be used as the first segment of any user-defined domain:

- `native` — built-in concept types
- `mthds` — reserved for the MTHDS standard
- `pipelex` — reserved for the reference implementation

A compliant implementation MUST reject bundles that declare a domain starting with a reserved segment (e.g., `native.custom` is invalid).

**Recommendations:**

- Depth SHOULD be 1–3 levels.
- Each segment SHOULD be 1–4 words.

## Concept Definitions

Concepts are typed data declarations. They define the vocabulary of a domain — the kinds of data that pipes accept and produce.

### Simple Concept Declarations

The simplest form of concept declaration uses a flat `[concept]` table where each key is a concept code and the value is a description string:

```toml
[concept]
ContractClause = "A clause extracted from a legal contract"
UserProfile    = "A user's profile information"
```

This form declares concepts with no structure and no refinement. They exist as named types.

### Structured Concept Declarations

A concept with fields uses a `[concept.<ConceptCode>]` sub-table:

```toml
[concept.LineItem]
description = "A single line item in an invoice"

[concept.LineItem.structure]
product_name = { type = "text", description = "Name of the product", required = true }
quantity     = { type = "integer", description = "Quantity ordered", required = true }
unit_price   = { type = "number", description = "Price per unit", required = true }
```

Both forms MAY coexist in the same bundle. A bundle MAY mix simple declarations in `[concept]` with structured declarations as `[concept.<Code>]` sub-tables.

### Concept Blueprint Fields

When using the structured form `[concept.<ConceptCode>]`, the following fields are available:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `description` | string | Yes | Human-readable description of the concept. |
| `structure` | table or string | No | Field definitions for the concept. If a string, it is a shorthand description (equivalent to a simple declaration). If a table, each key is a field name mapped to a field blueprint. |
| `refines` | string | No | A concept reference indicating that this concept is a specialization of another concept. |
| `hints` | table | No | Optional [intent hints](./intent-hints.md) for the concept — non-normative presentation intent that applies wherever the concept is presented. |
| `unit` | string | No | The [unit](#units) a number of this concept is counted in. Allowed only on a concept whose refinement chain reaches `native.Number`. |
| `file_formats` | array of strings | No | The [file formats](#file-formats) a file of this concept may be. Allowed only on a concept whose refinement chain reaches `native.Document`, `native.Image` or `native.Audio`. |

**Validation rules:**

- `refines` and `structure` MUST NOT both be present on the same concept. A concept either refines another concept or defines its own structure, not both.
- `unit`, if present, MUST be a [unit identifier](#units), and the concept MUST be number-valued through its refinement chain: it refines `native.Number`, or refines a concept whose chain reaches `native.Number`. A `unit` on any other concept — a structured concept, a text concept, a concept refining `native.Document` — MUST be rejected, and SHOULD be reported as `method.contract_fact_invalid`.
- `file_formats`, if present, MUST follow the [rules of file formats](#file-formats), and the concept MUST be file-valued through its refinement chain: it refines `native.Document`, `native.Image` or `native.Audio`, or refines a concept whose chain reaches one of them. A `file_formats` on any other concept — a structured concept, a text concept, a concept refining `native.Number` — MUST be rejected, and SHOULD be reported as `method.contract_fact_invalid` with the reason `inapplicable`.
- `refines`, if present, MUST be a valid concept reference: either a bare concept code (`PascalCase`) or a domain-qualified reference (`domain.ConceptCode`). Cross-package references (`alias->domain.ConceptCode`) are also valid.
- Concept codes MUST be `PascalCase`, matching the pattern `[A-Z][a-zA-Z0-9]*`.
- Concept codes MUST NOT collide with native concept codes (see [Native Concepts](#native-concepts)).

### Concept Refinement

Refinement establishes a specialization relationship between concepts. A concept that refines another inherits its semantic meaning and can be used anywhere the parent concept is expected.

```toml
[concept.NonCompeteClause]
description = "A non-compete clause in an employment contract"
refines     = "ContractClause"
```

The `refines` field accepts:

- A bare concept code: `"ContractClause"` — resolved within the current bundle's domain.
- A domain-qualified reference: `"legal.ContractClause"` — resolved within the current package.
- A cross-package reference: `"acme_legal->legal.contracts.NonDisclosureAgreement"` — resolved from a dependency.

### Concept Structure Fields

When `structure` is a table, each key is a field name and each value is a field blueprint. Field names MUST NOT start with an underscore (`_`), as these are reserved for internal use. The standard relies on this rule to tell an absence from a value on the wire: an [absence document](./cli-io-contract.md#the-absence-document) holds the key `_absent`, which no field can be named. Field names MUST NOT collide with reserved field names (Pydantic model attributes and internal metadata fields).

A field's value is either a **field blueprint table** or a **bare string**, which is shorthand for a required text field: `summary = "A one-line summary"` declares exactly what `summary = { type = "text", required = true, description = "A one-line summary" }` declares. The shorthand carries a description and nothing else, so a field needing any other key is written as a table.

#### Field Blueprint

Each field in a concept structure is defined by a field blueprint:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `description` | string | Yes | Human-readable description of the field. |
| `type` | string | Conditional | The field type. Required unless `choices` is provided. |
| `required` | boolean | No | Whether the field is required. Default: `false`. |
| `default_value` | any | No | Default value for the field. Must match the declared type. |
| `choices` | array | No | Fixed set of allowed values, each written as a string or as an [option table](#choice-options) carrying words for people. When `choices` is set, `type` MUST be omitted (the type is implicitly an enum of the given values). |
| `key_type` | string | Conditional | Key type for `dict` fields. Required when `type = "dict"`. |
| `value_type` | string | Conditional | Value type for `dict` fields. Required when `type = "dict"`. |
| `item_type` | string | No | Item type for `list` fields. When set to `"concept"`, `item_concept_ref` is required. |
| `concept_ref` | string | Conditional | Concept reference for `concept`-typed fields. Required when `type = "concept"`. |
| `item_concept_ref` | string | Conditional | Concept reference for list items when `item_type = "concept"`. |
| `hints` | table | No | Optional [intent hints](./intent-hints.md) for the field — non-normative presentation intent. |
| `minimum`, `maximum` | number | No | Inclusive bounds of a number-valued field. A [contract fact](#contract-facts). |
| `exclusive_minimum`, `exclusive_maximum` | number | No | Exclusive bounds of a number-valued field. A [contract fact](#contract-facts). |
| `min_length`, `max_length` | integer | No | Bounds on the length of a text-valued field, in characters. A [contract fact](#contract-facts). |
| `pattern` | string | No | A regular expression a text-valued field matches. A [contract fact](#contract-facts). |
| `format` | string | No | A [format](#formats) a text-valued field is well-formed in. A [contract fact](#contract-facts). |
| `unit` | string | No | The [unit](#units) a number-valued field is counted in. A [contract fact](#contract-facts). |
| `aggregate` | string | No | How the values of a number-valued field combine across records: `sum` or `average`. A [contract fact](#contract-facts). |
| `examples` | array | No | Examples of a good value. A [contract fact](#contract-facts). |
| `file_formats` | array of strings | No | The [file formats](#file-formats) a file-valued field's file may be. A [contract fact](#contract-facts). |

The keys of a field blueprint are a **closed set**, exactly like an [input slot table](#input-slot-declarations)'s. A key this table does not define MUST be rejected — a hopeful key (`min_value`, `placeholder`, `currency`, …) that validated green would be silently dropped, and an author would have no way to learn the field never carried what they wrote. The same holds for a key this table does define, written on a field it does not apply to: a [contract fact](#contract-facts) on a field of the wrong type is rejected, never accepted and ignored.

#### Field Types

The `type` field accepts the following values:

| Type | Description | `default_value` type |
|------|-------------|---------------------|
| `text` | A string value. | `string` |
| `integer` | A whole number. | `integer` |
| `number` | A numeric value (integer or floating-point). | `integer` or `float` |
| `boolean` | A true/false value. | `boolean` |
| `date` | A calendar date value. | `datetime` |
| `datetime` | A date with a time of day (a point in time). | `datetime` |
| `time` | A time of day, optionally with a UTC offset. | `time` |
| `list` | An ordered collection. Use `item_type` to specify element type. | `array` |
| `dict` | A key-value mapping. Requires `key_type` and `value_type`. | `table` |
| `concept` | A reference to another concept. Requires `concept_ref`. Cannot have `default_value`. | *(not allowed)* |

When `type` is omitted and `choices` is provided, the field is an enumeration field. The value MUST be one of the option values the `choices` array declares (see [Choice Options](#choice-options)).

**Validation rules for field types:**

- `type = "dict"`: `key_type` and `value_type` MUST both be non-empty.
- `value_type = "Any"` is a **reserved marker** declaring the dict's value type unspecified: the values are arbitrary, and a consumer surfaces the field as declared imprecision (e.g. `dict[str, Any]` with a caveat), never as a guessed value shape. It appears primarily in materialized [native concept definitions](./native-concepts.md); authors SHOULD declare a concrete value type instead.
- `type = "concept"`: `concept_ref` MUST be set. `default_value` MUST NOT be set.
- `type = "list"` with `item_type = "concept"`: `item_concept_ref` MUST be set.
- `item_concept_ref` MUST NOT be set unless `item_type = "concept"`.
- `concept_ref` MUST NOT be set unless `type = "concept"`.
- If `choices` is provided and `type` is omitted, `default_value` (if present) MUST be one of the option values `choices` declares.
- If both `type` and `default_value` are set, the runtime type of `default_value` MUST match the declared `type`.
- A field MUST NOT declare both `required = true` and `default_value`. A default means "applied when the caller omits the field", which makes absence legal; `required` means "must be present". The pair is two contradictory instructions on one field, and it fails validation rather than resolving to whichever the implementation happens to check first.

**Example — concept with all field types:**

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

#### Contract Facts { #contract-facts }

A field may state facts about its value beyond its type: the range a number lies in, the length or shape of a text, the unit a number is counted in, how a column of such numbers combines, examples of a good value, and the formats a file may be.

```toml
[concept.SupplierReview]
description = "A review of one supplier"

[concept.SupplierReview.structure]
score    = { type = "integer", description = "Overall score", required = true, minimum = 1, maximum = 5, hints = { intent = "rating" } }
budget   = { type = "number", description = "Budget for the year", minimum = 0, unit = "EUR", aggregate = "sum" }
on_time  = { type = "number", description = "Share of deliveries made on time", minimum = 0, maximum = 100, unit = "percent", aggregate = "average" }
contact  = { type = "text", description = "Who to write to", format = "email" }
headline = { type = "text", description = "The review in one line", max_length = 120, examples = ["Reliable but slow to invoice"] }
po_ref   = { type = "text", description = "The purchase order reference", pattern = "^PO-[0-9]{6}$", examples = ["PO-004211"] }
contract = { type = "concept", concept_ref = "Document", description = "The signed framework agreement", file_formats = ["pdf"] }
```

These keys are **contract facts**. Each one states what a value *is*, so it belongs to the semantic layer of the language, where it serves validation, tool-calling, documentation and presentation at once, as the [intent hints](./intent-hints.md#the-two-governing-rules) page requires of every such fact. They fall into two groups:

- **Constraints**: the four numeric bounds, `min_length`, `max_length`, `pattern`, `format` and `file_formats`. A value that breaks one is invalid. A compliant runtime validates a value against them wherever it validates the value's type, and all but `file_formats` project into the [JSON Schema](./pipe-io-contracts.md#the-input-schema) of every slot that holds the field (see [File Formats](#file-formats) for why that one does not).
- **Descriptions**: `unit`, `aggregate` and `examples`. They state what a number counts, how a column of numbers combines and what a good value looks like. No value is ever invalid because of them, and a runtime never refuses a value for them.

Contract facts sit on the value sites that carry [value hints](./intent-hints.md#attachment-sites), a concept, a structure field and an input slot, and never on a pipe, which carries hints about the step rather than a value. They are not hints: a hint may be ignored by every consumer, while a constraint is enforced and a description is a fact a consumer may rely on.

##### Value Classes { #value-classes }

Which contract facts a field takes depends on the class of value it holds:

| Value class | A field holds a value of this class when it is |
|---|---|
| **text-valued** | a `type = "text"` field, or a `type = "concept"` field whose `concept_ref` names a [text-valued concept](./intent-hints.md#the-intent-vocabulary): `native.Text`, a description-only concept, or a concept whose refinement chain reaches one of them |
| **number-valued** | a `type = "integer"` or `type = "number"` field, or a `type = "concept"` field whose `concept_ref` names `native.Number` or a concept whose refinement chain reaches it |
| **date-valued** | a `type = "date"` or `type = "datetime"` field, or a `type = "concept"` field whose `concept_ref` names `native.Date` or a concept whose refinement chain reaches it |
| **time-valued** | a `type = "time"` field, or a `type = "concept"` field whose `concept_ref` names `native.Time` or a concept whose refinement chain reaches it |
| **file-valued** | a `type = "concept"` field whose `concept_ref` names `native.Document`, `native.Image` or `native.Audio`, or a concept whose refinement chain reaches one of them |

The first four are the **plain** value classes: a site of one of them holds a plain value, a text, a number, a date or a time. A file-valued site holds a file, which takes `file_formats` and none of the other facts. Every other field belongs to no value class: a `boolean`, `list` or `dict` field, an enumeration field, and a `concept` field naming any other concept, such as a structured concept or `native.Page`. An [input slot](#input-slot-declarations) is classed the same way by its concept, so `x = { concept = "Number", minimum = 0 }` is a number-valued slot and `x = { concept = "Document", file_formats = ["pdf"] }` a file-valued one.

A contract fact on a field of a concept-typed value class constrains the value the concept carries, not its content object: `minimum` on a field whose concept refines `native.Number` bounds that `Number`'s `number`, `max_length` on a field whose concept refines `native.Text` bounds that `Text`'s text, whether the value travels inline or [stored](./native-concepts.md#stored-values), and `file_formats` on a field whose concept refines `native.Document` constrains the file that `Document` carries.

##### The Keys { #contract-fact-keys }

| Key | Value | Applies to | The value of the field |
|---|---|---|---|
| `minimum` | number | number-valued | is greater than or equal to it |
| `maximum` | number | number-valued | is less than or equal to it |
| `exclusive_minimum` | number | number-valued | is strictly greater than it |
| `exclusive_maximum` | number | number-valued | is strictly less than it |
| `min_length` | integer, at least `0` | text-valued | holds at least this many characters |
| `max_length` | integer, at least `0` | text-valued | holds at most this many characters |
| `pattern` | string | text-valued | matches this regular expression |
| `format` | string | text-valued | is well-formed in this [format](#formats) |
| `unit` | string | number-valued | is counted in this [unit](#units) |
| `aggregate` | `"sum"` or `"average"` | number-valued fields | combines across records by this rule (see [Aggregates](#aggregates)) |
| `examples` | non-empty array | text-valued, number-valued, date-valued, time-valued | is like these examples |
| `file_formats` | non-empty array of [format tokens](#file-formats) | file-valued | is a file in one of these formats |

**Validation rules for contract facts:**

- A contract fact MUST apply to its site's value class. A contract fact on a site of another class, or of no class, MUST be rejected: `minimum` on a `text` field, `max_length` on an `integer` field, `unit` on a `boolean` field, `format` on a `list` field and `examples` on an enumeration field are each an error. A compliant implementation SHOULD report the refusal as `method.contract_fact_invalid` with the reason `inapplicable`.
- Each numeric bound MUST be a finite number, and on an `integer` field an integer. `minimum` and `exclusive_minimum` MUST NOT both be set, and neither may `maximum` and `exclusive_maximum`. The range the bounds leave MUST hold at least one value of the field: `minimum = 5, maximum = 1` is refused, and so is `exclusive_minimum = 1, exclusive_maximum = 2` on an `integer` field, while the same pair on a `number` field is accepted. A contradiction SHOULD be reported with the reason `contradictory`.
- `min_length` and `max_length` MUST be integers of at least `0`, and `min_length` MUST NOT exceed `max_length`. A length counts Unicode code points, as JSON Schema counts the characters of a string. A runtime written in a language whose strings count UTF-16 code units, such as JavaScript, MUST count code points, so that `"😀"` is one character on every engine.
- `pattern` MUST be a valid regular expression in the ECMA-262 dialect that JSON Schema's `pattern` keyword uses, and a pattern that does not compile is refused with the reason `malformed`. It matches anywhere in the value unless it is anchored, as JSON Schema's `pattern` does, so `"^PO-[0-9]{6}$"` matches a whole value and `"PO-"` any value holding `PO-`. An author SHOULD keep to the [interoperable subset JSON Schema recommends](https://json-schema.org/draft/2020-12/json-schema-core#name-regular-expressions), which every engine reads alike.
- A `pattern` MUST be written with at most 4,096 characters, a character here, as in a length, being one Unicode code point. Once each of its counted repetitions is written out at its lower count, it MUST also hold at most 10,000 positions, counted over its source from left to right: each character is one position, anchors and operators such as `^`, `$`, `|`, `.`, `*`, `+` and `?` included; a backslash and the one character after it are one position together, and any further character of a longer escape is one more, so `\d` holds one position and `\x41` three; a character class holds as many positions as the characters it is written with, its brackets included, so `[a-z]` holds five; a group's parentheses and the prefix of a special group, such as `?:`, `?=` or `?<=`, hold none, and a group holds the positions of its contents; and a count `{n}`, `{n,}` or `{n,m}`, written with digits alone, holds none itself and adds `n - 1` copies of the character, escape, class or group just before it, so its upper count plays no part and a lower count of `0` leaves the one copy already counted. Braces that do not hold such a count, or that follow a group holding no position, are characters like any other. So `[a-z]{2000}` holds 10,000 positions and is accepted, `a{0,1000000}` holds one and `(a{3}){4}` twelve, while `^[a-z]{2000}$`, `[a-z]{2001}` and `(ab){1000000}` pass 10,000 and are refused. A pattern past either bound is refused with the reason `malformed`, so every runtime refuses the same patterns whatever its engine can compile.
- `format` MUST be one of the [formats](#formats) below, and `unit` a [unit identifier](#units). Any other value is refused with the reason `malformed`.
- `aggregate` MUST be `"sum"` or `"average"`, and applies to fields only: an input slot holds one value of a pipe, never a column of records, so `aggregate` on a slot is refused with the reason `inapplicable`.
- `examples` MUST be a non-empty array. Each example is written as the value itself, never as a concept's content object: a string for a text-valued site, a number for a number-valued site (an integer on an `integer` field), a TOML local date for a `date` field, a TOML date-time for a `datetime` field, either of the two for a date-valued concept, and a TOML local time for a time-valued site. Each example MUST be a valid value of its site and satisfy every constraint the site declares, so `examples = ["PO-12"]` beside `pattern = "^PO-[0-9]{6}$"` is refused with the reason `value_breaks_contract`. `examples` and `choices` MUST NOT both be set on one site, since the options already list every value.
- A `default_value` MUST satisfy every constraint its field declares, and is refused with the reason `value_breaks_contract` when it does not.
- `file_formats` MUST follow the rules of [File Formats](#file-formats): a list that is not a non-empty array of distinct format tokens is refused with the reason `malformed`, and a token that the site's file class does not take with the reason `inapplicable`, and a token outside the effective file formats of the site's concept with the reason `contradictory`.

| Declaration | Verdict |
|---|---|
| `score = { type = "integer", description = "Score", minimum = 1, maximum = 5 }` | accepted |
| `ratio = { type = "number", description = "Ratio", exclusive_minimum = 0, maximum = 1 }` | accepted |
| `score = { type = "text", description = "Score", minimum = 1 }` | refused: `minimum` does not apply to a text-valued field |
| `score = { type = "integer", description = "Score", minimum = 1.5 }` | refused: a bound on an `integer` field is an integer |
| `score = { type = "integer", description = "Score", minimum = 5, maximum = 1 }` | refused: the range is empty |
| `score = { type = "number", description = "Score", minimum = 0, exclusive_minimum = 0 }` | refused: `minimum` and `exclusive_minimum` together |
| `headline = { type = "text", description = "Headline", min_length = 1, max_length = 120 }` | accepted |
| `headline = { type = "text", description = "Headline", min_length = 10, max_length = 5 }` | refused: `min_length` exceeds `max_length` |
| `count = { type = "integer", description = "Count", max_length = 3 }` | refused: `max_length` does not apply to a number-valued field |
| `po_ref = { type = "text", description = "Reference", pattern = "^PO-[0-9]{6}$" }` | accepted |
| `po_ref = { type = "text", description = "Reference", pattern = "^PO-[0-9" }` | refused: the pattern does not compile |
| `po_ref = { type = "text", description = "Reference", pattern = "^[A-Z0-9]{1300}$" }` | refused: the class, written with eight characters, repeats past 10,000 positions |
| `tags = { type = "list", item_type = "text", description = "Tags", max_length = 20 }` | refused: a `list` field belongs to no value class |
| `level = { description = "Level", choices = ["low", "high"], examples = ["low"] }` | refused: an enumeration field belongs to no value class |
| `code = { type = "text", description = "Code", max_length = 6, examples = ["ABCDEFGH"] }` | refused: the example breaks `max_length` |
| `size = { type = "integer", description = "Size", maximum = 10, default_value = 12 }` | refused: the default breaks `maximum` |
| `when = { type = "date", description = "Date", examples = [2026-07-07] }` | accepted |
| `contract = { type = "concept", concept_ref = "Document", description = "Contract", file_formats = ["pdf"] }` | accepted |
| `name = { type = "text", description = "Name", file_formats = ["pdf"] }` | refused: `file_formats` does not apply to a text-valued field |
| `contract = { type = "concept", concept_ref = "Document", description = "Contract", max_length = 80 }` | refused: `max_length` does not apply to a file-valued field |

##### Formats { #formats }

`format` names how a text value is written, from a closed set. Each format is the JSON Schema format of the same name, and a value well-formed in it is one that format accepts:

| `format` | The value is | Defined by |
|---|---|---|
| `email` | an email address | the `Mailbox` of [RFC 5321](https://www.rfc-editor.org/rfc/rfc5321#section-4.1.2) |
| `uri` | an absolute URI, with its scheme | [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986) |
| `date-time` | a date and a time of day with a UTC offset, written as text | the `date-time` of [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339#section-5.6) |
| `uuid` | a UUID in its hyphenated form | [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562) |
| `hostname` | an Internet host name | [RFC 1123](https://www.rfc-editor.org/rfc/rfc1123) |
| `ipv4` | an IPv4 address in dotted-quad form | [RFC 2673](https://www.rfc-editor.org/rfc/rfc2673#section-3.2) |
| `ipv6` | an IPv6 address | [RFC 4291](https://www.rfc-editor.org/rfc/rfc4291#section-2.2) |

A format is a constraint, so a malformed email address is an invalid value. JSON Schema treats `format` as an annotation unless a validator is told to assert it; a compliant runtime asserts every format of this table, whatever its schema validator does by default. A field whose value is a point in time SHOULD be typed `datetime` rather than `text` with `format = "date-time"`; the format serves a text field that must keep a timestamp exactly as written. The schema format `time` reaches the form descriptors from the `time` field type and `native.Time`, and is not a value of `format`.

| Declaration | Verdict |
|---|---|
| `contact = { type = "text", description = "Contact", format = "email" }` | accepted |
| `contact = { type = "text", description = "Contact", format = "phone" }` | refused: `phone` is not a format |
| `site = { type = "integer", description = "Site", format = "uri" }` | refused: `format` does not apply to a number-valued field |

##### Units { #units }

`unit` names what a number counts, so that a consumer can show `4120` as an amount of euros or `12.5` as a percentage without guessing. A unit identifier is one of:

- **A currency**: three uppercase ASCII letters forming an [ISO 4217](https://www.iso.org/iso-4217-currency-codes.html) alphabetic code, such as `EUR`, `USD` or `JPY`. A value that is not three uppercase ASCII letters is refused. A validator SHOULD warn about a code its copy of ISO 4217 does not list as current, and MUST NOT refuse it for that alone, since the list changes over time and two validators may hold different copies.
- **`percent`**: the number is a percentage, `100` being the whole, so `12.5` reads as 12.5 per cent. A fraction from `0` to `1` is not a percentage and carries no unit.
- **A unit of measure** from this table:

| Quantity | Unit identifiers |
|---|---|
| Length | `mm`, `cm`, `m`, `km` |
| Area | `m2` |
| Volume | `ml`, `l` |
| Mass | `g`, `kg`, `t` |
| Duration | `ms`, `s`, `min`, `h`, `day` |
| Data size | `byte`, `kB`, `MB`, `GB`, counted in powers of 1000 |

Identifiers are compared exactly, letter case included, and nothing else is a unit identifier. A unit names what the number counts, never how it is displayed: a consumer formats an amount in its reader's locale, and the standard defines no conversion between units.

**Where a unit comes from.** A unit is stated in two places, and they resolve as [intent hints](./intent-hints.md#precedence-and-inheritance) do:

1. **The concept.** A concept whose refinement chain reaches `native.Number` may declare `unit` (see [Concept Blueprint Fields](#concept-blueprint-fields)). A refining concept inherits its base's unit along the chain, the nearer declaration winning.
2. **The site.** A number-valued field or [input slot](#input-slot-declarations) may declare `unit`, which replaces the unit of its concept for that site.

The **effective unit** of a site is the site's own `unit` when it declares one, and otherwise the unit of the concept that types it. A site typed by a field type (`integer`, `number`) has no concept layer, so its effective unit is its own or none.

```toml
[concept.Amount]
description = "An amount of money in euros"
refines     = "Number"
unit        = "EUR"

[concept.Invoice.structure]
total    = { type = "concept", concept_ref = "Amount", description = "The total due", required = true, aggregate = "sum" }
total_us = { type = "concept", concept_ref = "Amount", description = "The total due in dollars", unit = "USD" }
```

`total` is counted in euros, from its concept, and `total_us` in dollars, from its own `unit`. A unit is a fixed fact of the method. An amount whose currency the person chooses at each run is not one number with a unit but a structure holding a value and a currency.

| Declaration | Verdict |
|---|---|
| `budget = { type = "number", description = "Budget", unit = "EUR" }` | accepted |
| `share = { type = "number", description = "Share", unit = "percent", maximum = 100 }` | accepted |
| `budget = { type = "number", description = "Budget", unit = "eur" }` | refused: a currency is three uppercase letters |
| `weight = { type = "number", description = "Weight", unit = "pounds" }` | refused: `pounds` is not a unit identifier |
| `name = { type = "text", description = "Name", unit = "m" }` | refused: `unit` does not apply to a text-valued field |
| `[concept.Amount]` with `refines = "Number"` and `unit = "EUR"` | accepted |
| `[concept.Address]` with a `structure` and `unit = "EUR"` | refused: the concept is not number-valued |

##### Aggregates { #aggregates }

`aggregate` states that the values of a number-valued field combine across the records that hold it: `sum` when they add up to a meaningful total, such as the amounts of an invoice's lines, and `average` when their mean is meaningful, such as the delivery rates of several suppliers. It is a fact about the data, so an API, an export or a result view may each use it.

A consumer presenting several records of a structure together, such as the items of a list shown as a table, MAY present the sum or the average a field declares, computed over the records that carry a value for it and counted in the field's effective unit. A consumer MUST NOT present a total or an average of a field that declares no `aggregate`: whether numbers add up is the method's to say, never a consumer's guess.

| Declaration | Verdict |
|---|---|
| `amount = { type = "number", description = "Amount", unit = "EUR", aggregate = "sum" }` | accepted |
| `rate = { type = "number", description = "Rate", aggregate = "median" }` | refused: `median` is not an aggregate |
| `label = { type = "text", description = "Label", aggregate = "sum" }` | refused: `aggregate` does not apply to a text-valued field |

##### File Formats { #file-formats }

```toml
[concept.SalesWorkbook]
description  = "The quarter's sales figures, as a spreadsheet"
refines      = "Document"
file_formats = ["xlsx", "csv"]

[concept.ClaimForm]
description  = "A claim form filled in by hand, then scanned"
refines      = "Document"
file_formats = ["pdf", "jpeg"]
hints        = { intent = "scan" }
```

`file_formats` lists the formats a file may be. A `SalesWorkbook` is an Excel workbook or a CSV file, and a file in any other format is not a valid `SalesWorkbook`. It is a [constraint](#contract-facts): it states what the value is, so a runtime refuses a file outside the list, a form can offer only those files, and a drawing of the method can show which kind of file goes in or comes out.

**The tokens.** Each format is named by a token, and the standard maps each token to the media types a file in that format carries. The first media type of a row is the one a producer writes in a value's `mime_type`; the others are names in common use for the same format, which a runtime reading a value accepts as that format:

| Token | The file is | Media types |
|---|---|---|
| `pdf` | a PDF document | `application/pdf` |
| `docx` | a Word document | `application/vnd.openxmlformats-officedocument.wordprocessingml.document` |
| `xlsx` | an Excel workbook | `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` |
| `pptx` | a PowerPoint presentation | `application/vnd.openxmlformats-officedocument.presentationml.presentation` |
| `csv` | comma-separated values | `text/csv` |
| `txt` | plain text | `text/plain` |
| `md` | Markdown text | `text/markdown` |
| `html` | an HTML page | `text/html` |
| `png` | a PNG image | `image/png` |
| `jpeg` | a JPEG image | `image/jpeg`, `image/jpg` |
| `webp` | a WebP image | `image/webp` |
| `gif` | a GIF image | `image/gif` |
| `svg` | an SVG drawing | `image/svg+xml` |
| `mp3` | an MP3 recording | `audio/mpeg`, `audio/mp3` |
| `wav` | a WAV recording | `audio/wav`, `audio/x-wav`, `audio/wave`, `audio/vnd.wave` |
| `m4a` | an MPEG-4 audio recording | `audio/mp4`, `audio/x-m4a`, `audio/m4a` |
| `ogg` | an Ogg audio recording, whatever its codec, such as Opus or Vorbis | `audio/ogg`, `application/ogg` |

A media type is compared by its type and subtype, ignoring letter case and any parameter, so `Application/PDF` and `text/csv; charset=utf-8` are a `pdf` and a `csv`. The tokens are compared exactly, and nothing else is a format token. A token names a file format, a container, never a codec: an Ogg file is an `ogg` whether it holds Opus or Vorbis, and `audio/opus` and `audio/vorbis`, which name codecs as they travel in a stream rather than a file, name no format. `application/ogg` names an Ogg file of any content, but `ogg` is an audio format, which only an audio-valued site takes, so it is read there as an Ogg recording.

**Which tokens a site takes.** The first eight tokens are document formats, the next five image formats and the last four audio formats. An image-valued site takes image formats only, and an audio-valued site audio formats only. A document-valued site takes document formats and image formats, since a document often arrives as a picture of its pages, a scan or a photo of a form, as `ClaimForm` does. A site is image-valued, document-valued or audio-valued by the native its concept's refinement chain reaches.

**Validation rules for `file_formats`:**

- `file_formats` MAY be declared on a concept whose refinement chain reaches `native.Document`, `native.Image` or `native.Audio`, on a file-valued structure field, and on a file-valued [input slot](#input-slot-declarations). On any other site it MUST be rejected, and SHOULD be reported as `method.contract_fact_invalid` with the reason `inapplicable`. A `list` field belongs to no value class, so a list of files states its formats on its item's concept.
- `file_formats` MUST be a non-empty array of strings, each a token of the table above, no token appearing twice. Any other value is refused with the reason `malformed`.
- Each token MUST be one the site takes, as above, or it is refused with the reason `inapplicable`: `pdf` on an image-valued site, `png` on an audio-valued site.
- On a plural slot (`[]` or `[N]`), `file_formats` applies to each item.
- A list MAY only narrow the list it replaces: every token of a refining concept's own `file_formats` MUST be in the effective file formats of the concept it refines, and every token of a field's or an input slot's own `file_formats` in the effective file formats of the concept that types the site, when that concept has any. A list holding another token is refused, and SHOULD be reported as `method.contract_fact_invalid` with the reason `contradictory`.

**Where the formats come from.** They are stated in two places, and they resolve as a [unit](#units) does:

1. **The concept.** A file-valued concept may declare `file_formats`, and a refining concept inherits its base's list along the chain, the nearer declaration winning.
2. **The site.** A file-valued field or input slot may declare `file_formats`, which replaces the list of its concept for that site. The two lists are not merged: the site's own list is the whole answer.

The **effective file formats** of a site are the site's own `file_formats` when it declares them, and otherwise those of the concept that types it. A site with no effective file formats takes a file in any format, as before the key existed.

**A list only narrows.** Unlike a [unit](#units), which describes a number and which a site may restate, `file_formats` is a constraint on what a value of the concept is: a file outside a `SalesWorkbook`'s formats is not a `SalesWorkbook`. So a list may narrow the one it replaces, never widen it. A concept that refines a PDF-only concept and declares `["docx"]` would make a Word document a valid value of the refinement but not of its base, and a refinement is [usable wherever its base is expected](#concept-refinement). A slot that widens its concept's list would let through the input gate a value that is no valid instance of its concept, which would then fail at the next site holding that concept, in the middle of the run. A narrower list is always safe: every value it takes is a valid value of the concept. To take formats a concept excludes, type the site with a concept that allows them.

**How a file is checked.** A file is in a format when its media type is one of that format's media types. `application/octet-stream`, which says only that a file is bytes, names no format, and is no usable media type. Which media type decides follows one precedence, whenever the runtime reads the file:

1. **The media type learned when the file's bytes are read is authoritative**: the `Content-Type` an HTTP(S) address answers with, or the media type the read otherwise reports, such as a data URL's, when it is usable; failing that, for a runtime that identifies a file's type from its bytes, what it finds in them.
2. **The value's declared `mime_type` is provisional**: it decides only when the read gives no usable media type.
3. **A file for which neither gives a usable media type is of unknown type**, and is in none of the formats.

A runtime checks the deciding media type against the site's effective file formats when it first reads the file's bytes. A runtime that reads them at the input gate checks there, and refuses a file in none of the formats before the run starts; one that reads them only when a step does, such as a value given by an address it fetches then, checks them then, and a file in none of the formats fails that step. Both SHOULD be reported as `input.invalid`, whose `field` is the file's path, as stated below. A runtime that has not read a value's bytes MUST NOT refuse it on its declared `mime_type` alone, a value declaring no media type or `application/octet-stream` included. So the verdict on a value never depends on when the runtime reads it: a value declaring `application/pdf` whose address answers with `text/html` is an `html` file to every runtime, and only the moment a refusal comes differs, before the run or at the step that reads the file. A site with no effective file formats checks nothing, and a file of unknown type is valid there.

A file a step produces is checked against its output's effective file formats when the step's output is validated, under the same precedence, and one in none of them, or of a type still unknown, fails the step as `pipe.output_invalid`, whose `fields` name the file's path.

**The file's path.** A problem names a failing file by the dotted path from the value it checked to the file's `mime_type`: `mime_type` when the input or the output is the file itself, a plural one's items included, and otherwise the path of the field that holds the file followed by `mime_type`, such as `contract.mime_type` for the file in a `SupplierReview`'s `contract` field. A list adds no segment for an item's position.

`file_formats` has no JSON Schema keyword, since a value may carry no `mime_type` and a media type is compared ignoring case and parameters, so it does not project into a slot's [JSON Schema](./pipe-io-contracts.md#the-input-schema); a consumer reads it from the [form descriptors](./input-form-descriptor.md#contract-facts-on-a-descriptor).

**Formats and the `webpage` intent.** A document-valued site may carry the [intent](./intent-hints.md#the-intent-vocabulary) `webpage`, which says the value is a page on the web given by its address. The two are separate facts: `file_formats` says which files the value may be, and the intent, a hint, says how a person is likely to provide it. A value given by address is checked against the effective file formats on the media type its fetch returns, under the [precedence above](#file-formats), whatever `mime_type` it declares and whether or not its site carries the intent, since no verdict depends on a hint. So `file_formats = ["html", "pdf"]` beside `hints = { intent = "webpage" }` accepts the address of a web page or of a PDF and refuses one that answers with a Word document, and a `webpage` site that accepts every page lists `html` or declares no `file_formats`.

**Steps that name their file's format.** Some operators state the format of the file they write: PipeImgGen's [`output_format`](#operator-pipeimggen) (`png`, `jpeg` or `webp`), PipeSpeechGen's [`output_format`](#operator-pipespeechgen) (`mp3`, `wav` or `ogg_opus`), and, on an implementation that provides it, `PipeDocGen`, an operator this version of the standard does not define, whose blueprint the published MTHDS JSON Schema describes: it lays its inputs out as a document in the format its `format` names (`pdf`, `docx`, `xlsx` or `pptx`), and may name in `template_input` the input whose file is the template it fills. Each of these values names the format token of the same name, `ogg_opus` naming `ogg`. Such a step and the sites it writes to or reads its template from MUST agree:

- When the step's output concept has effective file formats, they MUST hold the token the step names.
- When a `PipeDocGen` step names a `template_input`, that input slot's effective file formats, when it has any, MUST hold the token its `format` names.

A step that breaks either rule is rejected, and SHOULD be reported as `method.contract_fact_invalid` with the fact `file_formats`, the reason `contradictory`, and the key path of the step's format key as its `field_path`. A step that names no format, such as a PipeImgGen without `output_format`, and a site that has no effective file formats, are not checked.

| Declaration | Verdict |
|---|---|
| `[concept.SalesWorkbook]` with `refines = "Document"` and `file_formats = ["xlsx", "csv"]` | accepted |
| `[concept.ClaimForm]` with `refines = "Document"` and `file_formats = ["pdf", "jpeg"]` | accepted: a document may be a picture of its pages |
| `[concept.DamagePhoto]` with `refines = "Image"` and `file_formats = ["jpeg", "png", "webp"]` | accepted |
| `[concept.DamagePhoto]` with `refines = "Image"` and `file_formats = ["pdf"]` | refused: `pdf` is not an image format, reason `inapplicable` |
| `[concept.Interview]` with `refines = "Audio"` and `file_formats = ["mp3", "m4a"]` | accepted |
| `[concept.Interview]` with `refines = "Audio"` and `file_formats = ["png"]` | refused: `png` is not an audio format, reason `inapplicable` |
| `[concept.Report]` with `refines = "Document"` and `file_formats = ["doc"]` | refused: `doc` is not a format token, reason `malformed` |
| `[concept.Report]` with `refines = "Document"` and `file_formats = []` | refused: an empty list, reason `malformed` |
| `[concept.Report]` with `refines = "Document"` and `file_formats = ["pdf", "pdf"]` | refused: a token appears twice, reason `malformed` |
| `[concept.Report]` with `refines = "Document"` and `file_formats = "pdf"` | refused: not an array, reason `malformed` |
| `[concept.Amount]` with `refines = "Number"` and `file_formats = ["csv"]` | refused: the concept is not file-valued, reason `inapplicable` |
| `[concept.Address]` with a `structure` and `file_formats = ["pdf"]` | refused: the concept is not file-valued, reason `inapplicable` |
| `attachments = { type = "list", item_type = "concept", item_concept_ref = "Document", description = "Attachments", file_formats = ["pdf"] }` | refused: a `list` field belongs to no value class |
| `cvs = { concept = "Document[]", file_formats = ["pdf", "docx"] }` | accepted, and each CV is a PDF or a Word document |
| `nda = { concept = "legal.Nda", file_formats = ["docx"] }`, where `legal.Nda` refines `Document` and declares `["pdf", "docx"]` | accepted, and this slot takes a Word document only |
| `nda = { concept = "legal.Nda", file_formats = ["pdf", "docx"] }`, where `legal.Nda` declares `["pdf"]` | refused: the slot's list widens its concept's, reason `contradictory` |
| `[concept.SignedNda]` with `refines = "legal.Nda"` and `file_formats = ["pdf"]`, where `legal.Nda` declares `["pdf", "docx"]` | accepted, and a `SignedNda` is a PDF only |
| `[concept.SignedNda]` with `refines = "legal.Nda"` and `file_formats = ["docx"]`, where `legal.Nda` declares `["pdf"]` | refused: the refinement's list holds a format its base excludes, reason `contradictory` |
| `[concept.Scan]` with `refines = "Document"` and `file_formats = ["png", "jpeg"]`, `Document` declaring none | accepted: a native declares no file formats, so there is nothing to narrow |
| `notes = { concept = "Text", file_formats = ["txt"] }` | refused: `file_formats` on a text-valued slot, reason `inapplicable` |
| `review = { concept = "SupplierReview", file_formats = ["pdf"] }`, `SupplierReview` being structured | refused: `file_formats` on a slot holding no file, reason `inapplicable` |
| A `PipeDocGen` with `format = "xlsx"` whose output concept declares `["xlsx"]` | accepted |
| A `PipeDocGen` with `format = "pdf"` whose output concept declares `["docx"]` | refused: the output's formats do not hold `pdf`, reason `contradictory` |
| A `PipeDocGen` with `format = "pptx"` and `template_input = "previous_deck"`, the slot's concept declaring `["pptx"]` | accepted |
| A `PipeDocGen` with `format = "pptx"` and `template_input = "previous_deck"`, the slot's concept declaring `["pdf"]` | refused: the template's formats do not hold `pptx`, reason `contradictory` |
| A `PipeDocGen` with `format = "docx"` whose output concept declares no `file_formats` | accepted: nothing to check |
| A PipeSpeechGen with `output_format = "ogg_opus"` whose output concept declares `["ogg"]` | accepted |
| A PipeImgGen with `output_format = "png"` whose output concept declares `["jpeg"]` | refused: the output's formats do not hold `png`, reason `contradictory` |
| A PipeImgGen with no `output_format` whose output concept declares `["jpeg"]` | accepted: the step names no format |

#### Choice Options { #choice-options }

An enumeration field lists its options in `choices`. Each option is written either as a string, which is its value, or as an **option table**, which adds words for the people who read it and how the option reads to them:

```toml
[concept.ClauseReview.structure]
heading = { type = "text", description = "The clause heading", required = true }
verdict = { description = "What to do with the clause", required = true, choices = [
  { value = "accept",    label = "Accept",    tone = "positive" },
  { value = "negotiate", label = "Negotiate", tone = "caution", description = "Acceptable once the wording changes" },
  { value = "refuse",    label = "Refuse",    tone = "negative" },
] }
```

| Key | Type | Required | Description |
|---|---|---|---|
| `value` | string | Yes | The option's value: what a payload holds when this option is chosen. |
| `label` | string | No | The option's name for people, such as `Under watch` for the value `HIGH_RISK`. |
| `description` | string | No | What choosing the option means. |
| `tone` | string | No | How the option reads to a person: `positive`, `caution`, `negative` or `neutral`. |

**Only `value` is validated.** `label`, `description` and `tone` are presentation: a payload holds a value, never a label, and nothing about the three words changes which payloads are valid. A consumer that ignores them stays correct, showing the value as written. A string option `"low"` declares exactly what `{ value = "low" }` declares, and the two forms MAY be mixed in one list.

**`tone` names how an option reads, never a colour.** `positive` reads as favourable to the reader, such as an accepted clause or a matching invoice; `caution` as needing attention; `negative` as unfavourable, such as a refusal or a missing document; `neutral` as neither, such as a supplier tier. Each consumer maps a tone to its own palette or icon. An option without a `tone` reads as `neutral`, and a consumer MUST NOT infer a tone from an option's value or label: the words of an option change with its language, and only the method knows that `HIGH_RISK` is bad and that `Strategic` is neither good nor bad.

**Validation rules for choice options:**

- `choices` MUST hold at least one option. An option is a string or an option table.
- A string option is not refused for its value, since bundles written before option tables could hold any string list: an empty string, or a string option repeating the value of another string option, is accepted, and a validator SHOULD warn about it as `method.choice_option_dubious`, with the reason `empty_value` or `duplicate_value`.
- An option table MUST carry `value`, a non-empty string, and MAY carry `label` and `description`, each a non-empty string, and `tone`, one of `positive`, `caution`, `negative` and `neutral`. Any other key MUST be rejected.
- An option table MUST NOT share its value with another option of its list, whether a string or a table, and no two options of one list carry the same `label`. A duplicate SHOULD be reported as `method.contract_fact_invalid` with the reason `duplicate_option`, and any other fault of an option table with the reason `malformed`.

| Declaration | Verdict |
|---|---|
| `tier = { description = "Tier", choices = ["strategic", "tactical"] }` | accepted |
| `tier = { description = "Tier", choices = [{ value = "strategic", label = "Strategic" }, "tactical"] }` | accepted |
| `tier = { description = "Tier", choices = [{ label = "Strategic" }] }` | refused: an option table carries `value` |
| `tier = { description = "Tier", choices = [{ value = "strategic", tone = "green" }] }` | refused: `green` is not a tone |
| `tier = { description = "Tier", choices = [{ value = "strategic", color = "blue" }] }` | refused: `color` is not a key of an option table |
| `tier = { description = "Tier", choices = ["strategic", "strategic"] }` | accepted, with a `duplicate_value` warning: two string options share a value |
| `tier = { description = "Tier", choices = ["", "tactical"] }` | accepted, with an `empty_value` warning: a string option is empty |
| `tier = { description = "Tier", choices = [{ value = "" }] }` | refused: an option table's value is empty |
| `tier = { description = "Tier", choices = ["strategic", { value = "strategic", label = "Strategic" }] }` | refused: an option table shares its value with another option |
| `tier = { description = "Tier", choices = [{ value = "a", label = "Same" }, { value = "b", label = "Same" }] }` | refused: two options share a label |
| `tier = { description = "Tier", choices = [] }` | refused: no option |

## Native Concepts

Native concepts are built-in types that are always available in every bundle without declaration. They belong to the reserved `native` domain.

| Code | Qualified Reference | Description |
|------|-------------------|-------------|
| `Dynamic` | `native.Dynamic` | A dynamically-typed value. |
| `Text` | `native.Text` | A text string. |
| `Image` | `native.Image` | An image (binary). |
| `Document` | `native.Document` | A document (e.g., PDF, web page). |
| `Audio` | `native.Audio` | An audio recording, or generated speech. |
| `Html` | `native.Html` | HTML content. |
| `TextAndImages` | `native.TextAndImages` | Combined text and image content. |
| `Number` | `native.Number` | A numeric value. |
| `YesNo` | `native.YesNo` | The answer to a yes/no question. |
| `Choice` | `native.Choice` | One option picked out of a declared set. |
| `Rating` | `native.Rating` | A position on an ordered scale of described levels. |
| `Date` | `native.Date` | A calendar date, optionally with a time of day. |
| `Time` | `native.Time` | A time of day, optionally with a UTC offset. |
| `Page` | `native.Page` | A single page extracted from a document. |
| `JSON` | `native.JSON` | A JSON value. |
| `SearchResult` | `native.SearchResult` | A web search result with answer and sources. |
| `Transcript` | `native.Transcript` | The text of a recording, in segments. |
| `TranscriptSegment` | `native.TranscriptSegment` | A stretch of a transcript, with its speaker and times when known. |
| `Anything` | `native.Anything` | Accepts any type. |
| `Composite` | `native.Composite` | A named composition of contents. |

Native concepts MAY be referenced by bare code (`Text`, `Image`) or by qualified reference (`native.Text`, `native.Image`). Bare native concept codes always take priority during resolution.

A bundle MUST NOT declare a concept with the same code as a native concept. A compliant implementation MUST reject such declarations.

Each native concept's exact blueprint form — its fields, their types, and their descriptions — is pinned per standard version in [Native Concept Definitions](./native-concepts.md). Implementations MUST use the pinned definitions verbatim (no reflection over internal runtime types) wherever a native's structural definition is needed, such as [library crate materialization](./library-crate.md#4-expand-native-concepts).

## Pipe Definitions

Pipes are typed transformations. Each pipe has a typed signature: it declares what concepts it accepts as input and what concept it produces as output.

### Common Pipe Fields

Concrete pipe types share these base fields:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | Yes for concrete pipes | The pipe type. Determines which category and additional fields are available. Omitted only for contract-only `PipeSignature` declarations. |
| `description` | string | Yes | Human-readable description of what this pipe does. |
| `inputs` | table | No | Input declarations. Keys are [input names](#input-names) (plain `snake_case`), values are input slot declarations (see [Input slot declarations](#input-slot-declarations)). |
| `output` | string | Yes | The output concept reference with optional multiplicity. |
| `activity` | string | No | What the pipe is doing, in the present tense, for a person watching a run: `"Reading the NDA"`. See [What a Run Shows](#what-a-run-shows). |
| `action` | string | No | The pipe's task, in the imperative, for a person reading the method: `"Read the NDA"`. See [What a Step Does](#what-a-step-does). |
| `hints` | table | No | Optional [intent hints](./intent-hints.md#the-pipe-vocabularies) for the pipe: its `stage`, `task`, `focus` and `stakes`. See [What a Step Does](#what-a-step-does). |

**Pipe codes:**

- Pipe codes are the keys in `[pipe.<pipe_code>]` tables.
- Pipe codes MUST be `snake_case`, matching the pattern `[a-z][a-z0-9_]*`.

**Input names:**
{ #input-names }

- An input name MUST be a plain `snake_case` identifier, matching the pattern `[a-z][a-z0-9_]*`, on every pipe, operator or controller alike. It names one whole value, of the concept its slot declares.
- An input name MUST NOT contain a dot. A key such as `"invoice.total" = "Number"` does not declare a field of `invoice`: a compliant implementation MUST reject it, as it rejects any other name that is not a plain `snake_case` identifier (`InvoiceTotal`, `2nd_total`), and SHOULD report the refusal as `method.identifier_invalid`.
- A pipe that needs one field of a value receives it in one of two ways. Either it declares the root with its whole concept and reads the field through the root in its template (`invoice = "Invoice"`, read as `$invoice.total`, see [Inputs Read Through Templates](#inputs-read-through-templates)), or the calling sequence hands it the field under a plain name with a binding step (`{ from = "invoice.total", result = "total_amount" }`, see [Binding Steps](#binding-steps)) and the pipe declares `total_amount = "Number"`. The message refusing a dotted name SHOULD name both remedies.
- The names under which a step stores a value in working memory, such as a pipe step's `result`, take the same form, so that an input can read whatever a step stores (see [Stored Names](#stored-names)).

**Concept references in inputs and output:**
{ #concept-references-in-inputs-and-output }

Concept references in `inputs` and `output` support an optional multiplicity suffix and, for pipe declarations only, a presence marker:

| Syntax | Meaning |
|--------|---------|
| `ConceptName` | A single instance. |
| `ConceptName[]` | A variable-length list (runtime determines count). |
| `ConceptName[N]` | A fixed-length list of exactly N items (N ≥ 2). |
| `ConceptName[1]` | A single instance — the same slot as `ConceptName`, with the count written out. Not a one-item list. |
| `ConceptName?` | Optional single value. The slot may resolve as a recorded absence. |
| `ConceptName??` | Tolerant single output. The slot may resolve as a recorded absence, and when the pipe fails, the slot resolves as an absence that carries the failure instead of the run failing. Outputs only. |
| `ConceptName!` | Forced single input. If the slot is absent at run time, the run fails loudly. Inputs only. |
| `ConceptName?[]` | A variable-length list whose items may be absent: each absent item keeps its place, with the reason it is missing. See [Lists With Gaps](#lists-with-gaps). |

The **bracketed count** MUST be at least 1: `ConceptName[0]` is invalid, because a fixed count of zero declares a slot that can hold nothing. A count of exactly one is **single throughout the standard** — `ConceptName[1]` is a way of writing `ConceptName`, never a one-element list — so writing the count never wraps a value in an array, and a fixed count reported on any wire is always greater than one. A value declared `ConceptName[1]` is then treated as any single value is, which includes fulfilling an open list that a PipeCondition or a PipeSequence declares as its output (see [A Single Value for a Declared List](#a-single-value-for-a-declared-list)). Every artifact that carries multiplicity states the same rule: the [library crate](./library-crate.md#5-materialize-defaults-and-multiplicity) materializes it, and [pipe I/O contracts](./pipe-io-contracts.md#multiplicity-and-item-count), the [input-form descriptor](./input-form-descriptor.md#structured-multiplicity) and the [output-form descriptor](./output-form-descriptor.md#plurality-is-on-the-descriptor-never-on-the-concept) report it.

Concept references MAY be bare codes (`Text`), domain-qualified (`legal.ContractClause`), or cross-package qualified (`alias->domain.ConceptCode`).

Presence markers have these constraints:

- Markers apply only to pipe `inputs` and `output`, not concept definitions, `refines`, or structure fields.
- A concept reference carries at most one marker, written after the reference. `Concept?!` and `Concept???` are invalid.
- A marker MUST NOT follow the brackets: `Concept[]?`, `Concept[N]?`, `Concept[]!`, `Concept[N]!` and `Concept[]??` are invalid, because a list as a whole is never absent, and is empty when there are no items.
- Before the brackets, the marker speaks of the items, and `Concept?[]` is the only combination allowed. `Concept?[N]`, `Concept![]`, `Concept![N]`, `Concept??[]` and `Concept??[N]` are invalid.
- `Concept?[]` MUST NOT appear on a pipe other than those that [Where `X?[]` may be declared](#where-gaps-may-be-declared) lists.
- `!` MUST NOT appear on `output`. A force marker is an input-side assertion.
- `??` MUST NOT appear on an input. The failure it tolerates is that of the pipe giving the value, so it is written on that pipe's `output`, and the pipe reading the value declares it `?`.

A marker that breaks one of these rules MUST be rejected before any run, and a compliant implementation SHOULD report the refusal as `method.optional_marker_invalid`. The message refusing a `??` SHOULD name the remedy: on an input, write `?` there and `??` on the output of the pipe that gives the value, and beside brackets, write `??` on the output of the pipe that the batch runs, which gives one value per item, and declare the list `X?[]`.

**Tolerating a failure.** A pipe whose `output` is declared `??` turns its own failure into an absence. When the pipe, or a pipe it runs, fails with a problem whose code the [error registry](./error-registry.md#tolerable-codes) declares `tolerable`, and no pipe declared `??` nearer to the failure has tolerated it:
{ #tolerating-a-failure }

- The runtime MUST NOT fail the run. It MUST resolve the pipe's output as an absence of the kind `failed` that carries the problem, as [The Absence Document](./cli-io-contract.md#the-absence-document) defines, and the run goes on as it does after any other absence.
- What the pipe produced before it failed MUST NOT be kept as its output. A controller that fails stops as it does without the marker.
- The runtime makes the retries it would make without the marker, and tolerates the failure only once they are over.

The marker `??` belongs to a single value, so a pipe [asked for several items](#asking-a-pipe-for-another-multiplicity) tolerates no failure in that run, even when its output is declared `??`: the failure goes up as it does from a pipe without the marker.

A failure whose code is not `tolerable`, one whose code the runtime does not find in a registry included, fails the run whatever the outputs declare, and so does a failure met before the first pipe starts, such as an input the request omits. [Tolerating a Failure](../language/optionality.md#tolerating-a-failure) shows the marker in a method.

**Input slot declarations:**
{ #input-slot-declarations }

Each value in `inputs` declares one input slot, in one of two forms. The **string form** is a concept reference with optional multiplicity and presence marker, as specified above. The **expanded form** is a table:

```toml
[pipe.summarize]
type        = "PipeLLM"
description = "Summarize a contract, following optional steering instructions"
output      = "Summary"

[pipe.summarize.inputs]
contract     = "legal.Contract"
instructions = { concept = "Text?", hints = { intent = "prose" } }
```

The expanded form also carries what a slot means in this pipe: a description of the slot's use; on a slot holding a plain value, the same [contract facts](#contract-facts) and [choice options](#choice-options) a structure field takes; and on a slot holding a file, the [file formats](#file-formats) it takes:

```toml
[pipe.review_supplier]
type        = "PipeLLM"
description = "Review a supplier against its framework agreement"
output      = "SupplierReview"
prompt      = "Review the supplier of @contract, tier $tier, budget $budget, against its invoices @invoices. @?notes"

[pipe.review_supplier.inputs]
contract = { concept = "legal.Contract", description = "The supplier's signed framework agreement" }
tier     = { concept = "Text", description = "The supplier's tier", choices = [
  { value = "strategic", label = "Strategic", description = "Hard to replace, reviewed yearly" },
  { value = "tactical",  label = "Tactical" },
] }
budget   = { concept = "Number", description = "Budget for the year", minimum = 0, unit = "EUR" }
notes    = { concept = "Text?", description = "Anything the reviewer should know", max_length = 2000, hints = { role = "guidance", intent = "prose" } }
invoices = { concept = "Document[]", description = "The supplier's invoices for the year", file_formats = ["pdf"] }
```

Rules for the expanded form:

- `concept` (string) is required and carries exactly the same grammar as the string form — a concept reference with optional multiplicity and optional presence marker. `x = "S"` and `x = { concept = "S" }` are equivalent.
- `hints` (table) is optional and attaches [intent hints](./intent-hints.md) to the slot.
- `description` (string) is optional and says what the slot is for in this pipe, which the concept's own description cannot say: a concept describes a contract in general, the slot describes *this* contract, the supplier's signed framework agreement. It is allowed on every slot, whatever its concept, and MUST NOT be empty. A consumer presenting the slot shows it in place of the concept's description.
- The [contract facts](#contract-fact-keys) other than `file_formats`, and `choices`, are optional, and allowed only on a slot holding a plain value: a slot whose concept is text-valued, number-valued, date-valued or time-valued, as [Value Classes](#value-classes) defines them. Each key applies to the classes the [key table](#contract-fact-keys) gives it, and follows the validation rules a field's does. `choices` is allowed on a text-valued slot only, and carries [choice options](#choice-options) whose values the slot's text must be one of; on a number-, date- or time-valued slot it MUST be rejected, and SHOULD be reported as `method.contract_fact_invalid` with the reason `inapplicable`. Beside `choices`, a slot MUST NOT set `min_length`, `max_length`, `pattern`, `format` or `examples`, as an enumeration field takes none of them, and one that does is rejected as `method.contract_fact_invalid` with the reason `inapplicable`. `aggregate` is never allowed on a slot.
- On a slot that holds no plain value — a file-valued slot, a structured concept, `native.YesNo`, or any other — a contract fact other than `file_formats`, or `choices`, MUST be rejected, and SHOULD be reported as `method.contract_fact_invalid` with the reason `not_value_slot`. The fields of a structure carry such facts themselves, and a concept stays the place for a constraint reused across pipes.
- `file_formats` is optional, and allowed only on a file-valued slot: a slot whose concept is `native.Document`, `native.Image` or `native.Audio`, or a concept whose refinement chain reaches one of them. It follows the [rules of file formats](#file-formats) and replaces its concept's list for that slot, which it may only narrow. On any other slot it MUST be rejected, and SHOULD be reported as `method.contract_fact_invalid` with the reason `inapplicable`.
- On a plural slot (`[]` or `[N]`) the contract facts and `choices` apply to each item, as [intent hints](./intent-hints.md#the-intent-vocabulary) do.
- A slot's facts constrain the value its concept carries: the text of a `Text`, inline or [stored](./native-concepts.md#stored-values), the number of a `Number`, the date of a `Date`. A slot's `unit` replaces the unit of its concept for that slot (see [Units](#units)).
- No other keys are defined in this version of the standard. An unknown key in an input slot table MUST be rejected.
- The expanded form applies to `inputs` only. `output` is always a string.

| Declaration | Verdict |
|---|---|
| `contract = { concept = "legal.Contract", description = "The signed agreement" }` | accepted |
| `budget = { concept = "Number", minimum = 0, unit = "EUR" }` | accepted |
| `names = { concept = "Text[]", max_length = 80 }` | accepted, and each name holds at most 80 characters |
| `tier = { concept = "Text", choices = ["strategic", "tactical"] }` | accepted |
| `contract = { concept = "legal.Contract", max_length = 80 }` | refused: a contract fact on a slot holding no plain value |
| `contract = { concept = "Document", file_formats = ["pdf", "docx"] }` | accepted |
| `photos = { concept = "Image[]", file_formats = ["jpeg", "png"] }` | accepted, and each photo is a JPEG or a PNG image |
| `budget = { concept = "Number", file_formats = ["csv"] }` | refused: `file_formats` on a number-valued slot, reason `inapplicable` |
| `review = { concept = "SupplierReview", examples = ["x"] }` | refused: a contract fact on a structured concept's slot |
| `count = { concept = "Number", choices = ["1", "2"] }` | refused: `choices` on a number-valued slot, reason `inapplicable` |
| `tier = { concept = "Text", choices = ["strategic", "tactical"], max_length = 20 }` | refused: a length beside `choices` |
| `budget = { concept = "Number", aggregate = "sum" }` | refused: `aggregate` on a slot |
| `notes = { concept = "Text", description = "" }` | refused: an empty description |
| `notes = { concept = "Text", placeholder = "Type here" }` | refused: `placeholder` is not a key of an input slot |

**Example:**

```toml
[pipe.analyze_contract]
type        = "PipeLLM"
description = "Analyze a legal contract and extract key clauses"
output      = "ContractClause[5]"

[pipe.analyze_contract.inputs]
contract_text = "Text"
```

### Pipe Types

MTHDS defines pipe types in two categories:

**Operators** — pipes that perform a single transformation:

| Type | Value | Description |
|------|-------|-------------|
| PipeLLM | `"PipeLLM"` | Generates output using a large language model. |
| PipeStructure | `"PipeStructure"` | Turns text into a structured concept using a large language model, or reads a spreadsheet's rows into a list of structured concepts without one. |
| PipeFunc | `"PipeFunc"` | Calls a Python function of the method's tree. |
| PipeImgGen | `"PipeImgGen"` | Generates images using an image generation model. |
| PipeExtract | `"PipeExtract"` | Extracts structured content from documents. |
| PipeSearch | `"PipeSearch"` | Searches the web and returns structured results. |
| PipeJudge | `"PipeJudge"` | Asks a judging model one or several closed questions about the evidence its prompt presents, and returns a verdict for each. |
| PipeTranscribe | `"PipeTranscribe"` | Turns a recording into text using a transcription model. |
| PipeSpeechGen | `"PipeSpeechGen"` | Turns a text into spoken audio using a speech generation model. |
| PipeCompose | `"PipeCompose"` | Composes output from templates or constructs. |

**Controllers** — pipes that orchestrate other pipes:

| Type | Value | Description |
|------|-------|-------------|
| PipeSequence | `"PipeSequence"` | Executes a series of pipes in order. |
| PipeParallel | `"PipeParallel"` | Executes pipes concurrently. |
| PipeCondition | `"PipeCondition"` | Routes execution based on a condition. |
| PipeBatch | `"PipeBatch"` | Maps a pipe over each item in a list. |

### Contract-Only Pipe Signatures

A `[pipe.<pipe_code>]` section with no `type` is a `PipeSignature` when it contains only contract fields:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `description` | string | Yes | Human-readable description of the intended pipe. |
| `inputs` | table | No | Input declarations, in either [input slot form](#input-slot-declarations) — the string form, or the expanded form with its `description`, `hints`, contract facts and `choices`. |
| `output` | string | Yes | Output concept reference. Multiplicity, `?`, `??` and `X?[]` are supported. |
| `signature_for` | string | No | Optional hint naming the concrete pipe type expected later, such as `"PipeLLM"`. |

`PipeSignature` is not a pipe type value. Authors MUST NOT write `type = "PipeSignature"`. A typeless pipe section that contains implementation fields such as `prompt`, `steps`, `branches`, or `model` is invalid because concrete implementations must declare their `type`.

**Example:**

```toml
[pipe.summarize_doc]
description   = "Summarize a source document"
inputs        = { document = "Document" }
output        = "Text"
signature_for = "PipeLLM"
```

### Inputs Read Through Templates

PipeLLM, PipeImgGen, PipeSearch, PipeJudge, PipeSpeechGen and PipeCompose read their inputs through templates, and the validation rules of each operator name the fields that do the reading. For these operators the input rule runs in both directions: every variable those fields reference MUST correspond to a declared input, apart from the names the operator's own rules exclude, and every declared input MUST be read by at least one of them. A declared input that no such field reads is rejected. On an operator whose output is file-valued, [`output_filename`](#naming-produced-files) is one of those fields.

A template variable is a dotted path whose first segment, its root, names an input, and whose following segments, if any, name fields reached through that input's concept. A variable corresponds to the declared input its root names, and reads that input. The match is made by the root alone and is the same on every operator, a PipeJudge's questions and a PipeCompose construct's `from` paths included, with no per-operator exception:

- `$deal.customer_name` reads the input `deal`.
- `@page.page_view` and `{{ page.page_view.url }}` read the input `page`, declared with its whole concept (`page = "Page"`). The field is reached through the root in the template and is never declared as an input of its own, since an [input name](#input-names) is a plain name.
- An optional (`?`) input is not exempt. A conditional reference such as `@?note` or `{% if note %}…{% endif %}` reads it.

A variable's value and its concept are what its path reaches through the root's declared concept. Each segment after the root names a field of the concept reached so far, found in that concept's `structure`, or, for a native concept, in its [pinned definition](./native-concepts.md). An operator that handles a value according to its concept MUST handle a variable according to the concept its path reaches, never the root's concept: PipeLLM's attachment of images and documents to the model call, PipeImgGen's injection of reference images, and PipeJudge's presentation of images and documents with its evidence apply to the reached concept, whether the path reaches a single value or a list. With `page = "Page"`, `@page.page_view` reaches the `page_view` field of the pinned `Page` definition, an `Image`, so PipeLLM attaches it as an image, PipeImgGen injects it as a reference image, and a PipeJudge's `prompt` presents it as an image.

**No model listens to audio through a template.** A variable whose path reaches an `Audio`, a single value or a list, MUST NOT be read by a template of PipeLLM, PipeImgGen, PipeSearch, PipeJudge or PipeSpeechGen, since none of them presents audio to its model in this version of the standard. A bundle in which one does is rejected, and the refusal SHOULD be reported as `method.schema_violation`, its `field_path` the key path of the template field and its `finding` naming the variable and pointing to [PipeTranscribe](#operator-pipetranscribe), which turns a recording into text that these operators read. It is not `method.input_concept_mismatch`: the root input's concept and multiplicity may be ones the pipe accepts, as `Meeting` is when `$meeting.recording` is the variable, and what is refused is the path. A field of an `Audio` that holds text, such as `$recording.title`, is not audio and is read as text.
{ #no-model-listens-to-audio }

### A Single Value for a Declared List

A PipeCondition and a PipeSequence run other pipes, and their result is what one of those pipes gives: the pipe of the outcome that ran, or the sequence's last step, which may also be a [binding step](#binding-steps). **When a PipeCondition or a PipeSequence declares its `output` as an open list, `X[]`, a pipe or a last step that gives one `X` fulfils it, and the result of the controller is then a list of one item.** The rule concerns multiplicity alone: the concepts are held to the same rules as when both sides are single.

```toml
[pipe.select_pages]
type                = "PipeCondition"
description         = "Select the pages of a contract to read"
inputs              = { contract = "Document", cover_page = "Page", scope = "Text" }
output              = "Page[]"
expression_template = "{{ scope }}"
default_outcome     = "fail"

[pipe.select_pages.outcomes]
whole = "extract_pages"
cover = "keep_cover_page"
```

When `extract_pages` declares `Page[]` and `keep_cover_page` declares `Page`, the condition is accepted. A run taking the `whole` outcome gives the list `extract_pages` returned, and one taking the `cover` outcome gives a list holding the cover page.

**The result is a real list.** When a single value fulfils a declared open list, a compliant runtime MUST deliver a list holding that value as its one item to everything that reads the controller's result: the output of the run when the controller is the main pipe, and otherwise the value stored under the `result` name of the step or branch that runs the controller, which a later step, a batch, a template or a PipeFunc then reads. The single value is never found in the place of the list. Inside a sequence, the last step still stores its own single value under its own `result`.

**Which single values fulfil a list.** The rule has these limits, and a controller that oversteps one is rejected before any run. A compliant implementation SHOULD report the refusal as `method.output_multiplicity_mismatch`, whose `pipe` is the controller.

- Only an open list takes a single value. A controller declaring a fixed count of 2 or more, `X[N]`, refuses one. `X[1]` is a single value here as everywhere in the standard: it fulfils an open list as `X` does, and a controller declaring `X[1]` gives a single value, never a list.
- A list never becomes a single value. A controller declaring a single output refuses a list, except a PipeCondition declaring a single `Anything` or `Dynamic`, which gives the list unchanged.
- A single `Anything` or `Dynamic` does not fulfil a list, not even `Anything[]` or `Dynamic[]`. A pipe declaring one may return a list, which nothing knows before the run.
- A single value that may be absent does not fulfil a list, whether the output carries `?` or `??`, the pipe may be skipped because a value it reads may be absent, or a binding step's path may reach nothing. An absent single value is never turned into an empty list. A pipe or a last step that gives an open list, `X[]`, is not concerned: when it is skipped, its output is an empty list, never an absence (see [Optionality](../language/optionality.md#runtime-behavior)), so it fulfils the declared list.

| The condition or the sequence declares | The pipe or the last step gives | Verdict |
|---|---|---|
| `Page[]` | `Page` or `Page[1]` | accepted, and the result is a list of one page |
| `Page[]` | `Page[]` or `Page[3]` | accepted, and the result is the list as given |
| `Page[]` | `Page[]`, from a pipe that may be skipped | accepted, and the result is an empty list when the pipe is skipped |
| `Page[]` | `Page?` or `Page??` | refused: an absence is not an empty list |
| `Anything[]` | `Anything` or `Dynamic` | refused: the value may itself be a list |
| `Page[3]` | `Page` | refused: only an open list takes a single value |
| `Page` | `Page[]` or `Page[3]` | refused: a list never becomes a single value |

**Wrapping follows the declarations.** The value is wrapped into a list when the controller is declared as an open list and what gives the value is declared as single. The `nb_output` or `multiple_output` of a last step counts as part of the declaration of the pipe the step runs. A last step asking for several items, with `nb_output = 3` or `multiple_output = true`, gives a list, which MUST NOT be wrapped again, and one asking for a single item, with `nb_output = 1` or `multiple_output = false`, gives a single value, which is wrapped. A last step carrying `batch_over` gives an open list, so nothing is wrapped. A value that contradicts its declaration never changes this. A pipe declared as single that returns a list no step asked it for breaks its own declaration: the runtime MUST NOT wrap that list into a list of lists, and SHOULD report the failure as `pipe.output_multiplicity`, located at the pipe that returned it, with `declared` as `single` and `produced` as `list`. In the same way, a single value returned by a pipe that is declared as a list, or that the last step asks for several items, MUST NOT be wrapped.

**A step may ask its pipe for another multiplicity.** The `nb_output` or `multiple_output` of a step or a branch that does not batch replaces, for that run, the multiplicity its pipe declares, whatever the type of the pipe: `nb_output = 3` asks for a count, `multiple_output = true` for a list of any length, and `nb_output = 1` or `multiple_output = false` for a single item. What the pipe gives MUST answer the request in being a list or a single value, or the run fails:
{ #asking-a-pipe-for-another-multiplicity }

- A single value that comes back where several items are asked for, by a count or with `multiple_output = true`, fails the run, and a compliant implementation SHOULD report the failure as `pipe.output_multiplicity`, with `declared` as `list` and `produced` as `single`.
- A list that comes back where a single item is asked for fails the run too, and SHOULD be reported under the same code, with `declared` as `single` and `produced` as `list`. A pipe declaring a single `Anything` or `Dynamic` is not compared when it is asked for a single item, since its one value may itself be a list. When a PipeCondition declaring one is asked for a single item, the exemption holds through the controllers below it: an outcome that is itself a PipeSequence or a PipeCondition giving a list does not fail for that request. The request is still passed on, and a step below that makes a request of its own is compared as usual.
- The comparison tells a list from a single value and nothing more: this rule says nothing of the number of items in a list. An absent result is not compared.
- A pipe asked for several items, by a step or by a request a controller passes on, is asked for a list, and `??` belongs to a single value. It therefore [tolerates no failure](#tolerating-a-failure) in that run. Asked for a single item, it keeps the marker.

The same rules hold when the pipe the step runs is a PipeCondition or a PipeSequence, whose result is compared with the request once the controller has wrapped what it has to:

- The controller passes the request on to the pipe that gives its result, except a `multiple_output = true` asked of a controller that already declares an open list. A PipeCondition passes it to the outcome's pipe, and a PipeSequence to its last step alone, never to the steps before it. A last step that binds, that batches or that carries an `nb_output` or a `multiple_output` of its own does not take the request. A list given in answer is the controller's result as it is, even when the pipe giving it declares a single output, and MUST NOT be wrapped again.
- Asked for a single item, a controller declaring `Page[]` is single for that run and wraps nothing. When the step asking is the last one of a sequence that declares `Page[]`, the calling sequence wraps the value itself.
- Asked for a list with `multiple_output = true`, a controller that already declares an open list, such as `Page[]`, is asked for nothing new: it does not pass the request on, and it wraps a single value by the declarations alone. Its result is still compared with the request, so a single value given by a pipe that declares a list, which is never wrapped, fails the run. A controller declaring a single `Page` passes the request on and wraps nothing, so a single value fails the run.
- Asked for a count, such as `nb_output = 3`, a controller passes the request on and wraps nothing: a single value fails the run even when the controller declares `Page[]`, since a list of one item is not the count asked for.

The failure is located at the pipe that gave the result, or at the controller itself when its last step binds, batches or carries a request of its own.

**The rule covers no other place.** It applies to the declared output of a PipeCondition and of a PipeSequence. The inputs a step or a branch reads, the list a `batch_over` names and the inputs of a method are not covered: where one of them expects a list, this rule does not make a single value acceptable. A method that has to hand a single value to a pipe reading a list first runs a PipeSequence of one step that declares the open list, such as a sequence declaring `Page[]` whose step is `{ from = "page", result = "kept_page" }`.

### Lists With Gaps

A batch runs one pipe per item, and an item may end without a result: its pipe had nothing to give, was skipped, or failed. The list then has a **gap** in that item's place, and the reason with it. A declaration `X?[]` says that a list may have gaps:

```toml
[pipe.make_visual]
type        = "PipeImgGen"
description = "Make the visual of one product"
inputs      = { product = "Product" }
output      = "Image??"
prompt      = "A studio photograph of $product"

[pipe.make_catalogue]
type        = "PipeSequence"
description = "Make one visual per product"
inputs      = { products = "Product[]" }
output      = "Image?[]"
steps = [
    { pipe = "make_visual", batch_over = "products", batch_as = "product", result = "visuals" },
]
```

When the provider refuses the third product, the catalogue holds an image for every other product and a gap in third place, which says why the image is missing.

- A **gap** is the absence of one item, in the item's place in the list. On the wire it is an [absence document](./cli-io-contract.md#a-gap-in-a-list).
- A gap is **due to a failure** when the first absence of its [chain](./cli-io-contract.md#the-absence-document) is of the kind `failed`. Every other gap is an **ordinary gap**: it says that there was nothing to give.
- A list with gaps is a list like any other, and it is never absent as a whole. In every rule of the standard that compares multiplicities, `X?[]` is an open list. A single value that may be absent does not [fulfil](#a-single-value-for-a-declared-list) `X?[]`, any more than it fulfils `X[]`.

**What a reader receives.** The list stored in the run's memory keeps its gaps. What a pipe reads of it depends on the input it declares:
{ #what-a-reader-of-gaps-receives }

- **`X[]`: the items that exist.** The runtime MUST leave every gap out of the list the pipe reads, whatever its reason. The stored list does not change, so the pipes that run later still find its gaps. When the pipe is a controller, the pipes it runs read the list without gaps too. A list holding nothing but gaps is read as an empty list, and the pipe runs.
- **`X?[]`: the list with its gaps.** A template reads it as [Lists With Gaps in Templates](../language/optionality.md#lists-with-gaps-in-templates) defines. A [PipeFunc](#operator-pipefunc) receives a gap in its place, in a form the function can tell from a value and whose reason it can read. A controller hands the list on to the pipes it runs.
- **One item, in a batch.** The run of a gap reads an absent value (see [Batching a List With Gaps](#batching-a-list-with-gaps)).
- **A single `Anything` or `Dynamic`,** where one takes a list, takes it unchanged, gaps included.

A [binding step](#binding-steps) follows the same split. A bare name binds the list with its gaps, and a path that goes on past the list, such as `visuals.caption`, leaves them out, as it leaves out an item whose field holds nothing.

**Where gaps are left out.** Where a list is given as `X[]`, whoever receives it can no longer see that an item is missing. When a list leaves a pipe whose output is declared `X[]`, or feeds a field of the structure a [PipeParallel](#controller-pipeparallel) assembles:
{ #where-gaps-are-left-out }

- A compliant runtime MUST leave the ordinary gaps out.
- When a gap is due to a failure, the runtime MUST NOT leave it out: the pipe fails with the problem of the first such gap, in the order of the list. It does so whichever step of the run tolerated the failure. A gap that came in with the run's inputs is never due to a failure, since the runtime [records it](./cli-io-contract.md#a-gap-in-a-list) as an item the caller left out. An output declared `??` further up tolerates this failure as it does any other.

**Which lists may have gaps.** Validation reads the declarations alone, and never what a run would give. It tells apart a list that has no gaps, one that may have ordinary gaps, and one that **may hold failed items**. For a batch over a pipe that gives one value, the first row that applies decides:
{ #which-lists-may-have-gaps }

| The list | Is taken as |
|---|---|
| An input or a pipe's output declared `X?[]` | may hold failed items, since the declaration does not say why an item is missing |
| A batch over a pipe declaring one value, `X??` | may hold failed items |
| A batch over a list that may hold failed items, when the batched pipe reads its item through a plain input | may hold failed items, since each such item is skipped and its gap keeps the reason |
| A batch over a pipe declaring one value, `X?`, or one that may be skipped because a value it reads through a plain input, its item included, may be absent | may have ordinary gaps |
| A batch over any other pipe declaring one value | has no gaps |
| A batch over a pipe declaring a list | as that pipe's output: may hold failed items for `X?[]`, no gaps otherwise |
| A binding step whose path is a bare name | as the list it binds |
| A branch's list that a PipeParallel stores with `add_each_output` | as that list |
| Any other list | has no gaps |

A step that asks a pipe declared `X?[]` for several items, with `nb_output` or `multiple_output`, changes nothing here: the list may hold failed items. A step that asks it for a single item gets no list, so this table does not apply.

**A list that may hold failed items is declared `X?[]` where it leaves a pipe.** This is the rule a single value that may be absent already follows, and it holds in these places. A bundle that breaks it is rejected before any run, and a compliant implementation SHOULD report the refusal as `method.optional_unhandled`, with the site the table gives:
{ #declaring-a-list-that-may-hold-failed-items }

| Where the list goes | It must be declared | Site |
|---|---|---|
| The output of a PipeSequence whose last step gives it | `X?[]` | `sequence_step` |
| The output of a PipeBatch whose result it is | `X?[]` | `batch_result` |
| The output of a PipeCondition that can run a pipe declaring `X?[]` | `X?[]`, or a single `Anything` or `Dynamic` | `condition` |
| A field of the structure a PipeParallel assembles | refused, since a field cannot hold a gap | `parallel_branch` |

A list that may have ordinary gaps, or that has none, MAY be given as `X[]` or as `X?[]`. As `X[]` it loses its gaps, so a batch that keeps some items and passes over others gives the items it kept.

**Where `X?[]` may be declared.** A pipe MUST NOT declare `X?[]` where nothing would come of it:
{ #where-gaps-may-be-declared }

- **As an output,** `X?[]` MAY be declared by a PipeSequence, a PipeBatch, a PipeCondition and a [contract-only pipe signature](#contract-only-pipe-signatures). An operator gives its whole list from one run, so a failure leaves no item to keep: to keep what succeeded, run in a batch an operator that gives one value and declares it `X??`.
- **As an input,** `X?[]` MAY be declared by PipeLLM, PipeImgGen, PipeSearch, PipeJudge, PipeSpeechGen, PipeCompose, PipeFunc, every controller and a contract-only pipe signature.

A declaration of `X?[]` on any other pipe is rejected before any run, and a compliant implementation SHOULD report the refusal as `method.optional_marker_invalid`. On an input, the message SHOULD say to declare `X[]`, under which the pipe reads the items that exist.

### What a Run Shows

```toml
[pipe.review_nda]
type        = "PipeSequence"
description = "Review an NDA clause by clause against the company playbook"
activity    = "Reviewing the NDA"
inputs      = { nda = "legal.Nda", playbook = "legal.Playbook" }
output      = "legal.NdaReview"
steps = [
    { pipe = "read_nda", result = "pages" },
    { pipe = "judge_clauses", result = "reviews" },
    { pipe = "assemble_review", result = "review" },
]

[pipe.read_nda]
type        = "PipeExtract"
description = "Turn the NDA's PDF into clean text, page by page"
activity    = "Reading the NDA"
inputs      = { nda = "legal.Nda" }
output      = "Page[]"
```

A person following a run sees its steps. A pipe's `description` is written for the people who build methods; its optional `activity` is written for the person waiting on a run, in the present tense, saying what the step is doing: `Reading the NDA`, `Checking each clause against your playbook`. A consumer presenting a running step shows its `activity`, its [`action`](#what-a-step-does) when it has none, and its `description` when it has neither.

**Validation rules for `activity`:**

- `activity` MAY be set on any concrete pipe. A [contract-only signature](#contract-only-pipe-signatures) does not carry it: the pipe that implements the signature does.
- `activity` MUST be a non-empty string holding no line break. It is plain text, not a template: `$`, `@` and `{{` mean nothing in it. It SHOULD be a short phrase in the present tense, with no final full stop.

**Which steps a run shows.** Some pipes do work a person is waiting for, and others only move data from one shape to another. The pipe type decides which, by this table, except that a plumbing pipe asking for emphasis is shown, as the paragraph after it says:

| Pipe | In a view of a run |
|---|---|
| PipeLLM, PipeStructure, PipeImgGen, PipeExtract, PipeSearch, PipeJudge, PipeTranscribe, PipeSpeechGen | **A step.** Each calls a model, reads a file, extracts or searches. |
| PipeFunc whose output is [file-valued](#naming-produced-files) | **A step.** It produces a file. |
| PipeDocGen, on an implementation that provides it (see [File Formats](#file-formats)) | **A step.** It lays a document out as a file. |
| PipeFunc whose output is not file-valued | **Plumbing.** |
| PipeCompose | **Plumbing.** It only reshapes data already in working memory. |
| A [binding step](#binding-steps) of a sequence | **Plumbing.** |
| PipeSequence, PipeParallel | **A group.** It shows the steps it runs, and its `activity`, when it has one, may title them. |
| PipeBatch | **A group.** It shows its branch pipe once, with how many items are done, and its `activity`, when it has one, words the whole. |
| PipeCondition | **A group.** It shows the outcome it took, by the outcome's [label](#outcome-labels) when it has one, then what that outcome runs. |

**A plumbing step that asks for emphasis is shown.** A plumbing pipe whose own [hints](./intent-hints.md#the-pipe-vocabularies) state `focus = "key"` or `stakes = "high"` is shown in a run as a step: its author has said that a person should look at it, and a view of a run that hid it would leave that out. Only those two hints do it, and only when the pipe states them: a derived [default reading](./default-readings.md) never does, and neither does an `activity`.

A consumer presenting a run SHOULD NOT present any other plumbing step. An `activity` on a plumbing pipe whose hints ask for no emphasis is never displayed, and a validator MAY warn about it. The rule is presentation, and it never changes how a pipe runs, what a run produces or any verdict.

**A run and a drawing of the method may treat one step differently.** Plumbing answers whether a person following a run waits on the step. A drawing of the method asks something else: what part the step plays, its [stage](./default-readings.md#stage), and a step whose stage is `support` assembles what other steps need. The two are separate rules, and they disagree on purpose. A PipeExtract reading the company playbook is `support`, so a drawing may keep it small, yet a run shows it, since a person waits on a slow extraction. A PipeFunc returning a number is plumbing in a run, yet its stage is `analysis`, since its code may compute the figure the method exists for.

| Declaration | Verdict |
|---|---|
| `activity = "Reading the NDA"` on a PipeExtract | accepted |
| `activity = "Assembling the review"` on a PipeCompose | accepted, and never displayed; a validator may warn |
| `activity = "Computing the margin"` on a PipeFunc returning a `Number`, with `hints = { focus = "key" }` | accepted, and displayed: the step is shown |
| `activity = ""` | refused: an empty activity |
| `activity = "Reading\nthe NDA"` | refused: an activity holds no line break |
| `activity = 3` | refused: an activity is a string |
| `activity` on a typeless contract-only signature | refused: a signature carries no `activity` |

### What a Step Does

```toml
[pipe.read_nda]
type        = "PipeExtract"
description = "Turn the NDA's PDF into clean text, page by page"
activity    = "Reading the NDA"
action      = "Read the NDA"
inputs      = { nda = "legal.Nda" }
output      = "Page[]"

[pipe.decide_on_nda]
type        = "PipeLLM"
description = "Weigh the clause reviews and decide whether to sign, negotiate or refuse"
activity    = "Deciding whether to sign"
action      = "Decide whether to sign"
hints       = { task = "decision", focus = "key", stakes = "high" }
inputs      = { reviews = "legal.ClauseReview[]" }
output      = "legal.NdaDecision"
prompt      = "Decide whether to sign the NDA, given these clause reviews: @reviews"
```

A person reading a method, rather than watching a run of it, sees its steps as tasks: `Read the NDA`, `Decide whether to sign`. A pipe's optional `action` names its task that way, in the imperative, for a consumer presenting the method's steps, such as a drawing of the method; its `activity` says what the step is doing, in the present tense, for a person watching a run. The two are written by the method's author, never derived from one another: turning `Reading the NDA` into `Read the NDA` works on some English verbs at most, and a consumer MUST NOT derive either from the other's words. A consumer presenting a method's steps shows each step's `action`, its `activity` when it has none, and its `description` when it has neither; a consumer presenting a running step shows its `activity`, its `action` when it has none, and its `description` when it has neither.

A pipe may also carry [intent hints](./intent-hints.md#the-pipe-vocabularies) of its own, which say what part the step plays in the method: its `stage`, the kind of work it does (`task`), how much it matters to a reader (`focus`), and what a mistake at it costs (`stakes`). Like every hint, they change nothing a run does and no verdict, and a consumer that ignores them still presents the method from its semantics.

**Validation rules for `action` and a pipe's `hints`:**

- `action` MAY be set on any concrete pipe. It MUST be a non-empty string holding no line break. It is plain text, not a template: `$`, `@` and `{{` mean nothing in it. It SHOULD be a short phrase in the imperative, with no final full stop.
- A pipe's `hints` MAY be set on any concrete pipe, and follow the [shape rules](./intent-hints.md#the-hints-table) of every `hints` table: a malformed table is rejected, while an unknown key or word is warned about and preserved.
- A [contract-only signature](#contract-only-pipe-signatures) carries neither `action` nor `hints`, as it carries no `activity`: the pipe that implements the signature does. A signature carrying one is rejected.

| Declaration | Verdict |
|---|---|
| `action = "Read the NDA"` on a PipeExtract | accepted |
| `action = "Lay out the review"` on a PipeCompose | accepted |
| `action = ""` | refused: an empty action |
| `action = "Read\nthe NDA"` | refused: an action holds no line break |
| `action = 3` | refused: an action is a string |
| `action` on a typeless contract-only signature | refused: a signature carries no `action` |
| `hints = { task = "decision", focus = "key", stakes = "high" }` on a PipeLLM | accepted |
| `hints = { focus = "key" }` on a PipeSequence | accepted, and the whole group is key |
| `hints = { task = "guessing" }` on a PipeLLM | accepted, with a warning: `guessing` is not a task word |
| `hints = { focus = 1 }` on a PipeLLM | refused: a hint's value is a string |
| `hints = { focus = "key" }` on a typeless contract-only signature | refused: a signature carries no `hints` |

### Naming Produced Files

```toml
[pipe.write_review_pdf]
type            = "PipeFunc"
description     = "Render the NDA review as a PDF"
inputs          = { review = "legal.NdaReview", counterparty = "Text" }
output          = "Document"
function_name   = "funcs.report.render_pdf"
output_filename = "{{ counterparty }} - NDA review"
```

A pipe that writes a file may name it for the person who downloads it. With a `counterparty` of `Acme Corp`, the document this pipe produces is named `Acme Corp - NDA review.pdf`, where it would otherwise carry the name the runtime generates.

A pipe's output is **file-valued** when its concept is `native.Image`, `native.Document` or `native.Audio`, or a concept whose refinement chain reaches one of them, single or plural.

**Validation rules for `output_filename`:**

- `output_filename` MAY be set on an operator whose output is file-valued. On any other pipe, a controller included, since a controller writes no file of its own, it MUST be rejected, and SHOULD be reported as `method.schema_violation`.
- It is a Jinja2 template, and MUST parse, or it is rejected as `method.template_invalid`. The `$` and `@` shorthands are not expanded in it, so a file name may hold an `@` or a `$` as itself.
- Each variable it reads MUST correspond to a declared input of the pipe, matched by its root as [Inputs Read Through Templates](#inputs-read-through-templates) defines, or it is rejected as `method.input_undeclared`. On an operator whose declared inputs must each be read, `output_filename` is one of the fields that read them, so an input that only names the file is not an unused input.
- A reference to an optional input (`?`) MUST be guarded, with a `{% if %}` block or an inline conditional such as `{{ counterparty.text if counterparty else "review" }}`, since the `@?` shorthand is not expanded here (see [Guarding Templates](../language/optionality.md#guarding-templates)). An unguarded reference MUST be rejected, and SHOULD be reported as `method.optional_unhandled` with the site `template`.

**Naming the file.** When the pipe produces its output, the runtime renders `output_filename` with the pipe's inputs and builds the name from it:

1. The rendered text is normalized to NFC, each line break or other run of white space becomes a single space, each `/`, `\`, `:`, `*`, `?`, `"`, `<`, `>`, `|` and control character becomes `-`, and white space and dots are trimmed from both ends.
2. When the result does not end with the extension of the name the runtime would have given the file, compared ignoring letter case, that extension is appended, so `Acme Corp - NDA review` names a PDF `Acme Corp - NDA review.pdf`.
3. When the whole name would be longer than 255 bytes in UTF-8, counting the extension and any ` (n)` suffix step 5 adds, the part before the suffix and the extension is shortened, at a character boundary, until the whole name, suffix and extension included, fits.
4. When rendering fails, as it does on an error in the template, or when nothing is left before the extension, the file keeps the name the runtime would have given it, and the runtime SHOULD record a warning. Naming a file never fails a run.
5. A plural output renders the template once, so its items would share one name: the second and later items take ` (2)`, ` (3)` and so on before the extension, in item order. A runtime MAY tell apart in the same way two files of one run that other pipes named alike.

The name becomes the `filename` of each `Image`, `Document` or `Audio` the pipe produces, so it travels with the value wherever the value goes. It is what a download is called, and it never decides where or how a runtime stores the file.

| Declaration | Verdict |
|---|---|
| `output_filename = "{{ counterparty }} - NDA review"` on a PipeFunc with a `Document` output | accepted |
| `output_filename = "cover-{{ topic }}"` on a PipeImgGen whose prompt reads `topic` | accepted |
| `output_filename = "report.pdf"` on a PipeLLM with a `Text` output | refused: the output is not file-valued |
| `output_filename = "{{ client }}.pdf"` on a PipeFunc that declares no `client` input | refused: the template reads an undeclared input |
| `output_filename = "{{ counterparty"` | refused: the template does not parse |
| `output_filename = "{{ client }} - review"` with `client = "Text?"` | refused: an optional input read without a guard |
| `output_filename = "{% if client %}{{ client }} - {% endif %}review"` with `client = "Text?"` | accepted |
| `output_filename` on a PipeSequence with a `Document` output | refused: a controller writes no file |

## Operator: PipeLLM

Generates output by invoking a large language model with a prompt.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeLLM"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | No | — |
| `output` | string | Yes | — |
| `prompt` | string | No | The LLM prompt template. Supports Jinja2 syntax and the `@variable` / `$variable` shorthand. |
| `system_prompt` | string | No | System prompt for the LLM. If omitted, the bundle-level `system_prompt` is used (if any). |
| `model` | string or table | No | Model identifier, model reference (see [Model References](../language/model-references.md)), or an inline [LLM settings](#inline-llm-settings) table. |
| `model_to_structure` | string or table | No | Model used for structuring the LLM output into the declared concept. Accepts the same forms as `model`. |
| `structuring_method` | string | No | Directive controlling how the output is structured. Values: `"direct"` (single LLM call producing JSON) or `"preliminary_text"` (the runtime first produces text, then structures it as a second step). The standard does not prescribe HOW the runtime implements `"preliminary_text"`. |
| `templating_style` | string or table | No | How the pipe's inputs are tagged and formatted when interpolated into the prompt. Either a tag style string (`no_tag`, `ticks`, `xml`, `square_brackets`) or a [templating style](#templating-style) table carrying `tag_style` and `text_format`. If omitted, the runtime default applies. |

**Prompt template syntax:**

- `{{ variable_name }}` — standard Jinja2 variable substitution.
- `@variable_name` — shorthand, preprocessed to Jinja2 syntax.
- `$variable_name` — shorthand, preprocessed to Jinja2 syntax.
- Dotted paths are supported: `{{ doc_request.document_type }}`, `@doc_request.priority`.

**Validation rules:**

- Every variable referenced in `prompt` and `system_prompt` MUST correspond to a declared input (by root name). Internal variables starting with `_` and the special names `preliminary_text` and `place_holder` are excluded from this check.
- Every declared input MUST be referenced by at least one variable in `prompt` or `system_prompt`, or in [`output_filename`](#naming-produced-files) when the output is file-valued. Unused inputs are rejected (see [Inputs Read Through Templates](#inputs-read-through-templates)).
- A variable referenced in `prompt` or `system_prompt` MUST NOT reach an `Audio`, single or a list: a language model does not listen to audio in this version of the standard. The refusal SHOULD be reported as `method.schema_violation`, and its `finding` SHOULD point to [PipeTranscribe](#operator-pipetranscribe), whose transcript the prompt can read instead (see [No model listens to audio through a template](#no-model-listens-to-audio)).

**Example:**

```toml
[pipe.analyze_cv]
type = "PipeLLM"
description = "Analyze a CV to extract key professional information"
output = "CVAnalysis"
model = "$writing-factual"
system_prompt = """
You are an expert HR analyst specializing in CV evaluation.
"""
prompt = """
Analyze the following CV and extract the candidate's key professional information.

@cv_pages
"""

[pipe.analyze_cv.inputs]
cv_pages = "Page"
```

### Inline LLM Settings

When the `model` field is a table instead of a string, it defines inline model settings using the `LLMSetting` structure:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | Yes | The model handle (e.g., `"claude-4.5-sonnet"`). |
| `temperature` | number | Yes | Sampling temperature. Range: 0–1. |
| `max_tokens` | integer, `"auto"`, or null | No | Maximum tokens for the response. `"auto"` lets the model choose. |
| `image_detail` | string | No | Image detail level for vision inputs. Values: `high`, `low`, `auto`. |
| `reasoning_effort` | string | No | Level of reasoning effort. Values: `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`. `xhigh` sits between `high` and `max` and maps to provider-specific xhigh values where supported. |
| `reasoning_budget` | integer | No | Token budget for reasoning. Must be > 0. |
| `description` | string | No | Human-readable description of this model configuration. |

**Validation rules:**

- `reasoning_effort` and `reasoning_budget` MUST NOT both be set on the same inline LLM settings table.

**Example — inline LLM settings:**

```toml
[pipe.analyze_cv]
type = "PipeLLM"
description = "Analyze a CV"
output = "CVAnalysis"
prompt = "Analyze: @cv_pages"
model = { model = "claude-4.5-sonnet", temperature = 0.1, max_tokens = 4096 }

[pipe.analyze_cv.inputs]
cv_pages = "Page"
```

## Operator: PipeStructure

Turns its single input into a structured concept matching the declared output schema. The input is either a text or a spreadsheet:

- **From a text**, the runtime structures the text into the output concept. The standard does not prescribe how a runtime achieves this; a typical implementation uses an LLM call.
- **From a spreadsheet**, a `Document` holding an Excel workbook or a CSV file, the runtime reads one table of the file into a list of the output concept, one item per row, without calling a model. The rules of this path are in [Reading a Spreadsheet](#reading-a-spreadsheet).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeStructure"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | Yes | MUST contain exactly one entry. |
| `output` | string | Yes | The target structured concept reference, with optional multiplicity. MUST NOT be `Text` or a concept that refines `Text`. |
| `model` | string or table | No | Model identifier, model reference (see [Model References](../language/model-references.md)), or an inline [LLM settings](#inline-llm-settings) table. Text input only. |
| `table` | string | No | The name of the Excel Table, or of the named range, to read. Spreadsheet input only. |
| `sheet_range` | table | No | A range to find on a worksheet, with the optional keys `sheet` and `header_row`. Spreadsheet input only. |
| `row_field` | string | No | The name of the output concept's field that receives each row's position. Spreadsheet input only. |

**Validation rules:**

- `inputs` MUST contain exactly one entry. The single input concept MUST be `Text` or a concept that refines `Text`, or `Document` or a concept that refines `Document`.
- `output` MUST NOT be `Text` and MUST NOT be a concept that refines `Text`.
- `PipeStructure` MUST NOT accept image inputs. Use an upstream extraction step to produce text first.
- When the input concept is `Text` or refines it, `output` MAY use multiplicity (`Foo`, `Foo[]`, `Foo[N]`), and `table`, `sheet_range` and `row_field` MUST NOT be present.
- When the input concept is `Document` or refines it:
    - The input MUST NOT use multiplicity.
    - `output` MUST use variable multiplicity (`Foo[]`).
    - `model` MUST NOT be present.
    - `table` and `sheet_range` MUST NOT both be present.
    - `sheet_range`, when present, MUST be a table whose only keys are among `sheet`, a string, and `header_row`, an integer of at least `1`. Both keys are optional, so `sheet_range = {}` is valid.
    - The output concept MUST have a structure. A concept declared with neither `structure` nor `refines`, `Dynamic`, `Anything`, `Composite`, or a concept refining one of them, is rejected.
    - Each field of the output concept MUST be of type `text`, `integer`, `number`, `boolean`, `date` or `datetime`, or an enumeration field declared with `choices`.
    - `row_field`, when present, MUST name a field of the output concept whose type is `integer` or `number`.

**Example:**

```toml
[pipe.structure_review]
type        = "PipeStructure"
description = "Turn a free-form review into a RestaurantReview"
inputs      = { review_text = "Text" }
output      = "RestaurantReview"
```

**Example — with an explicit structuring model:**

```toml
[pipe.structure_review_premium]
type        = "PipeStructure"
description = "Use a stronger model for tricky structurings"
inputs      = { review_text = "Text" }
output      = "RestaurantReview"
model       = "@default-premium"
```

### Reading a Spreadsheet

```toml
[concept.ExpenseRow]
description = "One line of an expense report"

[concept.ExpenseRow.structure]
row      = { type = "integer", description = "The line's position in the Expenses table" }
date     = { type = "date", description = "When the expense was made", required = true }
merchant = { type = "text", description = "Who was paid" }
amount   = { type = "number", description = "Amount paid, in euros", required = true }
category = { description = "Expense category", choices = ["travel", "meals", "supplies"] }

[pipe.read_expenses]
type        = "PipeStructure"
description = "Read the lines of the expense report"
inputs      = { workbook = "Document" }
output      = "ExpenseRow[]"
table       = "Expenses"
row_field   = "row"
```

When the single input is a `Document` or refines it, the runtime reads one table of the file into the output list, one item per data row, in the table's order, and calls no model.

**The file.** The document MUST hold an Excel workbook in the Office Open XML format (`.xlsx`) or a CSV file. A runtime identifies the format from the file's content, falling back to its media type and then its file name, and refuses any other document when the step runs. An `.xlsx` file, for instance, is a ZIP archive whose content types declare a spreadsheet.

**The table.** In a workbook, the rows are read from one rectangular region of cells whose first row is the header row, which names the columns. The region is one of three kinds:

- An **Excel Table**, the named table object a workbook defines over a range of cells with a header row. The rows between its header row and its end are its data rows. A totals row is not read. Every row of the Table between its header row and its end, a row whose cells are all empty included, is a data row and counts toward the row position. A Table whose header row is turned off is refused, since no header names its columns, and so is a Table whose reference reaches outside the sheet's grid, which runs from `A1` to `XFD1048576`, row 1048576 being the last row and `XFD`, the 16384th, the last column, since those cells do not exist.
- A **named range**, a name the workbook defines for one rectangular range of cells, as described under **Named ranges** below.
- A **sheet range**, a header row followed by data rows on a worksheet, with no Table and no name declaring where it ends. The runtime finds it by the rules of [Finding a Sheet Range](#finding-a-sheet-range).

`table` and `sheet_range` choose the region, and MUST NOT both be present:

- When `table` is present, the runtime reads the Table of that name, compared ignoring case, as Excel compares Table names. When the workbook holds no Table of that name, the runtime reads the named range of that name, compared ignoring case as well. A workbook holding neither is refused.
- When `sheet_range` is present, the runtime reads a range on one worksheet, as described under **Sheet ranges** below.
- When both are absent, the runtime reads the workbook's only Table. Only Tables count toward this default, never named ranges, since a workbook often names single values and constants. A workbook holding several Tables, or none, is refused, and the refusal names the Tables it found. A refusal for a workbook holding no Table SHOULD mention `sheet_range` when a step reads the workbook, since the step can name a range with it. A runtime that also reads a workbook given as a run input, where nothing can name a region, SHOULD NOT mention `sheet_range` in that refusal, and says instead that the workbook must hold its rows in one Table.

**Named ranges.** A named range is a name the workbook defines, for the whole workbook or for one of its sheets, that refers to one rectangular range of cells on one worksheet, at least two columns wide or two rows tall, with a plain reference rather than a formula. The reference names its sheet as a spreadsheet writes it, and a runtime MUST read both forms: bare, when the sheet's title holds only letters, of any script, digits, underscores and dots, as Excel writes `Données!$A$1:$C$9`, and otherwise between single quotes, a quote within the title written twice, as in `'March 2026'!$A$1:$C$9`. Built-in names, whose names begin with `_xlnm.` (a print area, or the hidden range a filter keeps), and the hidden database-range names LibreOffice writes, whose names begin with `__Anonymous_Sheet_DB__`, are never named ranges. When `table` names a name that is not a named range, the step is refused: a name referring to a single cell, a name holding a formula such as `OFFSET(…)` or `INDEX(…)`, a name referring to several ranges, to whole columns or rows, or to a sheet the workbook does not hold as a worksheet, a name reaching outside the sheet's grid, from `A1` to `XFD1048576`, such as a reference to row `0`, and a name referring to cells that no longer exist (`#REF!`) are all refused. A name defined more than once, for several sheets or both for the workbook and for a sheet, is refused too, since it does not designate one range. The range's first row is its header row, a header cell holding no value naming no column, and every row under it within the range is a data row and counts toward the row position, a row whose cells are all empty included, as in a Table. The rules for finding a sheet range do not apply to a named range, because the name declares its extent.

**Sheet ranges.** `sheet_range` reads a range on one worksheet. It is a table whose two keys are both optional, so `sheet_range = {}` reads the workbook's only worksheet and finds its header:

- `sheet` names the worksheet, compared ignoring case, as Excel compares sheet names. A workbook with no worksheet of that name is refused. When `sheet` is absent, the workbook MUST hold exactly one worksheet, and a workbook holding several is refused, the refusal naming them. A chart sheet is not a worksheet.
- `header_row` is the number of the sheet row holding the header, counted from one as the spreadsheet numbers its rows. When it is absent, the header row is the sheet's first row holding a value.

When the worksheet holds exactly one Excel Table, the runtime reads that Table, as if `table` named it, and `header_row`, when present, MUST be the sheet row of the Table's header row; a `header_row` naming another row is refused. A worksheet holding several Tables is refused, and the refusal names them. A worksheet holding no Table is read by the rules of [Finding a Sheet Range](#finding-a-sheet-range).

**Merged cells.** A cell inside a merged range of cells shows the merged range's first cell, and the workbook stores no value for it. In a named range or a sheet range, a cell inside a merged range whose first cell lies in a data row, within the region's columns, reads as that first cell's value, as the spreadsheet shows it, on every data row the merged range covers. A merged range whose first cell lies elsewhere, on the header row or outside the columns, gives the cells it covers in the data rows no value, so they read as empty cells. A sheet range refuses a merged header cell, and a merged range crossing the edge of its columns, by the rules of [Finding a Sheet Range](#finding-a-sheet-range).

A CSV file is one implicit table: comma-separated UTF-8 text, a byte order mark at its start being ignored, whose first record is the header row and whose following records are the data rows. A blank line, holding no characters before its line break, is not a record: it is skipped and does not count toward the row position. A record of empty cells, such as `,,`, is a data row. A record with more cells than the header fails the step, and a record with fewer reads its missing trailing cells as empty. `table` and `sheet_range` MUST NOT be present when the file is a CSV file, and a runtime refuses the step when either is.

**Columns and fields.** A header equal to the name of a field of the output concept matches that field alone. Any other header matches every field whose name it equals once spaces, dots and underscores are removed from both and case is ignored, so the header `Unit price` matches the field `unit_price` and `Merchant.Name` matches `merchant_name`. When the output concept declares both `unit_price` and `unitprice`, the headers `unit_price` and `unitprice` each match their own field, while the header `Unit Price`, equal to neither name, matches both. A column whose header matches no field is ignored, in a workbook and in a CSV file alike, so a table may carry columns the output concept does not declare, a calculated column for instance. The runtime refuses the step when:

- a header matches several fields under these rules, or several headers match one field;
- a header matches the field `row_field` names;
- a `required` field of the output concept, other than the one `row_field` names, is matched by no header.

A field that is not required and that no header matches holds no value in any row, as under an empty cell: it takes its `default_value` when it declares one and is null otherwise.

A runtime MAY refuse a file or a region that exceeds its own size limits, such as the file's uncompressed size or the number of cells in the Table, named range or sheet range it reads, counted as its header row and data rows times its columns, and it reports the refusal as [`input.too_large`](../errors/input/too_large.md), whose `unit` is `bytes` for a file's size and `cells` for a region's cells. The standard sets no such limit.

**Values.** Each cell is read with its own type, a number as a number and a date as a date, and converted to the type of the field its column matches. A cell the workbook types as a number, a date, a datetime or a boolean converts as follows:

- `text` takes a text as it is, a whole number as its digits without a decimal point, any other number in its shortest decimal form, a date or a datetime in ISO 8601 form, and a boolean as `true` or `false`.
- `integer` takes a number with no fractional part.
- `number` takes any number.
- `boolean` takes a boolean.
- `date` takes a date, or a datetime whose time is midnight.
- `datetime` takes a datetime, or a date, read as midnight on that day.

A text cell, which every cell of a CSV file is, converts only from these forms:

- `text` takes the text as it is.
- `integer` takes an integer literal: an optional sign followed by digits.
- `number` takes a decimal number written with `.` as its decimal separator, with an optional sign and an optional exponent, and with no grouping separator.
- `boolean` takes, ignoring case, `true`, `false`, `yes`, `no`, `on`, `off`, `y`, `n`, `t`, `f`, `1` or `0`.
- `date` takes an ISO 8601 date, or an ISO 8601 datetime whose time is midnight.
- `datetime` takes an ISO 8601 datetime or date.
- An enumeration field takes the text when it is exactly one of its `choices`.

A value that converts by none of these rules fails the step, and the failure names the column and the row position. Forms written for a locale, such as `1,5` for a number or `03/04/2026` for a date, therefore fail. An empty cell holds no value: the field takes its `default_value` when it declares one and is null otherwise, so an empty cell under a `required` field fails the step. A cell holding a formula is read as the value the workbook last calculated and stored for it. A workbook saved by a program that stores no calculated values has none, and such a cell is read as an empty cell; a runtime SHOULD warn when it does so, naming the column.

**The row position.** When `row_field` is present, each item's `row_field` field receives the position of its row among the data rows of the region read, counted from one: the first data row under the header is `1`. A Table's totals row, and a sheet range's [totals line and footer rows](#finding-a-sheet-range), are not data rows and are not counted. It counts data rows, never the sheet's own row numbers, so it stays the same wherever the region sits on its sheet.

#### Finding a Sheet Range

```toml
[pipe.read_expense_sheet]
type        = "PipeStructure"
description = "Read the lines of the expense sheet"
inputs      = { workbook = "Document" }
output      = "ExpenseRow[]"
sheet_range = { sheet = "Expenses", header_row = 3 }
row_field   = "row"
```

On a sheet named `Expenses` holding these cells, the step reads rows 4 and 5, at positions `1` and `2`. Row 1 lies above the header row and is not read, and row 6 is a totals line:

| | A | B | C | D |
|---|---|---|---|---|
| **1** | March expenses | | | |
| **2** | | | | |
| **3** | Date | Merchant | Amount | Category |
| **4** | 2026-03-02 | Rail Co | 84.50 | travel |
| **5** | 2026-03-03 | Café Nord | 12.00 | meals |
| **6** | | | `=SUM(C4:C5)` | |

On a worksheet holding no Table, the runtime finds the range from the cells the sheet holds, reading both each formula cell's formula, which tells a totals line and a template's pre-filled rows, and the value the workbook stores for it, the one the spreadsheet calculated when it last saved the file. Whether a cell holds a value is read from what the cell is written to hold, and whether it holds data from the value the workbook stores for it. A cell holds a value when it holds a formula, whatever the workbook stores for it, or a value that is not a formula and is not an empty text; a cell holding nothing, an empty text that is not a formula, or only formatting holds none. A cell holds data when it holds a value that is not a formula, such as a typed number, date, boolean or text, or a formula whose stored value is neither an empty text nor missing. A formula storing an empty text, as `=IF(A5="","",B5*C5)` does in a row still to fill, therefore holds a value and no data, and so does a formula the workbook stores no value of, as in a workbook saved by a program that calculates nothing. So a sheet whose rows are all formulas, such as a view onto another sheet written as `=Source!A2`, holds data when the workbook stores their calculated values. The header row, the columns and the columns beside them are told by values, and the data rows, and what lies below them, by data. The range MUST satisfy each rule below, and the runtime refuses the step when it does not:

1. **The header row** is the row `header_row` names or, when `header_row` is absent, the sheet's first row holding a value. A sheet holding no value is refused, and so is a `header_row` naming a row that holds none. Rows above the header row are not part of the range and are not read.
2. **The columns** run from the header row's first cell holding a value, rightwards, to the last cell before the first one holding none, so every header cell of the range holds a value. A header cell of the range that belongs to a merged range of cells is refused, naming the merged range. A header cell of the range holding a formula reads as the value the workbook stores for it. One storing an empty text is a header cell of the range whose header is an empty text, which matches no field, so its column is ignored, as described under **Columns and fields** above. One the workbook stores no value of is refused, naming the cell, since the header it shows cannot be read. A cell holding a value further along the header row, past the cell holding none that ends the columns, begins a second block of columns, and is refused, naming the cell.
3. **The data rows** run from the row under the header row down to the first row holding no data in any of the columns, which is not one of them, so a row holding only formulas that store nothing or an empty text ends them. A merged range of cells whose first cell lies in a data row, within the columns, and holds data makes every row it spans a data row, so a category merged down over two rows does not end the data rows, and each cell it covers reads as its first cell's value, as described under **Merged cells** above; a merged range whose first cell holds no data does not count, and the row it reaches ends the data rows as any row holding no data does. Every row below the sheet's last row holding data holds none, so the data rows always end. When the row under the header row holds no data, the range has no data row.
4. **The totals line.** A cell within the columns totals its column when its formula is one aggregate of the cells of its own column, from the first data row through the row directly above it, and nothing else. The aggregate is `SUM`, `AVERAGE`, `MIN`, `MAX`, `COUNT`, `COUNTA` or `PRODUCT` of that range, `SUBTOTAL(n, range)` or `AGGREGATE(n, m, range)`, `n` and `m` being whole numbers, the range written with a colon and naming either no sheet or the cell's own sheet; `$` signs, case and spaces do not matter. `=SUM(C4:C5)` in cell `C6` totals its column, and so do `=SUBTOTAL(109,$C$4:$C$5)` and `=sum(Expenses!C4:C5)`. A formula doing anything more or else totals nothing: `=SUM(C4:C5)*1`, `=SUM(C4:C5)+B6`, `=SUMIF(C4:C5,">0")`, a running balance `=C4+C5`, a row number `=MAX($A$2:A4)+1`, a range starting elsewhere such as `=SUM(C3:C5)`, and a range of another column. Such a cell totals its column only when two more conditions hold: its range covers at least two data rows, so a cell on either of the two rows under the header row totals nothing, and the cell lies outside a cumulative column. A cumulative run is a stretch of consecutive rows of one column, under the header row and within the columns, whose cells are each a lone aggregate of their own column from the first data row through the row above them, as described above, whether or not they cover two data rows. A run is a cumulative column, and none of its cells totals anything, when it starts on the row right under the first data row, or when it spans three rows or more. So in `=SUM($D$2:D2)` filled down from `D3`, under a header on row 1, the cell in `D3` aggregates one data row and totals nothing by itself, yet it starts the run, and the cells below it, which each cover two data rows or more, are cumulative and total nothing either. A row totals its column when one of its cells does. The totals line sits in one of three places, tried in this order. It is the first of the rows the data rows rule found that totals its column, as a `Total` row does whose label stands beside its `=SUM`, or whose formula stores its total: that row ends the data, so only the rows above it are data rows, and a subtotal in the middle of the data ends the data there. Otherwise it is the row right after the data rows, when that row totals its column, as a total whose formula the workbook stores no value of does. Otherwise, when pre-filled rows follow the data rows, it is the row right after the pre-filled rows, labelled or not, when that row totals its column; the sixth rule describes this layout. Otherwise the range has no totals line. The totals line is not a data row, is not read, and does not count toward the row position. Of two totals stacked on consecutive rows of one column below the top of the data, the first is the totals line, and the second, which covers the first, is refused by the seventh rule as data below it when it stores its value. A row whose formulas total nothing is no totals line: it is a data row when it holds data, as a running balance `=C4+C5` storing its sum does. A totals line written as values rather than formulas cannot be told apart from data and is read as a data row.
5. **Footer rows.** A row directly after the totals line, or directly after a footer row, is a footer row when three conditions hold within the columns: it holds a label, a text that is not a formula; every other value it holds that is not a formula is a text too; and one of its cells holds a formula containing a reference, on the same sheet, to a cell or a range of cells lying wholly within the totals line and the footer rows above it, and within the columns. A `VAT` line `=B4*0.2` under a total in `B4`, and a `Total with VAT` line `=B4+B5` under it, are footer rows. The formula may stand in any of the columns, and whether the workbook stores its value does not matter. A row holding, within the columns, a number, a date or a boolean that is not a formula is a row of data and no footer row, whatever its formulas refer to, so a further data row after a subtotal, such as `Paper`, `3`, `2`, `=D4+C5`, whose running balance refers to the subtotal in `D4`, is refused by the seventh rule. A row holding no label is no footer row either: an unlabelled `=B4*0.2` storing its value is data, refused by the seventh rule, while one storing no value holds no data and is a pre-filled row. Footer rows, like the totals line, are not data rows, are not read, and do not count toward the row position. The footer rows end at the first row that is not one.
6. **Pre-filled rows.** A template's pre-filled rows are the run of rows directly after the data rows, or after the totals line and its footer rows when they follow the data rows, that hold formulas in the columns and no data, such as `=IF(A5="","",B5*C5)` filled down to row 500, which stores an empty text. The run ends at the first row that holds no formula in the columns, that holds data, or that totals its column from the first data row. Such a row totalling its column is the range's totals line, followed by its footer rows, when no totals line follows the data rows, so a sheet range lies in one of two layouts: data rows, totals line and footer rows, then pre-filled rows, or data rows, pre-filled rows, then a totals line and footer rows. Pre-filled rows are not part of the range: they are not read, they do not count toward the row position, and the next rule does not refuse them. A runtime that also writes rows into a range fills the pre-filled rows first. When a pre-filled row holds a formula that stores no value at all, even beside formulas storing an empty text, the workbook was saved without its calculated values, and the row may hold data that nobody calculated: the runtime does not read it, and SHOULD warn that it did not, suggesting the workbook be opened and saved in a spreadsheet program that calculates it.
7. **Nothing below.** No cell of the columns below the range holds data, below meaning past the last of its data rows, its totals line, its footer rows and its pre-filled rows. A cell that does is refused, naming the cell: without a totals line, it is a further row of data after a gap or a note, which the runtime cannot tell apart, and after a totals line, it is a note such as `Approved by`, a row of data after a subtotal, or any other row that does not build on the totals line. A blank row above such a cell does not set it apart. Formulas holding no data below the range are not refused, and a value outside the columns, below the range, belongs to another part of the sheet and does not affect the range.
8. **No column without a header.** No cell of the column immediately left of the columns, or of the column immediately right of them, holds a value on the header row, on a data row, on the totals line or on a footer row. A cell that does lies in a column with no header, and is refused, naming the cell. Cells beside the pre-filled rows and below the range, and cells further away, past that empty column, belong to another part of the sheet and do not affect the range. A merged range of cells crossing the left or right edge of the columns, which spans a column of the range and a column outside it, is refused, naming the merged range, when it covers any cell of the header row, of a data row, of the totals line, of a footer row, of a pre-filled row, or of the row right after the last of them, since it carries a value into a column with a header from a column without one, or out of one. A merged range lying wholly within the columns follows the second and third rules.
9. **The filter.** When the worksheet carries a filter, the one a spreadsheet sets over a range of its cells with Data > Filter, the filter's first row MUST be the header row and its columns MUST be the columns found. A filter that disagrees, or whose reference names no range of cells, is refused, since the sheet then states its range in two ways.

A totals line may carry a footer that builds on it. On a sheet holding these cells, the step reads rows 2 and 3, at positions `1` and `2`. Row 4 is the totals line, row 5 a footer row referring to `B4`, and row 6 a footer row referring to `B4` and `B5`; none of them is read. Row 7 holds no formula, so the footer ends there, and a note such as `Approved by` written in `A8` would be refused, the blank row 7 notwithstanding, while the same note written in `C8`, outside the columns, is left alone:

| | A | B |
|---|---|---|
| **1** | Item | Amount |
| **2** | Pens | 12.00 |
| **3** | Paper | 9.00 |
| **4** | Total | `=SUM(B2:B3)` |
| **5** | VAT | `=B4*0.2` |
| **6** | Total with VAT | `=B4+B5` |
| **7** | | |

A template prepared for rows to come reads as the rows it holds. On a sheet holding these cells, saved by a spreadsheet program that stored their calculated values, whose `Amount` column is filled down with a formula and totalled under it, the step reads rows 2 and 3, at positions `1` and `2`. The formulas of rows 4 and 5 store an empty text, so those rows hold no data: they are pre-filled rows, neither read nor refused. Row 6, whose formula totals column D from the first data row through the row above it, is the totals line, after the pre-filled rows, and is not read either, its `Total` label included:

| | A | B | C | D |
|---|---|---|---|---|
| **1** | Item | Quantity | Price | Amount |
| **2** | Pens | 10 | 1.20 | `=IF(A2="","",B2*C2)` |
| **3** | Paper | 2 | 4.50 | `=IF(A3="","",B3*C3)` |
| **4** | | | | `=IF(A4="","",B4*C4)` |
| **5** | | | | `=IF(A5="","",B5*C5)` |
| **6** | | | Total | `=SUM(D2:D5)` |

A value typed into `A4` makes row 4 a data row, at position `3`, which reads its `Amount` from the value its formula last calculated, and leaves row 5 as the one pre-filled row.

A range holding a header row and no data row is valid, and reads as no items. A row or a column that is hidden, by hand or by the filter, is read like any other. A header written over two rows, and data holding intentional blank rows, are refused by these rules.

Every refusal names the sheet and the cell, by its address such as `Expenses!C12`, or the row, and says what made the range unclear. It SHOULD suggest either fixing that cell or turning the range into an Excel Table.

## Operator: PipeFunc

Calls a Python function of the method's tree.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeFunc"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | No | — |
| `output` | string | Yes | — |
| `function_name` | string | Yes | The import path of the Python function to call, read from the root of the [method tree](./method-tree.md) that holds the bundle. |

**Example:**

```
text_tools/
├── METHODS.toml
├── text.mthds
└── funcs/
    └── text_utils.py     (defines capitalize)
```

```toml
[pipe.capitalize_text]
type          = "PipeFunc"
description   = "Capitalize the input text"
inputs        = { text = "Text" }
output        = "Text"
function_name = "funcs.text_utils.capitalize"
```

**Locating the function.** `function_name` is a Python import path whose import root is the root of the method tree that holds the bundle, which for a bundle of a dependency is that dependency's own root. The name is normalized to NFC before anything else, as a [file reference](./method-tree.md#file-references) is, so a name an editor wrote in decomposed form finds the module whose tree path is in NFC: `function_name = "café.brew"`, its `é` written as `e` and a combining accent, names the function `brew` of the module `café.py`. The name then splits at its last dot: the part before it is the module path and the part after it is the name of the function, an attribute of that module. The module path `funcs.text_utils` names the file `funcs/text_utils.py` of the tree, or the package `funcs/text_utils/__init__.py`, each dot of the module path being read as a `/`, and the modules that module imports are resolved by Python from the same root, so a helper module in a subdirectory has a place to live and relative imports work.

**Validation rules:**

- `function_name` MUST hold at least one dot. A name with no dot, such as `capitalize`, names no module and is rejected.
- Every dot-separated segment of `function_name`, once the name is in NFC, MUST be a Python identifier that is not a Python keyword and that NFKC normalization leaves unchanged. Python reads identifiers in NFKC, so a segment NFKC would change would make Python import another file than the one the tree holds under that name: `function_name = "ﬁles.load"`, whose first letters are the ligature `ﬁ`, would be imported as `files` while the tree's lookup names `ﬁles.py`. Such a segment, holding a ligature or a fullwidth letter, is rejected as an invalid `function_name`, never mapped to its NFKC form.
- The module path MUST name a module of the tree: the tree holds the file `<module path>.py` or the file `<module path>/__init__.py`. A tree holding both is rejected as ambiguous, naming both files. A validator given the tree checks this without running any Python, and names the pipe whose module is missing.

A method declares the third-party Python packages its functions import in its [`requirements.txt`](./method-tree.md#python-dependencies-requirementstxt). The standard specifies how a step locates its function, and that a function reading an input declared `X?[]` can tell a [gap](#lists-with-gaps) from a value and read its reason. It specifies nothing else about what the function must look like: how a runtime marks a function as callable from a method, the convention by which it is called, and how the runtime imports a tree's modules without letting them collide with another tree's or with its own are the runtime's to define and check.

## Operator: PipeImgGen

Generates images using an image generation model. The pipe carries a required `prompt` string template (and an optional `negative_prompt` template); it does not take a dedicated prompt concept as input. Declared `inputs` are injected into the `prompt` at runtime, each variable according to the concept its path reaches (see [Inputs Read Through Templates](#inputs-read-through-templates)): a variable that reaches text is interpolated into the prompt text, while a variable that reaches an `Image` (a single image or a list), such as `$source` on a `source = "Image"` input or `$page.page_view` on a `page = "Page"` input, is injected as a reference image — each image becomes an `[Image N]` token in the rendered text and is passed to the generator alongside it, enabling image-to-image, reference-image, and image-editing generation.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeImgGen"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | No | — |
| `output` | string | Yes | — |
| `prompt` | string | Yes | The image generation prompt template. Supports Jinja2 and `$variable` shorthand; declared inputs are injected into it. |
| `negative_prompt` | string | No | An optional prompt template describing what to avoid in the generated image. |
| `model` | string or table | No | Model identifier, model reference (see [Model References](../language/model-references.md)), or an inline [image generation settings](#inline-image-generation-settings) table. |
| `aspect_ratio` | string | No | Desired aspect ratio. Values: `square`, `landscape_4_3`, `landscape_3_2`, `landscape_16_9`, `landscape_21_9`, `portrait_3_4`, `portrait_2_3`, `portrait_9_16`, `portrait_9_21`. |
| `is_raw` | boolean | No | Whether to use raw mode (less post-processing). |
| `seed` | integer or `"auto"` | No | Random seed for reproducibility. `"auto"` lets the model choose. |
| `background` | string | No | Background setting. Values: `transparent`, `opaque`, `auto`. |
| `output_format` | string | No | Image output format. Values: `png`, `jpeg`, `webp`. |

**Validation rules:**

- Every variable referenced in `prompt` or `negative_prompt` MUST correspond to a declared input.
- Every declared input MUST be referenced by at least one variable in `prompt`, `negative_prompt` or [`output_filename`](#naming-produced-files). Unused inputs are rejected (see [Inputs Read Through Templates](#inputs-read-through-templates)).
- `output` MUST resolve to an `Image`-compatible concept.
- Any variable referenced as a reference image in the `prompt` or `negative_prompt` MUST reach, through its path, an `Image`-compatible concept (single or list).

**Example:**

```toml
[pipe.generate_portrait]
type        = "PipeImgGen"
description = "Generate a portrait image from a description"
inputs      = { description = "Text" }
output      = "Image"
prompt      = "A professional portrait: $description"
model       = "$gen-image-testing"
```

**Example with a reference image (image-to-image):**

```toml
[pipe.restyle_photo]
type        = "PipeImgGen"
description = "Restyle a source photo following a textual instruction"
inputs      = { source = "Image", instruction = "Text" }
output      = "Image"
prompt      = "Restyle this image: $source. $instruction"
```

### Inline Image Generation Settings

When the `model` field is a table instead of a string, it defines inline model settings using the `ImgGenSetting` structure:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | Yes | The model handle. |
| `quality` | string | No | Image quality. Values: `low`, `medium`, `high`. |
| `nb_steps` | integer | No | Number of generation steps. Must be > 0. |
| `guidance_scale` | number | No | Guidance scale for generation. Must be > 0. |
| `is_moderated` | boolean | No | Whether to apply content moderation. Default: `false`. |
| `safety_tolerance` | integer | No | Safety tolerance level. Range: 1–6. |
| `description` | string | No | Human-readable description of this model configuration. |

**Validation rules:**

- `quality` and `nb_steps` MUST NOT both be set on the same inline image generation settings table.

**Example — inline image generation settings:**

```toml
[pipe.generate_portrait]
type        = "PipeImgGen"
description = "Generate a portrait image"
inputs      = { description = "Text" }
output      = "Image"
prompt       = "A professional portrait: $description"
aspect_ratio = "portrait_3_4"
model        = { model = "flux-pro", quality = "high" }
```

## Operator: PipeExtract

Extracts structured content from documents (e.g., PDF, web pages).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeExtract"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | Yes | MUST contain exactly one input. |
| `output` | string | Yes | MUST be `"Page[]"`. |
| `model` | string or table | No | Model identifier, model reference (see [Model References](../language/model-references.md)), or an inline [extract settings](#inline-extract-settings) table. |
| `max_page_images` | integer | No | Maximum number of page images to process. |
| `page_image_captions` | boolean | No | Whether to generate captions for page images. |
| `page_views` | boolean | No | Whether to generate page views. |
| `page_views_dpi` | integer | No | DPI for page view rendering, at least `1`. |
| `render_js` | boolean | No | Web-page extraction only: render JavaScript before fetching the page content. Honored by backends that support headless rendering. Default: `false`. |
| `include_raw_html` | boolean | No | Web-page extraction only: include the fetched HTML in each extracted `Page`'s `raw_html` field. Default: `false`. |

**Validation rules:**

- `inputs` MUST contain exactly one entry. The input concept SHOULD be `Document` or a concept that refines `Document` or `Image`.
- `output` MUST be `"Page[]"` (a variable-length list of `Page`).
- `page_views_dpi`, when set, MUST be an integer of at least `1`. No upper bound is set: an implementation bounds the pixels of the page views it draws on its own terms.
- When the document URL is a web page, PipeExtract fetches and extracts the page content. `render_js` and `include_raw_html` apply only to this case; backends that target local documents (PDFs, images) MAY ignore them.

**Example:**

```toml
[pipe.extract_cv]
type        = "PipeExtract"
description = "Extract text content from a CV PDF document"
inputs      = { cv_pdf = "Document" }
output      = "Page[]"
model       = "@default-text-from-pdf"
```

### Inline Extract Settings

When the `model` field is a table instead of a string, it defines inline model settings using the `ExtractSetting` structure:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | Yes | The model handle. |
| `max_nb_images` | integer | No | Maximum number of images to extract. Must be >= 0. |
| `image_min_size` | integer | No | Minimum image size in pixels. Must be >= 0. |
| `description` | string | No | Human-readable description of this model configuration. |

**Example — inline extract settings:**

```toml
[pipe.extract_cv]
type        = "PipeExtract"
description = "Extract text content from a CV PDF document"
inputs      = { cv_pdf = "Document" }
output      = "Page[]"
model       = { model = "gpt-4.1", max_nb_images = 10, image_min_size = 100 }
```

## Operator: PipeSearch

Searches the web using a search provider and returns structured results.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeSearch"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | No | — |
| `output` | string | Yes | MUST be `SearchResult` or a concept that refines `SearchResult`. |
| `prompt` | string | Yes | The search query template. Supports Jinja2 syntax and the `@variable` / `$variable` shorthand. |
| `model` | string or table | No | Model identifier, model reference (see [Model References](../language/model-references.md)), or an inline [search settings](#inline-search-settings) table. |
| `from_date` | string | No | Start date filter in ISO 8601 format (YYYY-MM-DD). Only return results from this date onwards. |
| `to_date` | string | No | End date filter in ISO 8601 format (YYYY-MM-DD). Only return results up to this date. |
| `include_domains` | array of strings | No | Restrict search to these domains only (e.g., `["reuters.com", "bbc.com"]`). |
| `exclude_domains` | array of strings | No | Exclude results from these domains. |

**Validation rules:**

- Every variable referenced in `prompt` MUST correspond to a declared input.
- Every declared input MUST be referenced by at least one variable in `prompt`. Unused inputs are rejected (see [Inputs Read Through Templates](#inputs-read-through-templates)).
- `output` MUST be `SearchResult` or a concept that refines `SearchResult`.

**Example:**

```toml
[pipe.search_topic]
type        = "PipeSearch"
description = "Search the web for information about a topic"
inputs      = { topic = "Text" }
output      = "SearchResult"
model       = "$standard"
prompt      = "What is $topic?"
```

**Example — with date and domain filters:**

```toml
[pipe.search_recent_from_sources]
type            = "PipeSearch"
description     = "Search specific sources for recent news"
inputs          = { topic = "Text" }
output          = "SearchResult"
model           = "$standard"
prompt          = "What are the latest developments about $topic?"
from_date       = "2026-01-01"
include_domains = ["reuters.com", "apnews.com", "bbc.com"]
```

### Inline Search Settings

When the `model` field is a table instead of a string, it defines inline model settings using the `SearchSetting` structure:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | Yes | The model handle. |
| `include_images` | boolean | No | Whether to include images in results. Default: `false`. |
| `include_inline_citations` | boolean | No | Whether to include inline citations. Default: `true`. |
| `max_results` | integer or null | No | Maximum number of results. Must be ≥ 1. |
| `description` | string | No | Human-readable description of this model configuration. |

**Example — inline search settings:**

```toml
[pipe.deep_search]
type        = "PipeSearch"
description = "Deep research on a topic"
inputs      = { topic = "Text" }
output      = "SearchResult"
prompt      = "What are the main details about $topic?"
model       = { model = "linkup-deep", include_images = false }
```

## Operator: PipeJudge

Asks a judging model one closed question, or several, about the evidence its prompt presents, and returns each verdict with whatever uncertainty the model reports: a yes or a no, one option out of a declared set, or one level on a declared scale.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeJudge"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | No | — |
| `output` | string | Yes | With `question`, the verdict native of the question's kind: `YesNo`, `Choice` or `Rating`, or a concept that refines it. With `questions`, a structured concept holding one verdict per question (see [Several Questions](#several-questions)). |
| `prompt` | string | Yes | The evidence template: what the judging model judges. Supports Jinja2 syntax and the `@variable` / `$variable` shorthand, and presents the images and documents it reads (see [the evidence](#pipejudge-evidence)). |
| `question` | string | Yes (if no `questions`) | The question template. Supports Jinja2 syntax and the `@variable` / `$variable` shorthand. |
| `questions` | table | Yes (if no `question`) | Several questions over the same evidence: each key names a question and the output field holding its verdict, and each value is a [question table](#several-questions). |
| `model` | string or table | No | Model identifier, model reference (see [Model References](../language/model-references.md)), or an inline [judgment settings](#inline-judgment-settings) table. |
| `options` | table | No | The options of a choice question: each key is an option, each value describes it. |
| `levels` | array | No | The levels of a rating question, from lowest to highest: each a string describing the level, or a [level table](#pipejudge-levels) carrying a `label`, a `description` or both. |
| `criteria` | table | No | What a yes and a no mean, for a yes/no question: a `yes` description and a `no` description, both required. |
| `threshold` | number | No | For a yes/no question, the probability of yes at or above which the verdict is yes. |

With `questions`, the fields `options`, `levels`, `criteria` and `threshold` are set on each question rather than on the pipe.

**The question's kind** is decided by which of `options` and `levels` the question declares, never by a separate field:

| The question declares | Kind | Its verdict is |
|-----------------------|------|----------------|
| neither `options` nor `levels` | yes/no | `YesNo` or a concept that refines it |
| `options` | choice | `Choice` or a concept that refines it |
| `levels` | rating | `Rating` or a concept that refines it |

**The evidence and the question.** A PipeJudge keeps what is judged apart from what is asked: `prompt` renders the evidence, and each question asks about it. The judging model sees the pipe's inputs only as `prompt` and the questions render them, so an input reaches it only through a template that reads it, and every declared input is read by `prompt` or by a question (see [Inputs Read Through Templates](#inputs-read-through-templates)). `prompt` is rendered as a PipeLLM's prompt is: a variable that reaches text is interpolated, and a variable that reaches an `Image` or a `Document`, a single value or a list, presents each file it reaches to the judging model with the rendered text, where a numbered token such as `[Image 1]` marks the place the prompt reads it. A question is plain text and presents no file; a variable it reads is interpolated, which suits a short parameter such as `"Is the message about $topic?"`. An optional input is read through a guarded reference such as `@?note`, which renders nothing when the input is absent. Whether a judging model reads images or documents is a property of the model, not of the language, so an implementation SHOULD reject, before any run, a PipeJudge whose prompt reads a file its resolved model cannot read.
{ #pipejudge-evidence }

**Rating levels.** A level is either a string, which describes it, or a level table, closed to `label` and `description`: the label names the level in a few words, and the description states the situation it stands for. Either every level of a scale carries a label or none does, and the labels of one scale are distinct, because the label is what the verdict reports. A choice needs no labels, since an option's key already names it.
{ #pipejudge-levels }

**Validation rules:**

- `prompt` MUST be set, and MUST NOT be empty.
- Exactly one of `question` and `questions` MUST be set. A pipe that sets neither is rejected, and the message SHOULD say that `prompt` holds the evidence and that the question is written in `question`.
- `question`, when set, MUST NOT be empty.
- Every variable referenced in `prompt` or in a question MUST correspond to a declared input, and every declared input MUST be read by `prompt` or by at least one question. Unread inputs are rejected (see [Inputs Read Through Templates](#inputs-read-through-templates)).
- A variable referenced in a question MUST NOT reach an `Image` or a `Document`, whether a single value or a list: only `prompt` presents files.
- A variable referenced in `prompt` or in a question MUST NOT reach an `Audio`, whether a single value or a list: the judging model reads a transcript of a recording, not the recording (see [No model listens to audio through a template](#no-model-listens-to-audio)).
- `options` and `levels` MUST NOT both be set.
- `options`, when set, MUST hold at least two options. Each key MUST be a non-empty string, and each value a string; an empty string is an option with no description.
- `levels`, when set, MUST hold at least two levels. A level's position in the array is its index, counted from `0`. A level written as a string MUST NOT be empty. A level table MUST carry `label`, `description` or both, each a non-empty string, and any other key MUST be rejected. Either every level carries a `label` or none does, and no two levels of one scale carry the same label.
- `criteria` and `threshold` MUST NOT be set beside `options` or `levels`.
- `criteria`, when set, MUST be a table carrying both `yes` and `no`, each a non-empty string, and any other key MUST be rejected. A table declaring one side is rejected, and the message SHOULD say that criteria describe both answers and suggest writing the missing side as the complement of the other.
- `threshold`, when set, MUST be a number strictly between `0` and `1`.
- With `question`, `output` MUST agree with the question's kind, per the table above, and MUST NOT carry a multiplicity suffix: the pipe produces one verdict. To judge each item of a list, map the PipeJudge over it with a [PipeBatch](#controller-pipebatch).

**The verdict.** Each verdict is a [verdict native](./native-concepts.md#verdict-natives) whose required member is always set, and whose uncertainty members are set only when the judging model reports them:

- A yes/no question produces a `YesNo`. When the model reports a probability of yes, `probability` carries it.
- A choice question produces a `Choice` whose `choice` is one of the keys of `options`, and whose `probabilities`, when present, are keyed by those same keys.
- A rating question produces a `Rating` whose `level` is an index into `levels`, and whose `probabilities`, when present, are keyed by those indices written as text. When the scale declares labels, `label` carries the label of the selected level, copied from the declaration rather than reported by the model; when it declares none, `label` is absent.

An implementation MUST NOT synthesize an uncertainty member the model did not report — no `probability` of `1` read off a bare yes, no `confidence` invented for a model that has none.

**A refusal.** A judging model may refuse to answer a question, and a refusal carries no verdict. An implementation MUST NOT turn a refusal into a verdict: no `no` read off a refused yes/no question, no first option, no lowest level. With `question`, a refused question fails the run, and the error SHOULD name the pipe and the model and suggest rewording the question or changing the evidence. With `questions`, the output field of the refused question decides (see [Several Questions](#several-questions)).

**The threshold.** When a yes/no question's model reports a probability, `yes_no` is `true` exactly when that probability is at or above the question's `threshold`, and the default threshold is `0.5`. When the model reports no probability, the threshold has nothing to apply to and the model's own verdict stands; when the question declares a `threshold`, an implementation SHOULD warn that it was not applied.

Because a `Choice`'s `choice` is a plain string, a [PipeCondition](#controller-pipecondition) routes on it directly, with one outcome per option key.

**Example — a yes/no question:**

```toml
[pipe.judge_is_urgent]
type        = "PipeJudge"
description = "Decide whether a customer message is urgent"
inputs      = { message = "Text" }
output      = "YesNo"
prompt      = """
A message from a customer:
@message
"""
question    = "Is the message urgent?"
threshold   = 0.8

[pipe.judge_is_urgent.criteria]
yes = "The sender needs an answer today, or something stops working without one"
no  = "The message can wait for the next working day"
```

**Example — a choice question:**

```toml
[pipe.route_ticket]
type        = "PipeJudge"
description = "Pick the team that should handle a ticket"
inputs      = { ticket = "Ticket" }
output      = "Choice"
prompt      = "@ticket"
question    = "Which team should handle the ticket?"

[pipe.route_ticket.options]
returns  = "Exchanges, refunds, wrong or damaged items"
shipping = "Delivery status, delays, lost packages"
billing  = "Charges, invoices, payment problems"
other    = "None of the above"
```

**Example — a rating question with labelled levels:**

```toml
[pipe.rate_severity]
type        = "PipeJudge"
description = "Rate how severe a reported issue is"
inputs      = { report = "BugReport" }
output      = "Rating"
prompt      = "@report"
question    = "How severe is the reported issue?"
levels      = [
  { label = "Cosmetic", description = "Appearance only; no lost functionality" },
  { label = "Workaround available", description = "A task fails, but another way works" },
  { label = "Fully blocked", description = "A task fails with no workaround" },
]
```

A verdict of the second level reads `level = 1` and `label = "Workaround available"`.

**Example — an image in the evidence:**

```toml
[pipe.check_damage]
type        = "PipeJudge"
description = "Check a product photo for visible damage"
inputs      = { photo = "Image", listing = "ProductListing" }
output      = "YesNo"
prompt      = """
Inspect the product in this photo: $photo
It is listed as:
@listing
"""
question    = "Does the product have visible damage, such as a crack, tear, or dent? Ignore shadows and damage to the packaging."
```

### Several Questions

A PipeJudge asks several questions about the same evidence by setting `questions` instead of `question`. Each key names a question and the field of the output that holds its verdict, and each value is a question table:

```toml
[concept.ProductInspection]
description = "What an inspection of a product photo found"

[concept.ProductInspection.structure]
damaged   = { type = "concept", concept_ref = "YesNo", description = "Whether the product is visibly damaged", required = true }
category  = { type = "concept", concept_ref = "Choice", description = "The product's category", required = true }
condition = { type = "concept", concept_ref = "Rating", description = "The product's overall condition" }

[pipe.inspect_product]
type        = "PipeJudge"
description = "Inspect a product photo"
inputs      = { photo = "Image" }
output      = "ProductInspection"
prompt      = "A product photo: $photo"

[pipe.inspect_product.questions.damaged]
question  = "Does the product have visible damage, such as a crack, tear, or dent?"
threshold = 0.7

[pipe.inspect_product.questions.category]
question = "Which category does the product belong to?"
options  = { footwear = "Shoes, boots and sandals", bags = "Handbags, backpacks and luggage", other = "Anything else" }

[pipe.inspect_product.questions.condition]
question = "What condition is the product in?"
levels   = ["Damaged beyond use", "Worn", "Like new"]
```

A question table carries the fields that the single form sets on the pipe:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `question` | string | Yes | The question template, as the single form's `question`. |
| `options` | table | No | The options of a choice question, as the single form's. |
| `levels` | array | No | The levels of a rating question, as the single form's. |
| `criteria` | table | No | What a yes and a no mean, for a yes/no question, as the single form's. |
| `threshold` | number | No | For a yes/no question, as the single form's. |

Every question is answered independently over the same evidence, and none sees another's answer. A question that depends on another's answer belongs to a later pipe in a [PipeSequence](#controller-pipesequence), which reads the earlier verdict as an input.

**Validation rules (several questions):**

- `questions` MUST hold at least one question, and each key MUST be a field name the [field name rules](#concept-structure-fields) admit.
- A question table MUST carry a non-empty `question`, and MAY carry `options`, `levels`, `criteria` and `threshold`, each under the single form's rules, the question's kind being decided by its own `options` and `levels`. Any other key MUST be rejected.
- `options`, `levels`, `criteria` and `threshold` MUST NOT be set on the pipe itself beside `questions`.
- `output` MUST be a structured concept and MUST NOT carry a multiplicity suffix. Its structure's fields MUST be exactly the question names: a field that no question answers is rejected, since nothing could fill it, and so is a question with no field to hold its verdict. Each field MUST be declared `type = "concept"`, with a `concept_ref` naming the verdict native of its question's kind or a concept that refines it.

**The verdicts and their refusals.** Each field of the output holds the verdict of the question it names, under the single form's rules for that kind. A refused question whose field is not `required` leaves that field absent, and an implementation SHOULD record the refusal where the run's trace shows it. A refused question whose field is `required` fails the run, and the error SHOULD name the question.

### Inline Judgment Settings

When the `model` field is a table instead of a string, it defines inline model settings using the `JudgmentSetting` structure:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | Yes | The model handle. |
| `description` | string | No | Human-readable description of this model configuration. |

**Example — inline judgment settings:**

```toml
[pipe.judge_is_spam]
type        = "PipeJudge"
description = "Decide whether an email is spam"
inputs      = { email = "Text" }
output      = "YesNo"
prompt      = "@email"
question    = "Is the email unsolicited bulk advertising?"
model       = { model = "verdict-small", description = "A fast model for screening" }
```

## Operator: PipeTranscribe

Turns a recording into text using a transcription model. The pipe reads exactly one `Audio` and produces either a [`Transcript`](./native-concepts.md#nativetranscript), which keeps the segments, the speakers and the times the model gives, or a plain `Text`, which keeps the words alone.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeTranscribe"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | Yes | MUST contain exactly one input: an `Audio`, or a concept that refines it. |
| `output` | string | Yes | `Transcript` or `Text`, or a concept that refines one of them. |
| `model` | string or table | No | Model identifier, model reference (see [Model References](../language/model-references.md)), or an inline [transcription settings](#inline-transcription-settings) table. |
| `language` | string | No | The language spoken in the recording, as a BCP 47 language tag such as `fr` or `en-US`. When it is absent, the model detects the language. |
| `vocabulary` | array of strings | No | Words the recording is expected to hold, such as names, products and terms of a trade, which the model is told to expect. |
| `speakers` | boolean | No | Whether the transcript must tell its speakers apart. Default: `false`. |

**Validation rules:**

- `inputs` MUST contain exactly one entry, whose concept is `Audio` or a concept that refines it, without a multiplicity suffix. To transcribe each recording of a list, map the PipeTranscribe over it with a [PipeBatch](#controller-pipebatch).
- `output` MUST be `Transcript` or `Text`, or a concept that refines one of them, and MUST NOT carry a multiplicity suffix: one recording gives one transcript.
- `language`, when set, MUST be a non-empty BCP 47 language tag.
- `vocabulary`, when set, MUST hold at least one entry, and each entry MUST be a non-empty string. It is written in the method and is not a template: `$` and `@` mean nothing in it.
- `speakers = true` MUST NOT be set when `output` is `Text` or a concept that refines it, since a plain text has nowhere to put a speaker.

**What the model can do.** Whether a model tells speakers apart, which vocabulary it takes, and which file formats and lengths of recording it reads are properties of the model, not of the language. An implementation that knows the resolved model's capabilities MUST reject, before any run, a PipeTranscribe with `speakers = true` whose model cannot tell speakers apart, and one with a `vocabulary` the model cannot take, a list longer than the model accepts included, and SHOULD report either as `model.capability_unsupported`: a method that asks for speakers never runs to receive none. An implementation that does not know the model, such as one that names a model no backend of its own serves, accepts the pipe, and the implementation that runs the step makes the same checks before it calls the model.

**Before the model is called.** A recording whose file format the resolved model cannot read, or whose length exceeds what the model accepts, MUST be refused before the model is called. The first SHOULD be reported as `input.file_type_unsupported`, and the second as `input.too_large` with the `unit` `seconds`, or `bytes` when the model's bound is the size of the file. An implementation MAY instead convert the recording to a format the model reads, and then sends the converted file in place of the original. What can be known before the call is refused before the call, so that no inference is paid for a recording the model cannot take.

**The transcript.** With a `Transcript` output, the pipe fills the native under its [rules](./native-concepts.md#transcripts): `text` holds the whole transcript, `segments` holds it in the order spoken, their `text`s concatenated with nothing between them giving `text` exactly, a model that does not split its text gives a single segment, and a recording in which nothing is said gives an empty `text` and an empty list. `language` is the language the model reports, or the one the pipe's `language` names when the model reports none, and `duration_seconds` is the length of the recording when the implementation knows it. A segment's `speaker`, `start_seconds` and `end_seconds` are set only from what the model gives, never invented. With `speakers = true`, every segment carries a `speaker` and holds the words of one speaker only: an implementation cuts the model's text at each change of speaker the model reports, and a response that leaves a segment without a speaker fails the step rather than having one invented, and SHOULD be reported as `model.speaker_missing`, naming the first segment the model left without one. With `speakers` false, the implementation does not ask the model to tell speakers apart, and a segment carries a `speaker` only when the model gives one anyway. With a `Text` output, the text is the whole transcript, the same as a `Transcript`'s `text`.

A transcription is idempotent: repeating the call after a failure yields the same work, so an implementation MAY retry it.

**Example:**

```toml
[pipe.transcribe_interview]
type        = "PipeTranscribe"
description = "Transcribe a recorded interview, telling the speakers apart"
inputs      = { interview = "Audio" }
output      = "Transcript"
language    = "fr"
vocabulary  = ["Lefèvre", "Saint-Malo"]
speakers    = true
```

**Example — the words alone:**

```toml
[pipe.transcribe_voice_note]
type        = "PipeTranscribe"
description = "Turn a voice note into text"
inputs      = { note = "Audio" }
output      = "Text"
```

### Inline Transcription Settings

When the `model` field is a table instead of a string, it defines inline model settings using the `TranscriptionSetting` structure:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | Yes | The model handle. |
| `description` | string | No | Human-readable description of this model configuration. |

**Example — inline transcription settings:**

```toml
[pipe.transcribe_call]
type        = "PipeTranscribe"
description = "Transcribe a support call"
inputs      = { call = "Audio" }
output      = "Transcript"
speakers    = true
model       = { model = "transcribe-large", description = "A model that tells speakers apart" }
```

## Operator: PipeSpeechGen

Turns a text into spoken audio using a speech generation model. The pipe carries a required `text` template over its inputs, and produces an [`Audio`](./native-concepts.md#nativeaudio) that says it is [generated speech](./native-concepts.md#generated-speech).

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeSpeechGen"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | No | — |
| `output` | string | Yes | `Audio` or a concept that refines it. |
| `text` | string | Yes | The text to speak, as a template. Supports Jinja2 syntax and the `@variable` / `$variable` shorthand. |
| `model` | string or table | No | Model identifier, model reference (see [Model References](../language/model-references.md)), or an inline [speech generation settings](#inline-speech-generation-settings) table. A preset names a model together with a voice and its settings. |
| `voice` | string | No | The voice that speaks, overriding the voice the model reference sets. |
| `speed` | number | No | The pace of speech relative to the voice's normal pace: `1` is normal, `0.5` half as fast, `2` twice as fast. |
| `output_format` | string | No | Audio file format. Values: `mp3`, `wav`, `ogg_opus`. |

**The text.** `text` is rendered with the pipe's inputs and spoken as rendered. It is plain text: no markup in it is interpreted, and its variables are rendered without a tag and as plain text, as `tag_style = "no_tag"` and `text_format = "plain"` render them, since whatever is rendered is spoken. An optional input is read through a guarded reference such as `@?note`, which renders nothing when the input is absent. Emotion, speaking style, pronunciation and translation are not settings of the pipe.

**Validation rules:**

- `text` MUST be set, and MUST NOT be empty.
- Every variable referenced in `text` MUST correspond to a declared input, and every declared input MUST be read by `text` or by [`output_filename`](#naming-produced-files). Unread inputs are rejected (see [Inputs Read Through Templates](#inputs-read-through-templates)).
- A variable referenced in `text` MUST NOT reach an `Image`, a `Document` or an `Audio`, whether a single value or a list: only text is spoken.
- `output` MUST be `Audio` or a concept that refines it, and MUST NOT carry a multiplicity suffix. To speak each text of a list, map the PipeSpeechGen over it with a [PipeBatch](#controller-pipebatch).
- `voice`, when set, MUST be a non-empty string.
- `speed`, when set, MUST be a number from `0.5` to `2`, both included.
- `output_format`, when set, MUST be one of the values above.

**What the model can do.** The voices are the model's own, and so are the file formats it writes and the length of text it takes. An implementation that holds the list of voices of the resolved model MUST reject, before any run, a `voice` that is not in it, and SHOULD report it as `model.capability_unsupported`. An implementation that holds no such list, such as one that names a model no backend of its own serves, accepts the voice unchecked, and the implementation that runs the step refuses a voice its model lacks before it calls the model. An `output_format` the model cannot write SHOULD be rejected in the same way, unless the implementation converts the model's audio to that format.

**Before the model is called.** A rendered text longer than the resolved model takes MUST be refused before the model is called, and SHOULD be reported as `pipe.prompt_too_long` with the part `speech_text`, which names the pipe rather than an input, since the limit bounds the whole rendered text, its literal words included. An implementation states the limit of a model whose own limit is a length of audio as a number of characters. A rendered text that is empty fails the step before the model is called, and SHOULD be reported as `pipe.prompt_empty` with the part `speech_text`.

**The audio.** The pipe produces an `Audio` whose `source_text` is the rendered text, exactly as the model was given it, whose `mime_type` is that of the file written, and whose `duration_seconds` is the length of the audio when the implementation knows it. With [`output_filename`](#naming-produced-files), the rendered name becomes its `filename`.

Generating speech is not idempotent, as generating an image is not: a call that fails after its request was sent may have produced and billed its audio. An implementation does not repeat such a call within the run, and reports it as `provider.outcome_unknown`.

**Example:**

```toml
[pipe.read_summary_aloud]
type        = "PipeSpeechGen"
description = "Read a meeting summary aloud"
inputs      = { summary = "Text", meeting_title = "Text" }
output      = "Audio"
text        = "Summary of $meeting_title. $summary"
model       = "$speech-narration"
speed       = 0.9
output_format   = "mp3"
output_filename = "{{ meeting_title }} - summary"
```

**Example — an explicit voice:**

```toml
[pipe.announce_delay]
type        = "PipeSpeechGen"
description = "Announce a delivery delay to a customer"
inputs      = { customer_name = "Text", new_date = "Date" }
output      = "Audio"
text        = "Hello $customer_name. Your delivery is now planned for $new_date."
voice       = "en-US-AvaNeural"
```

### Inline Speech Generation Settings

When the `model` field is a table instead of a string, it defines inline model settings using the `SpeechGenSetting` structure:

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | Yes | The model handle. |
| `voice` | string | No | The voice that speaks, a non-empty string as the pipe's `voice` is. The pipe's own `voice`, when set, overrides it. |
| `speed` | number | No | The pace of speech, as the pipe's `speed`, from `0.5` to `2`. The pipe's own `speed`, when set, overrides it. |
| `description` | string | No | Human-readable description of this model configuration. |

**Example — inline speech generation settings:**

```toml
[pipe.read_instructions]
type        = "PipeSpeechGen"
description = "Read safety instructions aloud"
inputs      = { instructions = "Text" }
output      = "Audio"
text        = "$instructions"
model       = { model = "speech-standard", voice = "en-GB-RyanNeural", speed = 0.85 }
```

## Operator: PipeCompose

Composes output by assembling data from working memory using either a template or a construct. Exactly one of `template` or `construct` MUST be provided.

### Template Mode

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeCompose"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | No | — |
| `output` | string | Yes | MUST be a single concept (no multiplicity). |
| `template` | string or table | Yes (if no `construct`) | A Jinja2 template string, or a template blueprint table with `template`, `category`, `templating_style`, and `extra_context` fields. |

When `template` is a string, it is a Jinja2 template rendered with the input variables. When `template` is a table, it MUST contain a `template` field (string) and a `category` field, and MAY contain `templating_style` and `extra_context`.

**Template shorthand syntax:**

MTHDS defines three shorthand patterns that a compliant preprocessor MUST expand before Jinja2 rendering:

| Pattern | Expansion | Description |
|---------|-----------|-------------|
| `$name` | `{{ name|format() }}` | Inline substitution with formatting. |
| `@name` | `{{ name|tag("name") }}` | Block insertion with tagging. |
| `@?name` | `{% if name %}{{ name|tag("name") }}{% endif %}` | Conditional block insertion (renders only if truthy). |

**Rules:**

- A shorthand pattern MUST NOT match when the character immediately following `$`, `@`, or `@?` is a digit (`0`–`9`). This prevents dollar amounts (e.g., `$100`) and version-like strings (e.g., `@2.0`) from being treated as variables.
- Dotted paths are supported: `$user.name`, `@doc.summary`, `@?extra.notes`. Each segment of the dotted path MUST be a valid identifier.
- When a matched name ends with a `.` (dot), the preprocessor MUST strip the trailing dot from the variable name and place it after the expanded expression (treating it as sentence punctuation).
- Raw Jinja2 syntax (`{{ }}`, `{% %}`) MUST always be accepted alongside the shorthands.

These shorthands apply to the `template` field of PipeCompose, the `template` of each field of a PipeCompose construct, nested constructs included, the `prompt` and `system_prompt` fields of PipeLLM, the `prompt` and `negative_prompt` fields of PipeImgGen, the `prompt` field of PipeSearch, the `prompt` and `question` fields of PipeJudge and the `question` of each of its `questions`, and the `text` field of PipeSpeechGen. See [Pipes — Operators: Template Mode](../language/pipes-operators.md#template-mode) for the full reference on categories and filters.

**Template blueprint fields (table form):**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `template` | string | Yes | The Jinja2 template string. |
| `category` | string | Yes | Template category. Values: `basic`, `expression`, `html`, `markdown`, `mermaid`, `llm_prompt`, `img_gen_prompt`. |
| `templating_style` | table | No | Rendering style configuration. See [Templating Style](#templating-style) below. |
| `extra_context` | table | No | Additional context variables for template rendering. |

#### Templating Style

The `templating_style` field controls how template output is formatted, particularly useful for templates that produce prompts for different LLM providers.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tag_style` | string | Yes | How variables are tagged in output. Values: `no_tag`, `ticks`, `xml`, `square_brackets`. |
| `text_format` | string | No | Output text format. Values: `plain`, `markdown`, `html`, `json`. Default: `plain`. |

**Validation rules (template mode):**

- Every variable referenced in the template MUST correspond to a declared input.
- Every declared input MUST be referenced by at least one variable in the template, or in [`output_filename`](#naming-produced-files) when the output is file-valued. Unused inputs are rejected (see [Inputs Read Through Templates](#inputs-read-through-templates)).
- `output` MUST NOT use multiplicity brackets (`[]` or `[N]`).

### Construct Mode

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeCompose"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | No | — |
| `output` | string | Yes | MUST be a single concept (no multiplicity). |
| `construct` | table | Yes (if no `template`) | A field-by-field composition blueprint. |

The `construct` table defines how each field of the output concept is composed. Each key is a field name, and the value defines the composition method:

| Value form | Method | Description |
|------------|--------|-------------|
| Literal (`string`, `integer`, `float`, `boolean`, `array`) | Fixed | The field value is the literal. |
| `{ from = "path" }` | Variable reference | The field value comes from a variable in working memory. `path` is a dotted path (e.g., `"match_analysis.score"`). |
| `{ from = "path", list_to_dict_keyed_by = "attr" }` | Variable reference with transform | Converts a list to a dict keyed by the named attribute. |
| `{ template = "..." }` | Template | The field value is rendered from a Jinja2 template string. |
| Nested table (no `from` or `template` key) | Nested construct | The field is recursively composed from a nested construct. |

**Validation rules (construct mode):**

- The root variable of every `from` path and every template variable MUST correspond to a declared input.
- Every declared input MUST be referenced by at least one `from` path or by at least one variable in a field template, nested constructs included, or in [`output_filename`](#naming-produced-files) when the output is file-valued. Unused inputs are rejected (see [Inputs Read Through Templates](#inputs-read-through-templates)).
- `from` and `template` are mutually exclusive within a single field definition.
- A `from` path whose root is an optional (`?`) input MUST NOT feed a field that is `required`, since an absent input would leave that field without a value. A construct that breaks this rule MUST be rejected, and the refusal SHOULD be reported as `method.optional_unhandled` with the site `construct_field`.
- A `from` path whose root is an optional input MUST NOT carry `list_to_dict_keyed_by`, whatever field it feeds, since the transform needs a list to convert. A construct that breaks this rule MUST be rejected, and the refusal SHOULD be reported as `method.optional_unhandled` with the site `construct_field`.
- A field template MUST guard each reference to an optional input, as every template does, with the `@?` shorthand, a `{% if %}` block or an inline conditional (see [Guarding Templates](../language/optionality.md#guarding-templates)). An unguarded reference MUST be rejected, and SHOULD be reported as `method.optional_unhandled` with the site `template`.
- A `from` path whose root is an input declared `X?[]` MUST NOT appear in a construct, whatever field it feeds, since a field cannot hold a [gap](#lists-with-gaps). A construct that breaks this rule MUST be rejected, and the refusal SHOULD be reported as `method.optional_unhandled` with the site `construct_field`. To feed the items that exist, declare the input `X[]`. A field template may read the input, under the [guards](../language/optionality.md#lists-with-gaps-in-templates) every template needs.
- The rules on optional inputs read the input's declaration: an input declared `?` is refused under them even when every run happens to supply it. They apply in a nested construct as they do at the top level, a nested field being judged against the structure of the concept its parent field names.

**A `from` path over an absent input.** An optional input lets the pipe run when its value is absent, so a `from` path may start from an input that is absent. When it does, whether the path stops at its root or goes further, the runtime MUST give the field nothing, and this is not an error: the field takes its `default_value` when it declares one, and holds no value otherwise.

With an output concept whose `destination` is `required`, whose `handling` declares a `default_value`, and whose `note`, `from_name`, `remark` and `lines_by_sku` are neither, and with `note = "Text?"`, `sender = "Sender?"` and `order = "Order?"` among the pipe's inputs:

| Construct field | Verdict |
|---|---|
| `note = { from = "note" }` | accepted: the field holds no value when `note` is absent |
| `handling = { from = "note" }` | accepted: the field takes its default when `note` is absent |
| `from_name = { from = "sender.name" }` | accepted: the field holds no value when `sender` is absent |
| `remark = { template = "{% if note %}Note: $note{% endif %}" }` | accepted: the reference is guarded |
| `destination = { from = "note" }` | refused: an optional input feeds a required field |
| `lines_by_sku = { from = "order.lines", list_to_dict_keyed_by = "sku" }` | refused: the transform has no list to convert when `order` is absent |
| `remark = { template = "Note: $note" }` | refused: an optional input read without a guard |

**Example — construct mode:**

```toml
[pipe.compose_interview_sheet]
type        = "PipeCompose"
description = "Compose the final interview sheet"
inputs      = { match_analysis = "MatchAnalysis", interview_questions = "InterviewQuestion[]" }
output      = "InterviewSheet"

[pipe.compose_interview_sheet.construct]
overall_match_score  = { from = "match_analysis.overall_match_score" }
matching_skills      = { from = "match_analysis.matching_skills" }
missing_skills       = { from = "match_analysis.missing_skills" }
questions            = { from = "interview_questions" }
```

## Controller: PipeSequence

Executes a series of steps in order. A step either runs a pipe or binds a value already in working memory to a new name, and what each step stores in working memory can be consumed by the steps after it.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeSequence"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | No | — |
| `output` | string | Yes | — |
| `steps` | array of tables | Yes | Ordered list of steps, each a pipe step or a binding step. MUST contain at least one step. |

Each step is either a **pipe step**, which runs a pipe, or a **binding step**, which binds the value at a path in working memory to a new name (see [Binding Steps](#binding-steps)). A step carrying `pipe` is a pipe step, and a step carrying `from` is a binding step. Each shape is a closed table: a pipe step carries no `from`, and a binding step carries no field of a pipe step other than `result`.

**Pipe step:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `pipe` | string | Yes | Pipe reference (bare, domain-qualified, or package-qualified). |
| `result` | string | No | Name under which the step's output is stored in working memory. It MUST take the form of a plain [input name](#input-names), as every [stored name](#stored-names) does. |
| `nb_output` | integer | No | Expected number of output items. Mutually exclusive with `multiple_output`. What the pipe gives MUST be a list or a single value as the step asks (see [A Single Value for a Declared List](#asking-a-pipe-for-another-multiplicity)). It has no effect beside `batch_over` (see [What a Batch Takes and Returns](#what-a-batch-takes-and-returns)). |
| `multiple_output` | boolean | No | Whether to expect multiple output items. Mutually exclusive with `nb_output`. Set to `true`, it asks for nothing new of a PipeCondition or a PipeSequence that already declares an open list, whose result is still compared with it. What the pipe gives MUST be a list or a single value as the step asks (see [A Single Value for a Declared List](#asking-a-pipe-for-another-multiplicity)). It has no effect beside `batch_over` (see [What a Batch Takes and Returns](#what-a-batch-takes-and-returns)). |
| `batch_over` | string | No | Working memory variable to iterate over (inline batch). Requires `batch_as`. A dotted path such as `catalog.pages` is a binding followed by a batch: the path is bound by the rules of a binding step, and the step iterates over the bound list (see [Dotted `batch_over`](#dotted-batch_over)). A plain `batch_over` MUST NOT start with the [reserved prefix](#stored-names) `_bound_`. |
| `batch_as` | string | No | Name under which each item is stored for the step's pipe during inline batch iteration. Requires `batch_over`. It MUST take the form of a plain [input name](#input-names), as every [stored name](#stored-names) does. |

**Binding step:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `from` | string | Yes | The path to bind: a name in working memory, followed by zero or more field names, separated by dots (see [Path Grammar](#path-grammar)). |
| `result` | string | Yes | Name under which the bound value is stored in working memory. It MUST take the form of a plain [input name](#input-names), as every [stored name](#stored-names) does, so it is never dotted. A binding step whose `result` breaks the form is rejected as `method.binding_step_invalid`. |

**Validation rules:**

- `steps` MUST contain at least one entry.
- `nb_output` and `multiple_output` MUST NOT both be set on the same step.
- `batch_over` and `batch_as` MUST either both be present or both be absent.
- `batch_over` and `batch_as` MUST NOT be the same value.
- A dotted `batch_over` MUST follow the [path grammar](#path-grammar), or the step is rejected as `method.binding_step_invalid`, and its walk MUST derive a list (see [Dotted `batch_over`](#dotted-batch_over)).
- A step MUST carry exactly one of `pipe` and `from`. A step carrying both is rejected as `method.binding_step_invalid`. A step carrying neither, such as `{ result = "x" }`, is neither a pipe step nor a binding step, and the schema rejects it as `method.schema_violation`, since no sharper code names it.
- A binding step MUST carry `result`, and MUST NOT carry `nb_output`, `multiple_output`, `batch_over` or `batch_as`, or the step is rejected as `method.binding_step_invalid`.
- A binding step's `result` MUST take the form of a plain [input name](#input-names), or the step is rejected as `method.binding_step_invalid`.
- A binding step's `from` MUST follow the [path grammar](#path-grammar), or the step is rejected as `method.binding_step_invalid`, and its path MUST be walkable through the declared structures, or the step is rejected as `method.field_path_unresolved` (see [The Concept of the Result](#the-concept-of-the-result)).
- A pipe step's `result` and `batch_as` MUST take the form of a plain [input name](#input-names), or the step is rejected as `method.identifier_invalid` (see [Stored Names](#stored-names)).
- A pipe step's plain `batch_over` MUST NOT start with the reserved prefix `_bound_`, or the step is rejected as `method.identifier_invalid` (see [Stored Names](#stored-names)).
- The multiplicity of `output` MUST fit the multiplicity of what the last step gives. A pipe step gives what its pipe declares as its output, with the multiplicity the step's `nb_output` or `multiple_output` asks for when it carries one, a pipe step carrying `batch_over` gives an open list, a pipe declaring `X?[]` gives an open list too, and a binding step gives the concept and multiplicity [its path derives](#the-concept-of-the-result). A sequence breaking the rule is rejected before any run, and a compliant implementation SHOULD report the refusal as `method.output_multiplicity_mismatch`, whose `pipe` is the sequence. The table gives what fits, `X` standing for any concept, `Anything` and `Dynamic` included, since the rule compares multiplicities only:

    | The sequence declares | The last step gives |
    |---|---|
    | a single `X` | a single value |
    | `X[]` | a list, open or of a fixed count, or a single value, which becomes a list of one item within the limits of [A Single Value for a Declared List](#a-single-value-for-a-declared-list) |
    | `X[N]` | a list of the same count `N` |

- A sequence declaring `X?[]` takes what one declaring `X[]` takes. When its last step gives a list that may hold failed items, the sequence MUST declare `X?[]`, or is rejected as `method.optional_unhandled` with the site `sequence_step` (see [Lists With Gaps](#declaring-a-list-that-may-hold-failed-items)).
- A pipe step carrying `batch_over` is a batch: its pipe MUST declare the input named by `batch_as` as one value, and the step's result is typed as one open list, which may have gaps (see [What a Batch Takes and Returns](#what-a-batch-takes-and-returns)).

**Example:**

```toml
[pipe.process_document]
type        = "PipeSequence"
description = "Full document processing pipeline"
inputs      = { document = "Document" }
output      = "AnalysisResult"
steps = [
    { pipe = "extract_pages", result = "pages" },
    { pipe = "analyze_content", result = "analysis" },
    { pipe = "generate_summary", result = "summary" },
]
```

### Binding Steps

A binding step binds the value at a path in working memory to a new name, so that the steps after it can read one field of a larger value, or the same value under another name, without a pipe written to do it:

```toml
[concept.Invoice]
description = "An invoice received from a supplier"

[concept.Invoice.structure]
supplier_name = { type = "text", description = "The supplier's name", required = true }
total         = { type = "number", description = "The total amount due", required = true }

[pipe.review_invoice]
type        = "PipeSequence"
description = "Decide whether an invoice needs a manager's approval"
inputs      = { invoice = "Invoice" }
output      = "YesNo"
steps = [
    { from = "invoice.total", result = "total_amount" },
    { pipe = "judge_large_amount", result = "needs_approval" },
]

[pipe.judge_large_amount]
type        = "PipeJudge"
description = "Decide whether an amount needs a manager's approval"
inputs      = { total_amount = "Number" }
output      = "YesNo"
prompt      = "An invoice total: $total_amount"
question    = "Is the total large enough to need a manager's approval?"
```

The first step binds the invoice's `total` field under the name `total_amount`, as a `Number`, and the judge declares exactly that input. The judge's signature names a whole concept, a `Number`, so it can judge any amount, and the sequence, which knows the invoice's concept, picks the field at the call site. The judge's prompt presents the amount, and the judging model sees nothing else of the invoice.

Binding steps live in a PipeSequence's `steps` only. A binding orders a value before the steps that read it, and only a sequence has an order: a [PipeParallel](#controller-pipeparallel) branch is always a pipe step, and a value its branches need is bound by a sequence step before the parallel. PipeCondition and PipeBatch have no steps.

#### Path Grammar

`from` is a path. Its first segment, the root, names a value in working memory: an input of the sequence or the `result` of an earlier step. Each following segment, zero or more, names a field of the value the path has reached. Segments are separated by single dots, and each segment MUST be an identifier: a letter followed by letters, digits and underscores, matching `[A-Za-z][A-Za-z0-9_]*`. A segment therefore never starts with an underscore, which marks private names. Subscripts (`lines[0]`), expressions and whitespace are not part of the grammar: a path names fields, and anything computed is a pipe's job. A `from` that breaks the grammar is rejected as `method.binding_step_invalid`.

A path with no dot is a bare name, which binds a renamed copy of the whole value (see [A Bare Name Binds a Renamed Copy](#a-bare-name-binds-a-renamed-copy)).

#### The Concept of the Result

The result's concept is derived statically, before any run, by walking the path through declared structures. The walk starts from the root's concept and multiplicity as the sequence knows them at the binding step, which are those of the latest value stored under the root's name before that step, in step order:

- When one or more earlier steps stored a value under the root's name, the root takes the concept and multiplicity of the most recent of them, whether that is a pipe step's output (a list when the step batches or asks for several outputs), the result of a branch of a PipeParallel step with `add_each_output`, or the result of an earlier binding step.
- Only when no earlier step stored a value under that name does the root take the concept and multiplicity that the sequence's own `inputs` declare for it.

A step that stores its result under the name of a sequence input therefore replaces that input for every later binding step, which walks from the concept of the replacement, not from the one the input declares. The walk then reads one segment at a time, finding the field the segment names in the structure of the concept it stands on:

| The segment names a field declared as | The walk continues into, or the result is |
|---|---|
| `type = "concept"`, `concept_ref = X` | `X`, whose structure the next segment walks |
| `type = "list"`, `item_type = "concept"`, `item_concept_ref = X` | `X`, crossing a list (see [Lists Map and Flatten](#lists-map-and-flatten)) |
| `type = "text"`, or `choices` | `native.Text`, a leaf |
| `type = "number"` or `type = "integer"` | `native.Number`, a leaf |
| `type = "boolean"` | `native.YesNo`, a leaf |
| `type = "date"` or `type = "datetime"` | `native.Date`, a leaf, since a `Date` carries a calendar date with an optional time of day |
| `type = "time"` | `native.Time`, a leaf |
| `type = "list"` with any other `item_type` | the native concept that `item_type` gives by the rows above, a leaf, crossing a list |
| `type = "dict"` | `native.JSON`, a leaf |

The walk reads only the concept references the structures declare. A field the table above calls a leaf holds a plain value, which has no fields of its own, so the walk always ends on it, whatever native concept it derives. A native concept reached through a concept reference is walked through its [pinned definition](./native-concepts.md), so `page.page_view` is a `native.Image` and `page.page_view.caption` is a `native.Text`. The exceptions are the natives whose pinned definition holds a single value itself, which are leaves wherever the walk reaches them. A concept that [refines](#concept-refinement) another is walked through the structure it inherits. The walk never infers a concept from the shape of a value: several concepts can share one structure, and only the declaration says which of them a field holds.

**A native that holds a single value is a leaf wherever it is reached.** A native concept whose pinned definition holds one value itself, rather than parts of it, is a leaf for the walk, and so is any concept that refines one: a path never enters it. In the pinned set, these natives are `Text`, whose value is `text`, `Number`, whose value is `number`, `Time`, whose value is `time`, and `JSON`, whose value is `json_obj`. `Text` and `JSON` may hold that value [stored](./native-concepts.md#stored-values) rather than inline, through `url` and the fields that describe it, and those fields are not parts of the value either, so `from = "note.url"` is rejected exactly as `from = "note.text"` is. How the walk reached the concept makes no difference: a field declared `type = "number"` and a field declared `type = "concept"` with `concept_ref = "native.Number"` both derive `native.Number`, and both end the walk. A path may end on such a concept, but no segment may follow it: `from = "note.text"`, over a `note` holding a `Text`, is rejected as `method.field_path_unresolved`, and so is `from = "invoice.total.number"` over the invoice above, whether `Invoice` declares `total` as a number field or as a reference to `native.Number`. Every other native that has a structure, such as `YesNo`, `Date`, `Image`, `Html` or `Page`, carries several values and is walked through its pinned definition when a concept reference leads to it.

**A plain field stays a leaf even when its native has several fields.** A `boolean` field derives `native.YesNo` and a `date` field derives `native.Date`, both natives with several fields, yet the walk ends on the field itself. This makes the walk asymmetric, and the asymmetry is intended. Over an invoice declaring a boolean field `paid`, the one-step path `from = "invoice.paid.probability"` is rejected as `method.field_path_unresolved` before any run. Binding `invoice.paid` first, with `{ from = "invoice.paid", result = "paid" }`, stores a `YesNo` carrying only the field's value, and a later step's `from = "paid.probability"` then validates, because its walk starts from a `YesNo` and follows its pinned definition. A plain boolean carries no probability, so that later step records an absence at run time.

When the walk crosses no list, the result is a single value of the concept the walk ends on. When it crosses at least one list, the result is a variable-length list of that concept, `X[]`. A bare name has no segment to walk, and its result takes the root's concept and multiplicity unchanged. A step that reads the result is checked against the derived concept and multiplicity exactly as it would be against a pipe's output. A binding step that ends the sequence is checked against the sequence's `output` as a pipe step ending it is, so a single result fulfils an `output` declared as an open list, and the sequence then gives a list of one item (see [A Single Value for a Declared List](#a-single-value-for-a-declared-list)).

The walk refuses the path, and the step is rejected as `method.field_path_unresolved`, when:

- a segment names no field of the structure it walks;
- a segment follows a leaf: a field the table above calls a leaf, or, however the walk reached it, a native whose pinned definition holds a single value itself, such as `Text`, `Number`, `Time` or `JSON`, or any concept that refines one of them;
- a segment follows a `dict` field, or a `list` field with no `item_type`;
- a segment walks a concept that has no structure, which is any concept declared with neither a `structure` nor `refines`, any of the [structureless natives](./native-concepts.md#reading-the-definitions) `Dynamic`, `Anything` and `Composite`, and any concept that refines one of them;
- the path ends on a `list` field with no `item_type`, whose items have no concept to derive.

The diagnostic names the segment that failed and lists the fields that were available at that point, so that a typo can be repaired from the message alone.

#### Lists Map and Flatten

When the walk crosses a list, whether the root is a list or a field along the path is one, the rest of the path is applied to every item. Every list crossed is flattened into one, so the result is always a single list, never a list of lists. Wherever a segment holds nothing, on one item or on a single value before the first list is reached, that part of the path contributes no items: such items are left out, and so are the [gaps](#lists-with-gaps) of every list the walk crosses, whatever their reason, so the result never has gaps. An empty list is a valid result, and a list result is never absent.

- `pages.page_view`, over `pages` holding `Page[]`, gives `Image[]`, one image per page that has a page view.
- `order.lines.amount`, where `lines` is a list of `OrderLine` and each line declares a number field `amount`, gives `Number[]`.
- `visuals.caption`, over `visuals` holding `Image?[]`, gives `Text[]`, one caption per image that exists and has one.
- `shipments.parcels`, over `shipments` holding `Shipment[]` whose `parcels` field is a list of `Parcel`, gives one flat `Parcel[]`.

#### Absence

A binding step introduces no new kind of absence: like a pipe's output under the [optionality model](../language/optionality.md#runtime-behavior), a single result is either a value or a recorded absence, and a list result is never absent.

- **The root is absent.** The root is read like a plain input, so the binding step lifts the way a pipe with an absent plain input does: a single result is recorded as a skipped absence, with provenance pointing to the root's absence. A list result is an empty list instead, since a plural slot is never absent.
- **The path reaches nothing.** When the result is a single value and a segment holds nothing, at the leaf or at any segment before it (`invoice.scan.url` on an invoice with no `scan`), the result is a recorded absence whose provenance names the segment that held nothing. This is not an error. A stored value is not nothing: a path ending on the `inner_html` of an `Html` stored at `url` binds that markup. When the result is a list, the [list rule](#lists-map-and-flatten) applies instead.
- **Statically,** a single result may be absent when its root may be absent, judged from the same latest value stored under the root's name that gives the root its concept (see [The Concept of the Result](#the-concept-of-the-result)), or when its path walks a field that may hold nothing, meaning one that is not `required` and has no `default_value`. Structure fields default to `required = false`, so most single-value bindings may be absent unless the concept marks the field required, which is correct, since the data may lack the field. The one exception is the inline value field of a native whose value may be [stored](./native-concepts.md#stored-values), `Html`'s `inner_html`: a compliant `Html` always holds its markup, inline or at `url`, so walking `inner_html` does not by itself make a result maybe-absent. A list result is never considered maybe-absent.

What follows is the existing machinery: a step reading the result through a plain input lifts when it is absent, a step reading it through an optional (`?`) input runs and guards the read, and a sequence whose output can be absent MUST declare its output `?` or `??`.

#### The Value Is a Copy

The result is a new value holding a deep copy of the value at the path, taken when the step runs. It is never an alias of the root: a later step that stores a new value under the root's name, or anything that changes the root's content, leaves the bound value as it was, and a change to the bound value leaves the root as it was. The whole value at the path is copied, every field of a concept included, never field by field, so a bound `Image` keeps its `caption` and every other field it holds.

A leaf holding a plain value is stored as its derived native concept, with the value in that concept's pinned field: a text field's string becomes a `Text` whose `text` is the string, a number or an integer becomes a `Number`, a boolean a `YesNo`, a date a `Date`, a datetime a `Date` carrying both its date and its time of day, a time a `Time`, and a dict a `JSON`. The new value has its own identity, and the binding step is its producer wherever an implementation records which step produced a value.

#### A Bare Name Binds a Renamed Copy

A path with no field segment binds a deep copy of the whole value under a new name, with the same concept and multiplicity. A list keeps its [gaps](#lists-with-gaps):

```toml
steps = [
    { from = "departure_board", result = "board" },
    { pipe = "announce_delays", result = "announcement" },
]
```

Working memory matches a pipe's inputs by name, so this is how a sequence hands a value to a pipe whose input has another name: here `announce_delays` declares `board`, and the sequence holds the value as `departure_board`.

#### Dotted `batch_over`

A pipe step whose `batch_over` is a dotted path is a binding followed by a batch. `{ pipe = "describe_view", batch_over = "pages.page_view", batch_as = "page_view" }` behaves exactly as a binding step of `pages.page_view` under a private name starting with the [reserved prefix](#stored-names) `_bound_`, which no other step can read, followed by the same pipe step with `batch_over` naming that private name. The path follows every rule of a binding step. Its root takes the concept and multiplicity of the latest value stored under its name before the step, in step order, and those the sequence's `inputs` declare only when no earlier step stored that name (see [The Concept of the Result](#the-concept-of-the-result)). Its concept is derived by the same walk, it maps and flattens across lists, so a dotted path over a list of catalogs iterates over the pages of all of them, and it lifts and records absences the same way. The path leaves out the gaps of the lists it crosses, so the batch has a slot for each item bound, not for each item of the root.

A dotted `batch_over` MUST bind a list: its walk MUST cross at least one list, whether the root is a list, a field along the path is one, or the path ends on a list field. A dotted `batch_over` whose walk derives a single value, such as `batch_over = "invoice.supplier_name"` over the invoice above, is rejected before any run, and an implementation reports it the way it reports a `batch_over` naming a value that is not a list. A dotted `batch_over` that breaks the [path grammar](#path-grammar), such as `a..b` or `pages[0].x`, is rejected as `method.binding_step_invalid`, as a binding step's `from` would be.

A dotted `batch_over` binds, and only a sequence's steps can bind, so a [PipeParallel](#controller-pipeparallel) branch MUST NOT carry one: a branch whose `batch_over` is a dotted path is rejected as `method.binding_step_invalid`, which the schema catches, exactly as a binding step placed in a branch is. A plain `batch_over` on a branch is unaffected. A branch that needs to iterate over a list held in a field gets it from the calling sequence, which binds the field in a step before the PipeParallel step, so that the branch's plain `batch_over` names the bound list.

#### Stored Names

A **stored name** is a name under which a step stores a value in working memory: a pipe step's `result`, the `result` of a [PipeParallel](#controller-pipeparallel) branch, the `batch_as` of a pipe step or a branch, under which each item of the batch is stored for the pipe that the step or branch runs, a [PipeBatch](#controller-pipebatch)'s `input_item_name`, under which each item is stored for its branch pipe, and a binding step's `result`.

**Every stored name MUST take the form of a plain [input name](#input-names)**, matching `[a-z][a-z0-9_]*`. A step stores a value for a later step to read, and an input reads a stored value only under a plain name, so a stored name takes the form of an input name and every value a step stores can be read by an input. A name in any other form, such as `Pages` or `a.b`, would store a value that no input can read. A step such as `{ pipe = "extract_pages", result = "Pages" }` is rejected, which the schema catches, and a compliant implementation SHOULD report the refusal as `method.identifier_invalid`, the code it reports for an input name that breaks the same form. A binding step's `result` is a stored name held to this rule like the others, and a binding step that breaks it is rejected as `method.binding_step_invalid` instead, since that code reports every fault of a binding step's own shape.

**Names starting with `_bound_` are reserved** for the private names under which an implementation binds a dotted `batch_over`. A plain input name starts with a letter, so no stored name can take the prefix: a step such as `{ pipe = "extract_pages", result = "_bound_pages" }` breaks the form above and is refused for it. A plain `batch_over` reads a name in working memory rather than storing one, and it MUST NOT start with `_bound_` either, so that no step reads a value an implementation bound under a private name: a step such as `{ pipe = "describe_page", batch_over = "_bound_pages", batch_as = "page" }` is rejected, which the schema catches, and a compliant implementation SHOULD report the refusal as `method.identifier_invalid`. The reservation keeps every name an author writes apart from the names an implementation binds, wherever in a run's working memory the two might meet.

#### Validation Surface

A compliant implementation SHOULD report a binding step's own faults, and a stored name or a plain `batch_over` that breaks the rules of [Stored Names](#stored-names), under these codes of the [core error registry](error-registry.md), each linked to its page:

| Code | Fault | Caught by |
|------|-------|-----------|
| [`method.binding_step_invalid`](../errors/method/binding_step_invalid.md) | A step carrying both `pipe` and `from`; a binding step lacking `result` or carrying `nb_output`, `multiple_output`, `batch_over` or `batch_as`; a binding step whose `result` is not a plain [input name](#input-names); a `from` that breaks the [path grammar](#path-grammar); a dotted `batch_over` that breaks the path grammar; a binding step in a PipeParallel's `branches`; a dotted `batch_over` in a PipeParallel's `branches`. | The schema. |
| [`method.field_path_unresolved`](../errors/method/field_path_unresolved.md) | A path the declared structures cannot walk, under the refusals listed in [The Concept of the Result](#the-concept-of-the-result). | Validation of the bundle, which reads the concepts' structures, before any run. |
| [`method.identifier_invalid`](../errors/method/identifier_invalid.md) | A pipe step's or a PipeParallel branch's `result` or `batch_as`, or a PipeBatch's `input_item_name`, that does not take the form of a plain [input name](#input-names), such as `Pages`, `a.b` or `_bound_pages`; a pipe step's or a branch's plain `batch_over` starting with the reserved prefix `_bound_` (see [Stored Names](#stored-names)). | The schema. |

A binding step can also cause faults that are not its own, and an implementation reports each of them the way it reports the same fault caused by a pipe step: a root that is neither an input of the sequence nor stored by an earlier step, whose diagnostic asks for the concept whose structure holds the path; a step that reads the result through an input declaring a concept or multiplicity incompatible with the ones the binding derives; a binding step ending the sequence whose derived concept or multiplicity does not fit the sequence's declared `output`, under the validation rules of [PipeSequence](#controller-pipesequence); and a dotted `batch_over` whose walk derives a single value, which is reported as a `batch_over` naming a value that is not a list. A maybe-absent result escaping a sequence whose output is a single value declared neither `?` nor `??` is `method.optional_unhandled`, as [Optionality](../language/optionality.md#validation-surface) defines it, while one ending a sequence whose output is a list [does not fulfil that list](#a-single-value-for-a-declared-list) and is `method.output_multiplicity_mismatch`.

## Controller: PipeParallel

Executes multiple sub-pipes concurrently. Each branch operates independently, then the branch results are combined into the pipe's declared `output`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeParallel"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | No | — |
| `output` | string | Yes | Combined output concept. MUST be `Composite` or a structured concept whose fields match branch `result` names. MUST NOT use multiplicity. |
| `branches` | array of tables | Yes | List of pipe steps to execute concurrently. |
| `add_each_output` | boolean | No | If `true`, each branch's output is individually added to working memory under its `result` name. Default: `false`. |

**Validation rules:**

- `branches` MUST contain at least one entry.
- `output` MUST be `Composite` or a structured concept.
- `output` MUST NOT use multiplicity brackets (`[]` or `[N]`).
- For structured output, required fields MUST be produced by matching branch `result` names and branch output concepts MUST be compatible with the corresponding fields.
- For structured output, a branch whose list [may hold failed items](#which-lists-may-have-gaps) MUST NOT feed a field, required or not, or the pipe is rejected as `method.optional_unhandled` with the site `parallel_branch`: a field cannot hold a gap, and leaving the item out would hide its failure. To repair such a method, declare the output `Composite` and set `add_each_output`, and assemble the structure in a later step, such as a PipeCompose that declares the list `X[]` and so reads the items that exist. A list that may have ordinary gaps feeds the field without them, as [Lists With Gaps](#where-gaps-are-left-out) defines.
- For `Composite` output, a branch's list keeps its gaps, whatever their reason.
- `add_each_output` controls only whether branch results are also exposed individually in working memory. It does not control the main output. A list stored this way keeps its gaps.
- Each branch is a pipe step, in the format of a [PipeSequence](#controller-pipesequence) pipe step. A branch MUST NOT be a binding step: a branch carrying `from` is rejected as `method.binding_step_invalid`, and a value the branches need is bound by a sequence step before the parallel.
- A branch MUST NOT carry a dotted `batch_over`, which is a binding followed by a batch (see [Dotted `batch_over`](#dotted-batch_over)): such a branch is rejected as `method.binding_step_invalid`, while a plain `batch_over` on a branch is unaffected.
- A branch's `result` and `batch_as` MUST take the form of a plain [input name](#input-names), and its plain `batch_over` MUST NOT start with the reserved prefix `_bound_`, or the branch is rejected as `method.identifier_invalid`, as a sequence's pipe step is (see [Stored Names](#stored-names)).
- A branch carrying `batch_over` is a batch, held to the same rules as a sequence's: its pipe MUST declare the input named by `batch_as` as one value, and the branch's result is typed as one open list, which may have gaps (see [What a Batch Takes and Returns](#what-a-batch-takes-and-returns)).

**Example:**

```toml
[pipe.extract_documents]
type        = "PipeParallel"
description = "Extract text from both CV and job offer concurrently"
inputs      = { cv_pdf = "Document", job_offer_pdf = "Document" }
output      = "Composite"
add_each_output = true
branches = [
    { pipe = "extract_cv", result = "cv_pages" },
    { pipe = "extract_job_offer", result = "job_offer_pages" },
]
```

## Controller: PipeCondition

Routes execution to different pipes based on an evaluated condition.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeCondition"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | No | — |
| `output` | string | Yes | — |
| `expression_template` | string | Conditional | A Jinja2 template that evaluates to a string matching an outcome key. Exactly one of `expression_template` or `expression` MUST be provided. |
| `expression` | string | Conditional | A static expression string. Exactly one of `expression_template` or `expression` MUST be provided. |
| `outcomes` | table | Yes | Maps outcome strings to pipe references, each written as a string or as an [outcome table](#outcome-labels). MUST have at least one entry. |
| `default_outcome` | string or table | Yes | The pipe reference (or special outcome) to use when no outcome key matches, written as a string or as an [outcome table](#outcome-labels). |
| `add_alias_from_expression_to` | string | No | If set, stores the evaluated expression value in working memory under this name. |

**Special outcomes:**

Certain string values in `outcomes` values and `default_outcome` have special meaning and are not treated as pipe references:

| Value | Meaning |
|-------|---------|
| `"fail"` | Abort execution with an error. |
| `"continue"` | Skip this branch and continue without executing a sub-pipe. |

**Validation rules:**

- The multiplicity of `output` MUST fit the multiplicity that each pipe the condition can run declares for its own output: the pipe of every `outcomes` value and the pipe of `default_outcome`, whether written as a string or as an [outcome table](#outcome-labels). A condition breaking the rule is rejected before any run, and a compliant implementation SHOULD report the refusal as `method.output_multiplicity_mismatch`, whose `pipe` is the condition. The table gives what fits, `X` standing for any concept, since the rule compares multiplicities only, and `X[1]` being a single output as everywhere in the standard:

    | The condition declares | Each pipe it can run declares |
    |---|---|
    | a single `X` | a single output |
    | `X[]`, `Anything[]` and `Dynamic[]` included | a list, open or of a fixed count, or a single output, which becomes a list of one item within the limits of [A Single Value for a Declared List](#a-single-value-for-a-declared-list) |
    | `X[N]` | a list of the same count `N` |
    | a single `Anything` or `Dynamic` | any output, single or list |

- A condition declaring `X?[]` takes what one declaring `X[]` takes. A condition that can run a pipe declaring `X?[]` MUST declare `X?[]` itself, or a single `Anything` or `Dynamic`, or is rejected as `method.optional_unhandled` with the site `condition` (see [Lists With Gaps](#declaring-a-list-that-may-hold-failed-items)).

- The special outcomes `"fail"` and `"continue"` run no pipe, so the rule above does not compare them. The presence markers `?` and `??` play no part in the comparison, except that a single output that may be absent never fulfils a list.
- A condition that can resolve to `"continue"` MUST declare its output `?` or `??`, or is rejected as `method.optional_unhandled` (see [Optionality](../language/optionality.md#controllers-under-absence)). Since a list [is never absent](#concept-references-in-inputs-and-output), a condition whose pipes give lists cannot also resolve to `"continue"`, except under a single `Anything` or `Dynamic` carrying one, such as `Anything?`. To repair such a condition, declare its output as an open list, `X[]`, and route the no-op case to a pipe that returns an empty list.

**Example:**

```toml
[pipe.route_by_document_type]
type                = "PipeCondition"
description         = "Route processing based on document type"
inputs              = { doc_request = "DocumentRequest" }
output              = "Text?"
expression_template = "{{ doc_request.document_type }}"
default_outcome     = "continue"

[pipe.route_by_document_type.outcomes]
technical = "process_technical"
business  = "process_business"
legal     = "process_legal"
```

### Outcome Labels

An outcome is a code, and a person following a run reads it better in words. An outcome may be written as an **outcome table**, which carries its pipe reference beside the same words a [choice option](#choice-options) carries:

```toml
[pipe.route_by_risk]
type                = "PipeCondition"
description         = "Route a contract by the risk its first reading found"
inputs              = { triage = "legal.Triage" }
output              = "legal.Review"
expression_template = "{{ triage.risk }}"
default_outcome     = { pipe = "standard_check", label = "Standard check" }

[pipe.route_by_risk.outcomes]
high = { pipe = "detailed_check", label = "Detailed check", description = "A lawyer-grade review of every clause", tone = "caution" }
low  = "standard_check"
```

A run of `route_by_risk` that takes the `high` outcome reads "Detailed check" rather than `high` or `detailed_check`.

| Key | Type | Required | Description |
|---|---|---|---|
| `pipe` | string | Yes | The pipe reference, or the special outcome `"fail"` or `"continue"`, exactly as the string form writes it. |
| `label` | string | No | The outcome's name for people. |
| `description` | string | No | What taking the outcome means. |
| `tone` | string | No | How the outcome reads to a person: `positive`, `caution`, `negative` or `neutral`, as a [choice option's](#choice-options) tone reads. |

An outcome table declares exactly what its `pipe` string declares, and the words beside it are presentation: they change neither which outcome matches nor what it runs. `"detailed_check"` and `{ pipe = "detailed_check" }` are the same outcome. The table is allowed as an `outcomes` value and as `default_outcome`, the outcome that runs when no key matches.

**Validation rules for outcome tables:**

- An outcome table MUST carry `pipe`, a pipe reference or special outcome valid where the string form is. It MAY carry `label` and `description`, each a non-empty string, and `tone`, one of the four tones. Any other key MUST be rejected, and SHOULD be reported as `method.schema_violation`.
- No two outcomes of one PipeCondition, its `default_outcome` included, carry the same `label`.

| Declaration | Verdict |
|---|---|
| `high = { pipe = "detailed_check", label = "Detailed check" }` | accepted |
| `default_outcome = { pipe = "continue", label = "No check needed" }` | accepted |
| `high = { label = "Detailed check" }` | refused: an outcome table carries `pipe` |
| `high = { pipe = "detailed_check", tone = "red" }` | refused: `red` is not a tone |
| `high = { pipe = "detailed_check", icon = "warning" }` | refused: `icon` is not a key of an outcome table |
| two outcomes both labelled `"Check"` | refused: two outcomes share a label |

## Controller: PipeBatch

Maps a single pipe over each item in a list input, producing a list output.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | `"PipeBatch"` | Yes | — |
| `description` | string | Yes | — |
| `inputs` | table | Yes | MUST include an entry whose name matches `input_list_name`. |
| `output` | string | Yes | An open list, `X[]` or `X?[]`, of the concept the branch pipe gives. |
| `branch_pipe_code` | string | Yes | The pipe reference to invoke for each item. |
| `input_list_name` | string | Yes | The name of the input that contains the list to iterate over: a plain [input name](#input-names). |
| `input_item_name` | string | Yes | The name under which each individual item is passed to the branch pipe. It MUST take the form of a plain [input name](#input-names), as every [stored name](#stored-names) does. |

**Validation rules:**

- `input_list_name` MUST be a plain [input name](#input-names). A compliant implementation MUST reject a dotted name such as `catalog.pages`, as it rejects a dotted input name, and SHOULD report the refusal as `method.identifier_invalid`. To map a pipe over a list held in a field, the PipeBatch declares the list itself as its input (`pages = "Page[]"`, with `input_list_name = "pages"`), and the calling sequence hands the field to it under that name with a binding step (`{ from = "catalog.pages", result = "pages" }`, see [Binding Steps](#binding-steps)).
- `input_list_name` MUST exist as a key in `inputs`.
- `input_item_name` MUST NOT be empty.
- `input_item_name` MUST NOT equal `input_list_name`.
- `input_item_name` MUST NOT equal any key in `inputs`.
- `input_item_name` MUST take the form of a plain [input name](#input-names), or the pipe is rejected as `method.identifier_invalid` (see [Stored Names](#stored-names)).
- The branch pipe MUST declare the input named by `input_item_name` as one value (see [What a Batch Takes and Returns](#what-a-batch-takes-and-returns)).
- The input named by `input_list_name` MUST be declared as a list, `X[]`, `X?[]` or `X[N]`, whose concept the branch pipe accepts as its item: the concept it declares for `input_item_name`, or one that refines it. A PipeBatch whose list input is a single value, or holds another concept, is rejected before any run, and a compliant implementation SHOULD report the refusal as `method.input_concept_mismatch`.
- `output` MUST be an open list, `X[]` or `X?[]`, where `X` is the concept the branch pipe declares as its output, or one that concept refines. A single value and a fixed count are rejected before any run, even when the list input has a fixed count, since the length of the result is known only once the batch has run, and a compliant implementation SHOULD report the refusal as `method.output_multiplicity_mismatch`. An open list of any other concept is rejected before any run too, and SHOULD be reported as `method.output_concept_mismatch`.
- When the result of the batch [may hold failed items](#which-lists-may-have-gaps), as it does when the branch pipe declares `X??`, `output` MUST be `X?[]`, or the pipe is rejected as `method.optional_unhandled` with the site `batch_result`.
- In the rules above on concepts, an item or an `output` declared as `Anything` or `Dynamic` accepts any concept, and a list input or a branch pipe's output declared as `Dynamic` is accepted whatever concept is expected, since its own is known only when the batch runs. The rules on lists and counts hold for both.

**Example:**

```toml
[pipe.batch_generate_jokes]
type             = "PipeBatch"
description      = "Generate a joke for each topic"
inputs           = { topics = "Topic[]" }
output           = "Joke[]"
branch_pipe_code = "generate_joke"
input_list_name  = "topics"
input_item_name  = "topic"
```

### What a Batch Takes and Returns

A **batch** runs one pipe, the batched pipe, once per item of a list, and gathers the results into one list. It takes three forms, and the rules of this section hold for all of them: a PipeBatch, a [PipeSequence](#controller-pipesequence) step carrying `batch_over`, and a [PipeParallel](#controller-pipeparallel) branch carrying `batch_over`. The **batch item** is the input under which the batched pipe receives each item, named by `input_item_name` or `batch_as`.

**The batch item is one value.** The batched pipe MUST declare the batch item as a single value, since each run receives one item of the list. A batched pipe declaring it as a list, `X[]` or `X[N]`, whatever the concept, is rejected before any run, and a compliant implementation SHOULD report the refusal as `method.input_concept_mismatch`. To repair such a method, declare the item as one value, or batch a PipeSequence that takes one item and does the whole work for it. A batched pipe that does not declare the batch item among its `inputs` at all is rejected before any run too, and a compliant implementation SHOULD report the refusal as `method.wiring_invalid`.

**The result is typed as one open list.** When the batched pipe declares a single output, `X`, `X?` or `X??`, the batch returns a list with one slot per item of the batched list, in its order. A slot holds the value the item's run gave, or a [gap](#lists-with-gaps) when the run gave none. When the batched pipe declares a list, `X[]`, `X?[]` or `X[N]`, the batch joins the lists its runs return into one open list, `X?[]` when the pipe declares `X?[]` and `X[]` otherwise, in the order of the batched list and, within each run's list, in the order the pipe gave. In that case the result is never a list of lists, as when a path [crosses a list](#lists-map-and-flatten), and a fixed count does not survive: a batch over a pipe declaring `Text[3]` returns a `Text[]`.

| The batched pipe declares | The batch returns |
|---|---|
| `Joke` | `Joke[]`, one joke per item, or a gap for an item whose run was skipped |
| `Joke?` or `Joke??` | a list of one slot per item, which holds a joke or a gap |
| `Page[]` | `Page[]`, the pages of every item, in order |
| `Page?[]` | `Page?[]`, the pages and the gaps of every item, in order |
| `Text[3]` | `Text[]`, the texts of every item, in order |

[Which lists may have gaps](#which-lists-may-have-gaps) states when validation takes a batch's result for a list with gaps.

- Whether the runs' results are joined follows from the output the batched pipe declares, never from the value a run returns. A pipe declaring a single `Anything` or `Dynamic` contributes one item per run, even when the value it returns is a list, which then stays one item of the result.
- A batched PipeCondition or PipeSequence that declares an open list gives a list on every run, a single value that [fulfils its output](#a-single-value-for-a-declared-list) having become a list of one item, so the batch joins its lists like any others.
- A run that returns a single value where the batched pipe declares a list fails: the value never becomes one item of the result. A compliant implementation SHOULD report the failure as `pipe.output_multiplicity`, located at the batched pipe, with `declared` as `list` and `produced` as `single`.
- A run that returns a list where the batched pipe declares a single value fails too, unless the pipe declares `Anything` or `Dynamic`: the list is neither joined into the result nor kept as one item of it. A compliant implementation SHOULD report the failure as `pipe.output_multiplicity`, located at the batched pipe, with `declared` as `single` and `produced` as `list`.
- A step's or a branch's `nb_output` and `multiple_output` have no effect beside `batch_over`: they are accepted, and each run gives what the batched pipe declares. To ask for a count per item, declare it on the batched pipe, as `Text[3]`.
- A run of a pipe declaring a list that returns an empty list adds nothing to the result. A skipped run of such a pipe gives an empty list too, so it leaves no gap, even when a tolerated failure is why it was skipped: the reason stays in the run's trace. To keep one slot per item, have the batched pipe return one value of a concept that holds the list.
- The result itself is never absent: it is an empty list when the batched list is empty.
- As everywhere in the standard, `X[1]` is a single value, so it is accepted as a batch item and contributes one item as an output.

#### Batching a List With Gaps

A batch over a list with gaps runs its pipe for the gaps as well, so that several batches in a row keep the same positions from the first list to the last. The run of a gap reads its batch item as an absent value, whose absence is the gap, and the input's marker decides, as it does for [any absent value](../language/optionality.md#runtime-behavior):

- A plain input skips the pipe. When the pipe gives one value, its slot holds a gap of the kind `skipped` whose `upstream` is the earlier gap. When it gives a list, the run adds nothing to the result.
- An optional input, `?`, lets the pipe run, and it gives what it can without the item.
- A force input, `!`, fails the run of that item.

#### Items That Fail

The rules here concern a batched pipe that gives one value. An item **failed** when its slot holds a gap due to a failure of its own: the failure happened during the item's run, and is not one the run was given, as the absence of its item or of another value it reads. A failure that no pipe tolerated is not an item's gap: it fails the batch, as it does everywhere else. A batched pipe that gives a list is always in that case, since a list cannot be declared `??`. So in a batch whose pipe runs a batch of its own and gives its list, an item whose inner batch fails, as it does when a quota is spent before any of its items succeeded, fails the outer batch too, and nothing of it is kept. To keep the other items, have the batched pipe give one structure declared `??` (see [Batches Inside Batches](../language/optionality.md#batches-inside-batches)).

**A batch whose every item failed fails.** When at least one item failed, and no other item gave a value or ended with an ordinary gap of its own, the batch MUST fail with the problem of the first failed item, in the order of the list. A slot that holds a gap because of an absence its run was given counts neither way, and so does a slot the batch never started. An empty list still gives an empty list.

| The slots of a batch | The batch |
|---|---|
| a value, a failure | gives a list with a gap |
| a failure, nothing to give | gives a list with two gaps |
| a failure, a failure | fails with the problem of the first |
| a failure, an item skipped because of an earlier gap | fails with the problem of the first |
| an item skipped because of an earlier gap, another one | gives a list with two gaps, since no item failed |

**A batch stops when what its items draw on is spent.** The [error registry](./error-registry.md#codes-that-stop-a-batch) marks with `stops_batch` the codes that say so, such as that of a spent quota, since a later item drawing on the same quota would be refused too. When an item failed with such a code:

- The runtime MUST NOT start another item of that batch.
- It MUST let the items already running finish, and keep what they give.
- It MUST fill the slot of each item it never started with a gap of the kind [`not_attempted`](./cli-io-contract.md#a-gap-in-a-list).

The rule on a batch whose every item failed then applies, so a quota spent on the first item fails the batch with that problem, unless an item that was already running gives a value or ends with an ordinary gap of its own. The rule reads the code alone, so it holds even when a later item would not have drawn on the same quota, as when the batched pipe is a PipeCondition that sends some items to another provider. No runtime can tell before it runs an item. A method that wants each provider's items to go on without the other's runs one batch per provider. An item that gave a value in spite of such a failure, tolerated further down, did not fail and stops nothing.

#### Keeping the Results of an Item Together

A method that needs the results of each item kept together batches a PipeSequence that does the whole work for one item, or has the batched pipe return one value of a concept that holds the group.

## Pipe Reference Syntax

Every location in a `.mthds` file that references another pipe supports three forms:

| Form | Syntax | Example | Resolution |
|------|--------|---------|------------|
| Bare | `pipe_code` | `"extract_clause"` | Resolved within the current bundle and its domain. |
| Domain-qualified | `domain.pipe_code` | `"legal.contracts.extract_clause"` | Resolved within the named domain of the current package. |
| Package-qualified | `alias->domain.pipe_code` | `"docproc->extraction.extract_text"` | Resolved in the named domain of the dependency identified by the alias. |

Pipe references appear in:

- `steps[].pipe` (PipeSequence)
- `branches[].pipe` (PipeParallel)
- `outcomes` values (PipeCondition), or the `pipe` of an [outcome table](#outcome-labels)
- `default_outcome` (PipeCondition), or the `pipe` of its outcome table
- `branch_pipe_code` (PipeBatch)

Pipe *definitions* (the `[pipe.<pipe_code>]` table keys) are always bare `snake_case` names. Namespacing applies only to pipe *references*.

## Concept Reference Syntax

Every location that references a concept supports three forms, symmetric with pipe references:

| Form | Syntax | Example | Resolution |
|------|--------|---------|------------|
| Bare | `ConceptCode` | `"ContractClause"` | Resolved in order: native concepts → current bundle → same domain. |
| Domain-qualified | `domain.ConceptCode` | `"legal.contracts.NonCompeteClause"` | Resolved within the named domain of the current package. |
| Package-qualified | `alias->domain.ConceptCode` | `"acme->legal.ContractClause"` | Resolved in the named domain of the dependency identified by the alias. |

The disambiguation between concepts and pipes in a domain-qualified reference relies on casing:

- `snake_case` final segment → pipe code
- `PascalCase` final segment → concept code

Concept references appear in:

- `inputs` values — the string form, or the `concept` key of the [expanded form](#input-slot-declarations)
- `output`
- `refines`
- `concept_ref` and `item_concept_ref` in structure field blueprints

## Complete Bundle Example

```toml
domain      = "joke_generation"
description = "Generating one-liner jokes from topics"
main_pipe   = "generate_jokes_from_topics"

[concept.Topic]
description = "A subject or theme that can be used as the basis for a joke."
refines     = "Text"

[concept.Joke]
description = "A humorous one-liner intended to make people laugh."
refines     = "Text"

[pipe.generate_jokes_from_topics]
type        = "PipeSequence"
description = "Generate 3 joke topics and create a joke for each"
output      = "Joke[]"
steps = [
    { pipe = "generate_topics", result = "topics" },
    { pipe = "batch_generate_jokes", result = "jokes" },
]

[pipe.generate_topics]
type   = "PipeLLM"
description = "Generate 3 distinct topics suitable for jokes"
output = "Topic[3]"
prompt = "Generate 3 distinct and varied topics for crafting one-liner jokes."

[pipe.batch_generate_jokes]
type             = "PipeBatch"
description      = "Generate a joke for each topic"
inputs           = { topics = "Topic[]" }
output           = "Joke[]"
branch_pipe_code = "generate_joke"
input_list_name  = "topics"
input_item_name  = "topic"

[pipe.generate_joke]
type        = "PipeLLM"
description = "Write a clever one-liner joke about the given topic"
inputs      = { topic = "Topic" }
output      = "Joke"
prompt      = "Write a clever one-liner joke about $topic. Be concise and witty."
```
