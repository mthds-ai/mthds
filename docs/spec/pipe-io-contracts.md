---
description: "Formal specification of pipe I/O contracts — the per-pipe map of declared input and output slots, each with its concept, presence, multiplicity and JSON Schema."
---

# Pipe I/O Contracts

A **pipe I/O contract** states, for one pipe, exactly what a caller must supply and what the pipe resolves to: for each declared input, the concept it expects, whether it may be omitted, how many items it takes, and the JSON Schema its content must satisfy; for the output, the concept it produces, whether it may be absent, and how many items it is.

```json
{
  "legal.summarize_contract": {
    "inputs": {
      "contract": {
        "concept_ref": "legal.Contract",
        "presence": "plain",
        "multiplicity": "single",
        "item_count": null,
        "json_schema": { "type": "object", "properties": { "url": { "type": "string" }, "mime_type": { "type": "string" } }, "required": ["url"] }
      },
      "instructions": {
        "concept_ref": "native.Text",
        "presence": "optional",
        "multiplicity": "single",
        "item_count": null,
        "json_schema": {
          "type": "object",
          "properties": {
            "text": { "type": "string" },
            "url": { "type": "string" },
            "size": { "type": "integer" },
            "mime_type": { "type": "string" },
            "preview": { "type": "string" }
          }
        }
      }
    },
    "output": {
      "concept_ref": "legal.Summary",
      "presence": "plain",
      "multiplicity": "single",
      "item_count": null,
      "optional": false
    }
  }
}
```

The contract is a projection of the library, not a second declaration of it. Everything it states is already in the `.mthds` source — `summarize_contract` declares `contract = "legal.Contract"` and `instructions = "Text?"`, and `legal.Contract` refines `native.Document` — and the contract makes it explicit, fully qualified, and machine-readable in one place, so a caller assembling a payload, a tool registry building a function signature, and a form renderer choosing controls all read one artifact rather than three interpretations of the source.

Pipe I/O contracts are a **recommended extension field** of the [HTTP Runner Protocol](./protocol.md#validating-a-bundle)'s validate response, where they ride the field name `pipe_io_contracts`. They are equally derivable offline from a resolved library, with no server involved; the protocol carriage is one way to obtain them, not what they are.

## Specification Status

This document specifies an artifact implementations already produce. What it adds is **ownership**: until now the shape was defined only by its producers, and this page makes it standard-owned so that independent implementations agree on it by conformance rather than by imitation. Where a rule below names behavior an implementation has not yet realized, it is the forward contract that implementation is brought into conformance with — the same convention [Library Crate Format](./library-crate.md#specification-status) uses. The `json_schema` slot's *content* — how a concept projects onto JSON Schema — is not fixed by this document beyond the rules in [The input schema](#the-input-schema); that projection follows the concept model of [.mthds File Format](./mthds-format.md#concept-definitions).

## The Map

The artifact is a map from **namespaced pipe reference** to one contract object:

- Keys are fully-qualified `pipe_ref`s (`domain_path.pipe_code`), the same identity convention the [library crate](./library-crate.md#crate-structure) keys pipes by. A bare or same-domain-implicit key MUST NOT appear.
- Every pipe in the resolved library has an entry, including a [contract-only pipe signature](./mthds-format.md#contract-only-pipe-signatures) — a signature's declared contract is exactly what it exists to state, and a consumer building against a method still under construction reads it like any other.
- A pipe with no declared inputs carries `"inputs": {}`. An empty input map is a stated fact, never an omitted member.

Each entry is an object with two members, both required: `inputs` (a map from input name to an [input contract](#the-input-contract)) and `output` (one [output contract](#the-output-contract)).

The `inputs` member is a **map, and deliberately contracts no order**. Where an ordered view of a pipe's inputs is needed — a form, a rendered signature — that order is stated by the [input-form descriptor](./input-form-descriptor.md), which is keyed by the same `pipe_ref` set.

## The Input Contract

One entry per declared input slot, keyed by the authored [input name](./mthds-format.md#input-names), which is always a plain name.

| Member | Type | Required | Meaning |
|--------|------|----------|---------|
| `concept_ref` | string | Yes | The fully-qualified concept the slot expects, **with any multiplicity suffix stripped** — a `Concept[]` slot names `Concept`. Plurality is stated by `multiplicity`, never by this member. |
| `presence` | `"plain"` \| `"optional"` \| `"force"` | Yes | The authored [presence marker](#presence), verbatim. |
| `multiplicity` | `"single"` \| `"variable"` \| `"fixed"` | Yes | How many items the slot takes (see [Multiplicity and item count](#multiplicity-and-item-count)). |
| `item_count` | integer or `null` | Yes | The exact item count, non-`null` exactly when `multiplicity` is `"fixed"`. |
| `optional_items` | `true` | No | Present, as `true`, exactly when the slot is authored `Concept?[]`: an item of the list may be absent (see [Items that may be absent](#items-that-may-be-absent)). |
| `json_schema` | object | Yes | The JSON Schema the slot's content must satisfy (see [The input schema](#the-input-schema)). |

### Presence

`presence` carries the authored marker as written. On an input it is **three-valued**, so that `!` survives:

| `presence` | Authored as | Means |
|------------|-------------|-------|
| `"plain"` | no marker | The caller must supply the slot. |
| `"optional"` | `?` | The caller may omit the slot; the pipe handles the absence itself. |
| `"force"` | `!` | The caller must supply the slot, and the author has asserted so explicitly. |

The marker `??` MUST NOT appear on an input, so its word, `"tolerant"`, is reported only by an [output](#output-presence).

`plain` and `force` are the same requirement on the caller and differ only in what the author asserted. The distinction is kept on the wire because it is a fact lint and graph surfaces read, and a producer flattening it to a boolean destroys it for every consumer at once. A consumer that only needs "may this be absent?" answers it as `presence == "optional"`, and is well advised to answer it in exactly one place: that is what keeps a marker a later version of the standard adds from meaning one thing on one of its surfaces and something else on another.

The vocabulary is the [crate's materialized presence](./library-crate.md#5-materialize-defaults-and-multiplicity): normalization makes each slot's marker explicit, and this artifact reports it.

`presence` speaks of the slot as a whole. Because [a list as a whole is never absent](./mthds-format.md#concept-references-in-inputs-and-output), a slot whose `multiplicity` is `"variable"` or `"fixed"` always reports `presence: "plain"`, one authored `Concept?[]` included: the marker before the brackets speaks of the items, and `optional_items` reports it.

### Multiplicity and item count

`multiplicity` and `item_count` are a **pair**, and they are read together:

| Authored | `multiplicity` | `item_count` |
|----------|----------------|--------------|
| `Concept` | `"single"` | `null` |
| `Concept[]` | `"variable"` | `null` |
| `Concept?[]` | `"variable"` | `null` |
| `Concept[N]`, N ≥ 2 | `"fixed"` | `N` |
| `Concept[1]` | `"single"` | `null` |

`Concept[1]` is **single** — one item, no list framing — because [the language says so](./mthds-format.md#concept-references-in-inputs-and-output), not because this artifact chose to collapse it: a count of one is a way of writing `Concept`, so a `"fixed"` count on this wire is always greater than one and a `[1]` slot's `json_schema` is the element schema with no array wrapper. The crate's [normalization step 5](./library-crate.md#5-materialize-defaults-and-multiplicity) materializes the same rule; this artifact reports it rather than re-deriving it.

`item_count` is **always on the wire**, `null` off the fixed arm. Both form descriptors — the [input-form](./input-form-descriptor.md#structured-multiplicity) and the [output-form](./output-form-descriptor.md#plurality-is-on-the-descriptor-never-on-the-concept) — make the opposite choice and omit the slot entirely when it does not apply; the two artifacts differ deliberately, and each states its own rule so that neither is guessed from the other.

### Items that may be absent

`optional_items` says whether the list may have [gaps](./mthds-format.md#lists-with-gaps), items that are missing and keep their place. It is `true` exactly when the slot is authored `Concept?[]`, so never beside a `multiplicity` other than `"variable"`, and it is **written only then**. A producer MUST leave the member out of every other slot, never writing it as `false`, and a consumer MUST read a contract without it as `false`:

- On an **input**, `true` means that the pipe reads the gaps of the list it is given, and that a caller may send some. A list without the member takes a value for every item.
- On an **output**, `true` means that a successful run may give a list with gaps, each written as an [absence document](./cli-io-contract.md#a-gap-in-a-list) in the slot of the missing item. A consumer tests every entry for one before it reads the entry as a value. In a list without the member, every entry is a value.

A slot whose `multiplicity` is `"single"` never carries the member, which says nothing of what its value holds. A single `Anything` or `Dynamic` may itself be a list, [gaps included](./mthds-format.md#what-a-reader-of-gaps-receives), so a consumer that opens one tests its entries as well.

It is a member of its own because `presence` and `optional` ask whether the slot may be absent as a whole, which a list never is. It also differs from `item_count`, which every contract carries, `null` when it does not apply. `optional_items` joined a format already in use, and these are [closed shapes](#strictness): as a required member, it would make every contract generated before it invalid, and every contract generated after it unreadable to a consumer that does not know it, for methods whose lists have no gap. Left out, it changes nothing for them, and only a slot authored `Concept?[]` asks for a producer and a consumer that know it. The form descriptors write [their own `optional_items`](./input-form-descriptor.md#structured-multiplicity) by the same rule.

### The input schema

`json_schema` is a JSON Schema document describing the slot's **content** — what the caller puts in the slot, not the slot's envelope. The rules below bind it; everything else about the projection follows the concept model and the producer's chosen schema dialect.

**A plural slot's schema is an array wrapper.** When `multiplicity` is `"variable"` or `"fixed"`, the schema is `{"type": "array", "items": <the element schema>}` — the element schema being exactly what the same concept would carry at `"single"`. On the **fixed** arm, and only there, the wrapper additionally carries `minItems` and `maxItems`, both equal to `item_count`:

```json
{
  "concept_ref": "legal.Clause",
  "presence": "plain",
  "multiplicity": "fixed",
  "item_count": 3,
  "json_schema": {
    "type": "array",
    "items": { "type": "object", "properties": { "text": { "type": "string" } }, "required": ["text"] },
    "minItems": 3,
    "maxItems": 3
  }
}
```

Stating the count as schema keywords rather than only as `item_count` is what lets an unmodified JSON Schema validator enforce it: a consumer checking a payload runs the schema and gets the count checked for free, without restating a number the contract already carries. A `"variable"` slot carries neither keyword — the language cannot declare a minimum on a variable list, so an empty array is a conforming value.

**The items of a list with gaps are a value or an absence document.** When `optional_items` is `true`, `items` accepts either: it is `{"anyOf": [<the element schema>, <the schema of an absence document>]}`, in that order, the second being the one below.

```json
{
  "concept_ref": "legal.Clause",
  "presence": "plain",
  "multiplicity": "variable",
  "item_count": null,
  "optional_items": true,
  "json_schema": {
    "type": "array",
    "items": {
      "anyOf": [
        { "type": "object", "properties": { "text": { "type": "string" } }, "required": ["text"] },
        {
          "type": "object",
          "properties": {
            "_absent": { "const": true },
            "variable_name": { "type": "string" },
            "kind": { "type": "string" },
            "reason": { "type": "string" }
          },
          "required": ["_absent", "variable_name", "kind", "reason"]
        }
      ]
    }
  }
}
```

That schema states the members every [absence document](./cli-io-contract.md#the-absence-document) has, and leaves the others to the page that defines them. An element schema that forbids no unknown member may accept an absence document too, so a consumer never decides from the branch that matched: it tests `_absent`. In any other slot, the schema makes no mention of absences, so one whose element forbids no unknown member may let through an absence document that the runtime then refuses. A consumer checking a payload before sending it looks for `_absent` itself in a list whose contract carries no `optional_items`.

**Contract facts project into the schema.** Every [constraint](./mthds-format.md#contract-facts) a site declares, on a structure field the schema describes or on the input slot itself, appears in the schema as the keyword JSON Schema names for it, so that an unmodified validator enforces it, except `file_formats`, which has no such keyword and stays out of the schema, as stated below the table:

| Contract fact | JSON Schema keyword |
|---|---|
| `minimum`, `maximum` | `minimum`, `maximum` |
| `exclusive_minimum`, `exclusive_maximum` | `exclusiveMinimum`, `exclusiveMaximum` |
| `min_length`, `max_length` | `minLength`, `maxLength` |
| `pattern` | `pattern` |
| `format` | `format` |
| the option values of `choices` | `enum`, holding the values only |
| `examples` | `examples` |

A slot's facts constrain the value its concept carries, so they project onto that value's property — the `text` of a `Text`, the `number` of a `Number` — and, on a plural slot, onto each item, which in a list with gaps means the element schema and never the absence document. `examples` are the exception: on a slot whose concept is date-valued, such as `native.Date`, each example, a TOML date or date-time, projects onto the concept's object as its content, `{ "date": "2026-07-07" }` for a date and `{ "date": "2026-07-07", "time": "09:30:00+02:00" }` for a date-time, the `time` member present only for a date-time, its offset as authored. `format` is an annotation to a validator that is not told to assert formats, so a consumer validating a payload with this schema turns format assertion on, as a compliant runtime always does. `file_formats` is a constraint without a JSON Schema keyword: a file value may carry no `mime_type`, and a media type is compared ignoring case and parameters, so a schema could neither state nor check it faithfully. It does not project into the schema; a runtime checks it as [File Formats](./mthds-format.md#file-formats) states, and a consumer reads it from the [form descriptors](./input-form-descriptor.md#contract-facts-on-a-descriptor). `unit`, `aggregate`, and an option's `label`, `description` and `tone` constrain nothing: a producer MAY carry them as annotations, such as an option's label as the `title` of a `const`, provided the values the schema accepts are exactly the option values, and a consumer MUST NOT depend on an annotation for them, reading them from the [form descriptors](./input-form-descriptor.md#contract-facts-on-a-descriptor) instead.

**Concept identity is read from `concept_ref`, never from the schema.** A producer MAY carry the concept's identity or description inside the schema document (as `title`, `description`, or a dialect-specific annotation), and consumers MUST NOT depend on it: `concept_ref` is the authoritative statement, and a consumer sniffing identity out of schema shape or annotations is doing exactly what this artifact exists to make unnecessary.

## The Output Contract

One object per pipe, describing what the pipe resolves to.

| Member | Type | Required | Meaning |
|--------|------|----------|---------|
| `concept_ref` | string | Yes | The fully-qualified concept the pipe produces, multiplicity suffix stripped. |
| `multiplicity` | `"single"` \| `"variable"` \| `"fixed"` | Yes | How many items the pipe resolves to; the same three values and the same `[1]`-is-single rule as an input. |
| `item_count` | integer or `null` | Yes | The exact item count, non-`null` exactly when `multiplicity` is `"fixed"`. |
| `presence` | `"plain"` \| `"optional"` \| `"tolerant"` | Yes | The authored [presence marker](#output-presence), verbatim. |
| `optional_items` | `true` | No | Present, as `true`, exactly when the slot is authored `Concept?[]`: an item of the list may be absent (see [Items that may be absent](#items-that-may-be-absent)). |
| `optional` | boolean | Yes | Whether a successful run may leave the output absent, a recorded absence standing in place of a value: `true` exactly when `presence` is not `"plain"`. |

### Output presence

| `presence` | Authored as | Means |
|------------|-------------|-------|
| `"plain"` | no marker | A successful run gives a value. |
| `"optional"` | `?` | A successful run may leave the output absent. |
| `"tolerant"` | `??` | A successful run may leave the output absent, and does so when the pipe fails with a failure that [`??` tolerates](./mthds-format.md#tolerating-a-failure). |

**The two sides share the word `presence` and not its values, and this is the one thing to know about the output contract.** That is the language: [`!` MUST NOT appear on `output`](./mthds-format.md#concept-references-in-inputs-and-output), because a force marker is a use-site assertion about an input, and `??` MUST NOT appear on an input, because the failure it tolerates is that of the pipe giving the value. An output is therefore never `"force"`, and an input never `"tolerant"`. As on an input, a slot whose `multiplicity` is `"variable"` or `"fixed"` always reports `"plain"`, and `optional` is then `false`: whether its items may be absent is [`optional_items`](#items-that-may-be-absent).

`optional` answers the question most consumers have, whether they must expect an absence, so that each of them need not list the markers that allow one. A producer derives it from `presence` and never states the two apart. `optional: true` means a **successful** run may leave the output absent — a recorded absence, per [Optionality](../language/optionality.md#runtime-behavior), which a run's result carries as an [absence document](./cli-io-contract.md#the-absence-document) — not that the run may fail. No output member carries a schema: an output contract states identity and shape-of-plurality, and the payload a run actually produces is the run's own result.

What the output *is* — its kind, its nesting, the fields of its structure in declared order — is stated by the [output-form descriptor](./output-form-descriptor.md), the presentation view over this same output and the twin of the input-form descriptor. It is keyed by the same `pipe_ref` set, so a consumer holding both never has to match them up, and this contract stays byte-stable whatever presenting a result requires.

## Strictness

Every object this document defines — a contract entry, an input contract, an output contract — is a **closed shape**. A producer MUST NOT emit a member this version of the standard does not define, and a consumer MAY reject one. An unrecognized member is version drift, and catching it where a payload is parsed is more useful than discovering it three layers later.

This is the deliberate opposite of the [protocol's extension policy](./protocol.md#extension-policy), which keeps the validate *report* extension-open: an implementation may add fields to the report — that is how this artifact reached the report in the first place — but it may not add members inside the artifact and still call it a pipe I/O contract. The report is the envelope and grows; the artifact is the contract and does not.

Growth happens through the standard: a new member is a minor version, and an implementation built against this version may refuse a payload from a later one rather than silently discard what it does not understand.

## Derivation Requirements

- **Derived from the resolved library.** Every fact the contract states is authored: the concept references, the presence markers, the multiplicity. A [normalized library crate](./library-crate.md) is a sufficient input — it is fully qualified, natives are materialized, and presence and multiplicity are explicit — so a consumer holding a crate can derive the contracts with a JSON parser and nothing else, exactly as the [sufficiency guarantee](./library-crate.md#sufficiency-guarantee) promises.
- **Deterministic.** The same library yields the same contracts. Nothing in the artifact depends on the environment, the request, or the order bundles were loaded in.
- **One derivation, every surface.** An implementation that reports contracts from more than one path — an in-process validation and a remote worker, say — MUST derive them through one shared derivation, so the artifact cannot differ by which backend answered.

## Non-Goals

- **Not a payload validator's replacement.** The contract *carries* the schema; it does not restate what the schema says. A machine consumer validates a payload with `json_schema` and an ordinary JSON Schema validator, which checks every constraint but two. An absence document can pass it where [no item may be absent](#the-input-schema), or with a member missing, and a file's [`file_formats`](./mthds-format.md#file-formats) are not in the schema, so a consumer that checks them before sending a file reads them from the [form descriptors](./input-form-descriptor.md#contract-facts-on-a-descriptor), and the runtime checks them when it reads the file.
- **No presentation.** Field order, labels, controls, and grouping are not here. That is the job of the [input-form descriptor](./input-form-descriptor.md) on the input side and of the [output-form descriptor](./output-form-descriptor.md) on the output side, and they exist so that this artifact stays byte-stable whatever a renderer needs.
- **No execution semantics.** What a pipe *does* with an absent optional input, how a controller behaves under absence, and what a run costs are outside this artifact.
- **No run state.** A contract describes a pipe, not an invocation.

## Relationship to Other Specifications

- [.mthds File Format](./mthds-format.md) defines the `inputs` and `output` declarations this artifact projects, including the multiplicity-and-presence suffix grammar.
- [Library Crate Format](./library-crate.md) defines the resolved library the contracts derive from, and the normalization that makes presence and multiplicity explicit.
- [Input-Form Descriptor](./input-form-descriptor.md) is the presentation view over the same pipes, keyed by the same `pipe_ref` set, and reads `json_schema` from here for its `unknown` escape hatch.
- [Output-Form Descriptor](./output-form-descriptor.md) is the presentation view over the same pipes' outputs, keyed by the same `pipe_ref` set, and states what this artifact's `output` resolves to in the node vocabulary the input-form descriptor owns.
- [HTTP Runner Protocol](./protocol.md#validating-a-bundle) carries the artifact as a recommended extension field of the validate response.
- [Optionality](../language/optionality.md) and [Multiplicity](../language/multiplicity.md) are the language-level pages behind `presence` and `multiplicity`.
