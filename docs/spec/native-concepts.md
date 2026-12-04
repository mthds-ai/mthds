---
description: "Normative, version-pinned definitions of the MTHDS native concepts — the exact blueprint form every implementation materializes, hashes, and projects."
---

# Native Concept Definitions

Native concepts are the built-in vocabulary of the MTHDS standard: always available in every bundle, never declared by authors. This page pins their **normative definitions** — the exact blueprint form of each native concept, expressed in the same structure language authors use for their own concepts (see [Concept Structure Fields](./mthds-format.md#concept-structure-fields)).

These definitions are **pinned per MTHDS standard version**. The set below was pinned at MTHDS `10.0.0`, and is normative for every standard version from `10.0.0` until a later version pins a new one: an implementation of standard version `V` materializes the pinned set of the greatest version less than or equal to `V` (see [Versioning](./versioning.md#the-pinned-native-set-under-one-number)). Any change to a definition — a field added, a type changed, a description reworded — is a change to the standard, [bumps the standard version](./versioning.md#what-bumps-the-standard-version), and re-pins the set at that version. An implementation MUST NOT derive these definitions from its own runtime types (reflection over internal classes makes one implementation's quirks the de-facto standard); it materializes them by **lookup into this pinned set**.

Three consequences follow:

- **Crate materialization is a copy, not a computation.** When a [library crate](./library-crate.md) expands native concepts ([normalization step 4](./library-crate.md#4-expand-native-concepts)), each referenced native is materialized into `concepts` as the `native.<Code>` concept object equivalent to its definition below. The crate's `mthds_version` records which pinned set was used.
- **Fingerprints byte-agree across implementations.** Because the materialized form derives from this page rather than from any implementation's internals, two independent implementations normalizing the same library produce the same materialized natives — and therefore the same [fingerprint](./library-crate.md#fingerprint). Every part of a definition participates in the hash, including field `description` strings.
- **Some definitions reference other definitions.** `native.TextAndImages` references `native.Text` and `native.Image`; `native.Page` references `native.TextAndImages` and `native.Image`; `native.SearchResult` references `native.Document`; `native.Transcript` references `native.TranscriptSegment`. Every other definition in the pinned set is a leaf, and the graph is acyclic, so materializing a native into a crate pulls in at most two further hops and always terminates. A crate MUST carry that whole transitive closure — materializing `native.Page` without `native.TextAndImages`, `native.Image`, and `native.Text` produces a crate that is not closed ([normalization step 4](./library-crate.md#4-expand-native-concepts)).

## Reading the Definitions

Each definition is written in authored TOML form. In a crate, the same definition appears as the JSON concept object keyed `native.<Code>`: the `description`, and the `structure` table with one field blueprint per field, exactly as pinned — field order preserved, `required` explicit only where `true` (the default is `false`). Materialized natives carry no `source` field: they originate from this page, not from a file in the closure. The preserved field order governs the crate's *emitted encodings*; the [fingerprint](./library-crate.md#fingerprint) is computed separately over the canonicalized (key-sorted) hash payload, per the crate spec's canonicalization rules.

Three natives are **structureless by design**: their shape is intentionally open, so they carry a `description` and no `structure`. A consumer treats them per the [sufficiency guarantee](./library-crate.md#sufficiency-guarantee): surface the openness (an opaque, pass-through type), never invent a shape.

One reserved marker: `value_type = "Any"` on a `dict` field declares the value type **unspecified** — the values are arbitrary; a consumer surfaces this as declared imprecision (e.g. `dict[str, Any]` with a caveat), never as a guessed value shape.

## The Pinned Set — Pinned at MTHDS 10.0.0

### native.Dynamic

Structureless by design — a dynamically-typed value whose shape is determined at runtime.

```toml
[concept.Dynamic]
description = "A dynamic concept"
```

### native.Text

```toml
[concept.Text]
description = "A text"

[concept.Text.structure]
text = { type = "text", description = "The text" }
url = { type = "text", description = "The URL of the stored text: a storage URI, an HTTP(S) URL, or a base64 data URL" }
size = { type = "integer", description = "The length of the stored text, in bytes as stored" }
mime_type = { type = "text", description = "The MIME type of the stored text: text/plain or text/markdown" }
preview = { type = "text", description = "The first few hundred characters of the stored text, always its true start" }
```

A `Text` carries its value in one of two forms: **inline**, in `text`, or **stored**, at `url`. A compliant value carries exactly one of `text` and `url`, never both and never neither. `size`, `mime_type` and `preview` describe a stored value and accompany `url` only, each optional beside it: `size` is the stored text's length in bytes, `mime_type` is `text/plain` or `text/markdown`, and `preview` is the first few hundred characters of the text, always its true start and never a summary, so that a reader can show or describe a stored text without fetching it. An inline value carries none of the three. The bytes stored at `url` MUST be the value encoded in UTF-8, whatever charset transport metadata such as an HTTP `Content-Type` or a data URL's parameters claims: `size` counts those UTF-8 bytes, and `preview` is the start of their decoded text.
{ #stored-values }

The two forms carry the same value: the text stored at `url` is the value itself, and a runtime that reads the value, to render it into a prompt, to bind a path to it or to compare it, reads it from there. Which form a value takes is a matter of transport, never of meaning, so a method behaves the same whichever form its values arrive in, and a producer may choose the stored form for a large value and the inline form for a small one. As with `Image`'s `width` and `height`, these rules constrain values, not the blueprint: the structure language has no cross-field form, so a consumer projecting this definition emits independently optional fields, and a validating runtime is what enforces the rules.

### native.Image

```toml
[concept.Image]
description = "An image"

[concept.Image.structure]
url = { type = "text", required = true, description = "The image URL: a storage URI, an HTTP(S) URL, or a base64 data URL" }
public_url = { type = "text", description = "The public URL of the image" }
source_prompt = { type = "text", description = "The source prompt of the image" }
source_negative_prompt = { type = "text", description = "The source negative prompt of the image" }
caption = { type = "text", description = "The caption of the image" }
mime_type = { type = "text", description = "The MIME type of the image" }
width = { type = "integer", description = "The width of the image, in pixels" }
height = { type = "integer", description = "The height of the image, in pixels" }
filename = { type = "text", description = "The original filename of the image" }
```

`width` and `height` are each optional but paired: a compliant value carries both or neither. The pairing constrains values, not the blueprint — the structure language has no cross-field form, so a consumer projecting this definition emits two independently optional integers, and a validating runtime is what enforces the pairing.

### native.Document

```toml
[concept.Document]
description = "A document"

[concept.Document.structure]
url = { type = "text", required = true, description = "The document URL: a storage URI, an HTTP(S) URL, or a base64 data URL" }
public_url = { type = "text", description = "The public HTTPS URL of the document" }
mime_type = { type = "text", description = "The MIME type of the document" }
filename = { type = "text", description = "The original filename of the document" }
title = { type = "text", description = "The title of the document or source" }
snippet = { type = "text", description = "A text snippet or excerpt from the document" }
```

### native.Audio

```toml
[concept.Audio]
description = "An audio recording"

[concept.Audio.structure]
url = { type = "text", required = true, description = "The audio file URL: a storage URI, an HTTP(S) URL, or a base64 data URL" }
public_url = { type = "text", description = "The public HTTPS URL of the audio file" }
mime_type = { type = "text", description = "The MIME type of the audio file" }
filename = { type = "text", description = "The original filename of the audio file" }
title = { type = "text", description = "The title of the recording" }
duration_seconds = { type = "number", description = "The length of the recording, in seconds", minimum = 0 }
source_text = { type = "text", description = "The text that was spoken to generate the audio, present only on generated speech" }
```

An `Audio` is a file, like an `Image` or a `Document`, and is its own native: it refines neither of them and neither refines it, so an `Audio` is never accepted where a `Document` is expected, nor a `Document` where an `Audio` is. `duration_seconds` is optional, and a producer that does not know the length leaves it absent; when present, it is never negative.

**Generated speech.** `source_text` is what tells a reader that the audio is generated speech. A producer that synthesizes speech from a text, as a [`PipeSpeechGen`](./mthds-format.md#operator-pipespeechgen) does, MUST set `source_text` to the plain text the model was given to speak, and a producer MUST NOT set it on any other audio: a recording carries none, and a transcript of a recording is never its `source_text`. The member travels with the value, so a copy of a generated `Audio`, or the same audio converted to another file format, keeps it. A reader presenting an `Audio` that carries `source_text` SHOULD tell its listener that the voice is generated, on every surface that plays or offers the file. The absence of `source_text` states nothing: it says that no producer marked the audio as generated, not that it was recorded, since an audio file received from outside a method may hold generated speech that nobody marked.
{ #generated-speech }

### native.Transcript

```toml
[concept.Transcript]
description = "The text of a recording, in segments"

[concept.Transcript.structure]
text = { type = "text", required = true, description = "The whole transcript" }
segments = { type = "list", item_type = "concept", item_concept_ref = "native.TranscriptSegment", required = true, description = "The segments of the transcript, in the order spoken, keeping the spaces and punctuation around their words, so that their texts concatenated with nothing between them give text exactly" }
language = { type = "text", description = "The language spoken in the recording, as a BCP 47 language tag such as fr or en-US, when the producer reports or was given one" }
duration_seconds = { type = "number", description = "The length of the recording, in seconds, when the producer reports one", minimum = 0 }
```

### native.TranscriptSegment

```toml
[concept.TranscriptSegment]
description = "A stretch of a transcript"

[concept.TranscriptSegment.structure]
text = { type = "text", required = true, description = "The words of the segment" }
speaker = { type = "text", description = "Who speaks in the segment: a label such as Speaker 1, or a name, when the producer tells speakers apart" }
start_seconds = { type = "number", description = "When the segment starts, in seconds from the start of the recording, when the producer reports it", minimum = 0 }
end_seconds = { type = "number", description = "When the segment ends, in seconds from the start of the recording, when the producer reports it", minimum = 0 }
```

A `Transcript` has **one shape for every producer**, and every element beyond the words is present only when the producer gives it. `text` holds the whole transcript, and `segments` is always present: the segments, in the order spoken, together hold the whole of `text`, so that their `text`s, concatenated in order with nothing put between them, give `text` exactly. A segment keeps the spaces and punctuation around its words, which is what lets a transcript in a language written without spaces be cut the same way. A producer that does not split its text gives a single segment holding all of it, so a reader handles one shape whatever produced the transcript, and a recording in which nothing is said gives an empty `text` and an empty list. A producer MUST NOT invent what it does not have: no `speaker` guessed, no time that the model did not report for the segment or for the words it holds, no `language` assumed. `start_seconds` and `end_seconds` are each optional and never negative, and when a segment carries both, `start_seconds` is not greater than `end_seconds`. A `Transcript`'s `duration_seconds` is likewise never negative.
{ #transcripts }

`speaker` is a label, not an identity. The labels a model gives, such as `Speaker 1` and `Speaker 2`, tell the speakers of one transcript apart and mean nothing across transcripts; a later step of a method that has worked out who spoke may replace them with names. A `Transcript` is what a [`PipeTranscribe`](./mthds-format.md#operator-pipetranscribe) produces, and any other producer fills it under the same rules.

### native.Html

```toml
[concept.Html]
description = "HTML content"

[concept.Html.structure]
inner_html = { type = "text", description = "The inner HTML of the content" }
css_class = { type = "text", description = "The CSS class of the content" }
url = { type = "text", description = "The URL of the stored inner HTML: a storage URI, an HTTP(S) URL, or a base64 data URL" }
size = { type = "integer", description = "The length of the stored inner HTML, in bytes as stored" }
mime_type = { type = "text", description = "The MIME type of the stored inner HTML: text/html" }
preview = { type = "text", description = "The first few hundred characters of the stored inner HTML, always its true start" }
```

An `Html` value is its markup, carried inline in `inner_html` or stored at `url`, by the same rules as a [`Text`](#stored-values): a compliant value carries exactly one of `inner_html` and `url`, never both and never neither, and `size`, `mime_type` and `preview` accompany `url` only, each optional beside it, `mime_type` being `text/html`. The markup stored at `url` is the value itself, and a runtime that reads `inner_html` reads it from there.

`css_class` is optional: it names a class for a wrapper a consumer may put around the markup, and content that needs no wrapper simply omits it. It is presentation a producer states when it has one, not part of the stored markup, so it stays inline in both forms.

### native.TextAndImages

```toml
[concept.TextAndImages]
description = "A text and an image"

[concept.TextAndImages.structure]
text = { type = "concept", concept_ref = "native.Text", description = "A text content" }
images = { type = "list", item_type = "concept", item_concept_ref = "native.Image", description = "A list of images that were extracted from the text" }
raw_html = { type = "text", description = "The raw HTML of the fetched page, if requested" }
```

### native.Number

```toml
[concept.Number]
description = "A number"

[concept.Number.structure]
number = { type = "number", required = true, description = "The number" }
```

### native.YesNo

```toml
[concept.YesNo]
description = "The answer to a yes/no question"

[concept.YesNo.structure]
yes_no = { type = "boolean", required = true, description = "Whether the answer is yes (true) or no (false)." }
probability = { type = "number", description = "The probability that the answer is yes, from 0 to 1, when the producer reports one." }
```

`probability` is optional, and a producer that does not report one leaves it absent. A producer never synthesizes it from the verdict — a bare yes is not a probability of 1.

### native.Choice

```toml
[concept.Choice]
description = "One option picked out of a declared set"

[concept.Choice.structure]
choice = { type = "text", required = true, description = "The key of the selected option." }
confidence = { type = "number", description = "The producer's confidence in the choice, from 0 to 1, when it reports one." }
probabilities = { type = "dict", key_type = "text", value_type = "number", description = "The probability of each option, keyed by option key, when the producer measures a distribution." }
```

### native.Rating

```toml
[concept.Rating]
description = "A position on an ordered scale of described levels"

[concept.Rating.structure]
level = { type = "integer", required = true, description = "The index of the selected level, 0 being the first level declared." }
label = { type = "text", description = "The label of the selected level, when the scale declares labels." }
confidence = { type = "number", description = "The producer's confidence in the level, from 0 to 1, when it reports one." }
probabilities = { type = "dict", key_type = "text", value_type = "number", description = "The probability of each level, keyed by level index written as text, when the producer measures a distribution." }
position = { type = "number", description = "A continuous position on the scale, from 0 to the index of the last level, when the producer measures one." }
```

`YesNo`, `Choice` and `Rating` are the three verdicts a [`PipeJudge`](./mthds-format.md#operator-pipejudge) produces, and they follow one rule: **a verdict native requires its verdict and nothing else.** The required member — the boolean, the option key, the level — is what every producer can state. Every measure of uncertainty is optional and defined by what it means, not by how a producer computes it, so a producer that measures less fills in less, and a producer that measures nothing still emits a valid content. A language model asked to write a verdict native — a `PipeLLM` whose output is `YesNo`, for instance — fills it as pinned, and may report its own estimate in the uncertainty members. In particular, `confidence` names no formula: one producer derives it from how concentrated its distribution is, another may report a different measure, and a method that gates on a threshold is evaluated against the model it runs on.
{ #verdict-natives }

`level` is required rather than `position` because every producer can name a level, while only one that measures a distribution can place a continuous position, and because the field a method branches on should be the discrete one. How a producer selects the level is its own business. A `Rating`'s `probabilities` are keyed by the level index written as text — `"0"`, `"1"` — since a key is a string on every wire this content travels.

`label` is not a measure. A scale may give each level a short name beside its description, and a `Rating` produced against such a scale carries the name of the selected level, copied from the declaration, so that a reader sees `Workaround available` rather than `1`. A producer whose scale declares no labels leaves `label` absent, and the `level` stays the verdict a method branches on.

### native.Date

```toml
[concept.Date]
description = "A calendar date, optionally with a time of day — as precise as its source states."

[concept.Date.structure]
date = { type = "date", required = true, description = "The calendar date, in ISO 8601 (e.g. 2026-07-07). Always required." }
time = { type = "time", description = "The time of day, in ISO 8601 (e.g. 15:40:00, or 15:40:00+02:00 with a UTC offset). Include it only when the source states a time — never invent a time. Keep the UTC offset exactly when the source states one." }
```

A `Date` is as precise as its source: the `time` field is present only when the source states a time of day, and its UTC offset is kept exactly when the source states one. A `Date` never carries an invented midnight and never reads numeric epoch input.

### native.Time

```toml
[concept.Time]
description = "A time of day, optionally with a UTC offset — as precise as its source states."

[concept.Time.structure]
time = { type = "time", required = true, description = "The time of day, in ISO 8601 (e.g. 15:40:00, or 15:40:00+02:00 with a UTC offset)." }
```

### native.Page

```toml
[concept.Page]
description = "The content of a page of a document, comprising text and linked images and an optional page view image"

[concept.Page.structure]
text_and_images = { type = "concept", concept_ref = "native.TextAndImages", required = true, description = "The text and images content extracted from the page" }
page_view = { type = "concept", concept_ref = "native.Image", description = "The screenshot of the page" }
```

### native.JSON

```toml
[concept.JSON]
description = "A JSON object"

[concept.JSON.structure]
json_obj = { type = "dict", key_type = "text", value_type = "Any", description = "The JSON object" }
url = { type = "text", description = "The URL of the stored JSON object: a storage URI, an HTTP(S) URL, or a base64 data URL" }
size = { type = "integer", description = "The length of the stored JSON object's serialized form, in bytes as stored" }
mime_type = { type = "text", description = "The MIME type of the stored JSON object: application/json" }
preview = { type = "text", description = "The first few hundred characters of the stored JSON object's serialized form, always its true start" }
```

A `JSON` value is its object, carried inline in `json_obj` or stored at `url` as its serialized form, by the same rules as a [`Text`](#stored-values): a compliant value carries exactly one of `json_obj` and `url`, never both and never neither, and `size`, `mime_type` and `preview` accompany `url` only, each optional beside it, `mime_type` being `application/json`. The object stored at `url` is the value itself, and a runtime that reads `json_obj` reads it from there.

### native.SearchResult

```toml
[concept.SearchResult]
description = "A search result with answer and sources"

[concept.SearchResult.structure]
answer = { type = "text", required = true, description = "The answer to the search query" }
sources = { type = "list", item_type = "concept", item_concept_ref = "native.Document", required = true, description = "The source documents supporting the answer" }
```

### native.Anything

Structureless by design — accepts any type.

```toml
[concept.Anything]
description = "Anything"
```

### native.Composite

Structureless by design — a named composition of contents whose field names are chosen at combination time (e.g. by a `PipeParallel`'s branch result names).

```toml
[concept.Composite]
description = "A named composition of contents"
```

## Changes Between Pinned Sets

Each earlier pinned set stays normative for the crates stamped with the versions it governs, so this page records how each set differs from the one before it, newest first.

### From the Set Pinned at 9.0.0

- `native.Audio`, `native.Transcript` and `native.TranscriptSegment` are added.

No definition of the set pinned at `9.0.0` changes. A crate stamped with a version from `9.0.0` to `9.2.2` materialized the set pinned at `9.0.0`, which holds none of them, so a library referencing none of them keeps its [fingerprint](./library-crate.md#fingerprint) when it is normalized again against a `10.0.0` implementation, since the stamp is not hashed. The set pinned at `9.0.0` is this page as published with the `9.0.x` to `9.2.x` versions of the standard.

### From the Set Pinned at 5.0.0

- `native.Text`'s `text`, `native.Html`'s `inner_html` and `native.JSON`'s `json_obj` are no longer `required`.
- `native.Text`, `native.Html` and `native.JSON` each gain the optional `url`, `size`, `mime_type` and `preview`, which carry a stored value in place of the inline one.

A crate stamped with a version from `5.0.0` to `8.2.0` materialized the set pinned at `5.0.0`, so its `native.Text`, `native.Html` and `native.JSON` require their inline value and carry no `url`. Re-normalizing the same library against a `9.0.0` implementation materializes the definitions above instead, and the crate's [fingerprint](./library-crate.md#fingerprint) changes with it. That holds for every crate carrying any of the three, and a crate carries `native.Text` whenever it references `native.Text`, `native.TextAndImages` or `native.Page`, so the fingerprint of almost every crate changes. The set pinned at `5.0.0` is this page as published with the `5.x` to `8.x` versions of the standard.

### From the Set Pinned at 3.0.0

- `native.Rating` gains the optional `label`.

A crate stamped with a `3.x` or `4.x` version materialized the set pinned at `3.0.0`, so its `native.Rating` carries no `label`. Re-normalizing the same library against a `5.0.0` implementation materializes the definition above instead, and the crate's [fingerprint](./library-crate.md#fingerprint) changes with it, as it does for any change to a hashed definition. The set pinned at `3.0.0` is this page as published with the `3.x` and `4.x` versions of the standard.

### From the Set Pinned at 2.0.0

- `native.YesNo` gains the optional `probability`.
- `native.Choice` and `native.Rating` are added.

A crate stamped with a `2.x` version materialized the set pinned at `2.0.0`, so its `native.YesNo` carries `yes_no` alone and it holds no `native.Choice` or `native.Rating`. Re-normalizing the same library against a `3.0.0` or later implementation materializes the definitions of the set that implementation resolves to instead, and the crate's fingerprint changes with it. The set pinned at `2.0.0` is this page as published with the `2.x` versions of the standard.

## See Also

- [.mthds File Format — Native Concepts](./mthds-format.md#native-concepts) — how natives are referenced from bundles and the reservation rules.
- [Library Crate Format — Expand Native Concepts](./library-crate.md#4-expand-native-concepts) — how these definitions are materialized into a normalized crate.
- [Concept Structure Fields](./mthds-format.md#concept-structure-fields) — the structure language the definitions are written in.
