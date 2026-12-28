---
description: "How MTHDS is versioned — the standard version, the protocol version, what bumps each, and where the numbers appear."
---

# Versioning

MTHDS carries **two version numbers**, and they move independently:

| Number | Governs | Current |
|---|---|---|
| **Standard version** | The language, the native concept set, the method tree, the manifest and lock formats, the library crate format, the namespace rules, the wire form of a stuff and of an absence, the core error registry | `14.0.0` |
| **Protocol version** | The HTTP runner contract — its routes, their request and response shapes, and the problem document every error is | `2.1.0` |

Both are [Semantic Versioning 2.0.0](https://semver.org/) numbers. Everything else that carries a version — a package's own `version`, a runner's `runner_version`, an implementation's release number — belongs to that package, runner, or implementation and is governed by whoever publishes it.

## The Standard Version

**The standard version is the version of this specification.** The release of the MTHDS specification, the `## [vX.Y.Z]` heading in its changelog, and the `MTHDS_STANDARD_VERSION` constant in every implementation are one number, not three. There is no separate "documentation release number" running alongside it.

It governs everything this specification defines other than the HTTP protocol:

- The [`.mthds` file format](./mthds-format.md) — the language itself: its sections, its keys, its pipe types, its concept structure language.
- The [native concept definitions](./native-concepts.md) — the pinned set every implementation materializes.
- The [method tree](./method-tree.md) — which files make up a method, how a file is named and referenced, the tree digest, the file entry, and `requirements.txt`.
- The [`METHODS.toml` format](./manifest-format.md) and the [`methods.lock` format](./lock-format.md).
- The [library crate format](./library-crate.md) and the [namespace resolution rules](./namespace-resolution.md).
- The [CLI I/O contract](./cli-io-contract.md) — the wire form of a stuff and of an absence, and the envelopes a method reads and writes when it is invoked from a command line.
- The [core error registry](./error-registry.md) — the core codes and everything each declares, and the list of registered extension prefixes.

### What Bumps the Standard Version

- **MAJOR** — a breaking change to any of the above. A key removed or renamed, a native concept's shape changed, a rule that changes which files make up a method tree or what its digest is, a rule that makes a previously valid bundle, manifest, or lock file invalid, or a previously invalid one valid in a way that changes what an existing document means.
- **MINOR** — an additive change. A new native concept, a new pipe type, a new optional key, a new field type: documents valid under the previous version stay valid and keep their meaning.
- **PATCH** — a change that is normatively inert. A clarification, a corrected example, a reworded rule that states what was already true, a new guide, a typo fix.

These classes are read over what authors write — bundles, manifests, lock files, crates. A rule that changes what a runtime must emit or accept on the wire while every authored document stays valid and keeps its meaning is a **MINOR** change: the changelog marks it breaking, because a runtime conforming to the previous version may have to change, and the number says that no document does.

A release that changes nothing normative is a **patch** of the standard. That is the deliberate cost of one number: the standard version moves on every release of the specification, and a bump on its own is not evidence that anything changed. What changed is in the [changelog](../changelog.md).

### The Pinned Native Set Under One Number

Because a patch release moves the standard version without touching the native set, the [pinned set](./native-concepts.md) is **identified by the standard version in which it last changed**, not by the current standard version. `native-concepts.md` names that version.

An implementation implementing standard version `V` materializes **the pinned set of the greatest version less than or equal to `V`**. So an implementation of `2.3.0` uses the set pinned at `2.0.0` until a later version pins a new one, and two implementations of different patch or minor versions still byte-agree on materialized natives — which is what makes crate [fingerprints](./library-crate.md#fingerprint) comparable across them.

### The Core Error Registry

The [core error registry](./error-registry.md) declares the standard version it is published with as its own `version`, and it moves under the classes above. No change to it makes an authored document invalid, so it never moves the major number:

- **MINOR** — a new code, family or extension prefix, a new parameter, or a change to what a runtime emits or a client acts on: a code removed or renamed, a parameter removed, or a code's domain, retry verdict, step kind, HTTP status, parameter type, [`tolerable`](./error-registry.md#tolerable-codes) or [`stops_batch`](./error-registry.md#codes-that-stop-a-batch) changed. Each of the latter is marked breaking in the changelog, because a runtime or a client following the previous registry may have to change.
- **PATCH** — a reworded title, template, meaning, what to do or description, or a corrected reference. These are written for a person, and no reader parses them.

### `mthds_version` and the Crate Stamp

Two artifacts carry the standard version, and they mean different things:

- A manifest's [`mthds_version`](./manifest-format.md#mthds_version-constraints) is a **constraint**: the versions of the standard the package declares itself compatible with. It is evaluated against the standard version the runtime implements.
- A [library crate](./library-crate.md)'s `mthds_version` is a **stamp**: the exact standard version the crate was normalized against, recording which pinned native set was used.

Because both are compared against the standard version, the standard version MUST NOT move backwards. A crate stamped with an older version names an older pinned set, which is exactly what the stamp is for; a constraint written against an older version stays satisfiable.

## The Protocol Version

The [HTTP runner protocol](./protocol.md) is versioned separately, on its own cadence, because a client gates on it independently of the language it writes methods in. A runner reports it as `protocol_version` from `GET /version`, and it is the `info.version` of the normative [OpenAPI document](./openapi/mthds-protocol.openapi.yaml).

### What Bumps the Protocol Version

- **MAJOR** — a changed shape or a changed meaning. A route removed or renamed, a request or response field removed, renamed, or retyped, a required field added to a request, a status code's meaning changed. A client written against the previous version breaks.
- **MINOR** — an addition. A new route, a new optional request field, a new response field, a new value of an enumerated response field. A client written against the previous version keeps working unmodified.
- **PATCH** — a clarification of the document that changes no shape.

A new value of an enumerated response field is a **MINOR** change because the protocol requires a client to accept a value it does not recognize. The reader rules state that requirement for every response enum that can grow: a deck entry's [model category](./protocol.md#model-categories), and a problem document's `domain`, `retry` and `next_step.kind`, a suggested fix's `safety` and its operations' `kind` ([Readers and emitters](./protocol.md#readers-and-emitters)), and a run's [`status`](./protocol.md#get-runspipeline_run_idstatus), which can grow only by a status of a run that has not ended. The validate report's `true` and `false` verdict flags cannot grow, and a response enum the protocol adds later states a reader rule of its own. A client written to the rules keeps working. A client that rejected unknown values breaks all the same, so the changelog marks such a change breaking, the way it marks a minor standard change that a runtime has to follow.

A problem's `code` is not an enumerated field. The protocol fixes a code's shape and leaves which codes exist to the registries, so a new code, in the core registry or under a registered prefix, moves no protocol number; a reader that does not know it reads it by its family. A change to the core registry moves the [standard version](#the-core-error-registry) instead.

A [recommended extension field](./protocol.md#validating-a-bundle) is none of those additions. What the protocol version numbers is the base surface — the routes and the response fields of the normative OpenAPI document. The artifacts the standard names on the validate report's extension surface are shaped by their own specification pages and ride a report that is extension-open by policy, so naming one moves no protocol number: a runner may report or omit any of them at the same protocol version, and a client learns which it got from the report itself rather than from the handshake.

The shape of a stuff — the `{concept, content}` entries of a request's inputs and of `pipe_output` — is the standard's for the same reason: the protocol names the fields and the [CLI I/O contract](./cli-io-contract.md#stuffs-on-the-wire) fixes their entries, so a change to that shape moves the standard version and leaves the protocol number where it was.

The problem document crosses the same boundary the other way. It is the protocol's, and the CLI I/O contract has a CLI [write it on stderr](./cli-io-contract.md#error-propagation), without its `status` member, when a method fails. A CLI implementing a standard version writes the problem document of the protocol version that the same release names on its [changelog heading](#the-changelog-contract), and a reader learns which protocol version that is from the standard version the CLI implements. A release that changes the problem document therefore changes what a CLI writes as well, and its standard version moves by the rules above for a change to what a runtime emits.

The protocol version is **not** derived from the standard version and never tracks it. A release of the standard that does not touch the protocol leaves the protocol version exactly where it was.

## The Changelog Contract

Every released version heading in [`CHANGELOG.md`](../changelog.md) names the two versions it carries:

```markdown
## [v2.1.0] - 2026-10-14

**MTHDS standard 2.1.0 · MTHDS Protocol 0.6.0**
```

The standard version always equals the heading's own version, by the rule above. The protocol version is repeated on every heading whether or not it moved, so that a reader landing on any release can tell which protocol it shipped without walking backwards through the file.

While a release is being prepared, the entries accumulate under a single `## [Unreleased]` heading that announces the version it will cut, in the same form.

## Where the Numbers Appear

| Number | Where |
|---|---|
| Standard | The specification's release version and its changelog headings |
| Standard | `MTHDS_STANDARD_VERSION` in each implementation |
| Standard | The version `native-concepts.md` pins its set at (the last version in which the set changed) |
| Standard | A manifest's `mthds_version` constraint, evaluated against the runtime's standard version |
| Standard | A library crate's `mthds_version` stamp |
| Standard | The `version` of the [core error registry](./error-registry.md) and of its snapshot |
| Protocol | `info.version` in `mthds-protocol.openapi.yaml` |
| Protocol | `protocol_version` in every `GET /version` response |
| Protocol | The conformance statement in [the protocol specification](./protocol.md#conformance) |

An implementation's copies of these numbers are exactly that — copies of a cut made here. Each SHOULD be declared once, in one place, naming this page as its source, so that following a cut is a single edit rather than a search.

## History: The 2.0.0 Unification

The numbers above were not always one system. Before `2.0.0`, the specification published its own release numbers, from `v0.0.1` up to `v0.10.0`, while `MTHDS_STANDARD_VERSION` sat at `1.0.0` — set alongside `v0.1.0` in February 2026 and never moved after that, through the removal of a native concept, the addition of another, three natives whose shape changed, and a set of breaking manifest, lock and resolution rules. Manifests constrained `>=1.0.0`, crates were stamped `1.0.0`, and neither number said what the standard had actually become.

`2.0.0` is the cut that pays that debt and unifies the two numbers into one:

- It is a **major** bump because the changes it accounts for are breaking — see the [changelog](../changelog.md) entries for `v0.8.0`, `v0.9.0`, and `v0.10.0`.
- It moves **forwards** from `1.0.0`, so no manifest in the wild is invalidated by the unification itself: a constraint of `>=1.0.0` remains satisfiable against `2.0.0`.
- Crate stamps are the one thing it does not carry over, and they cannot be: `2.0.0` is the first version at which a native set is pinned, so the resolution rule above has nothing to resolve a stamp below it to. A crate stamped `1.0.0` predates the pinning regime — its materialized natives came from whatever its producer happened to hold, which is precisely the debt this cut pays. Re-normalizing such a crate against a conforming implementation materializes the set pinned at `2.0.0` and restamps it.
- From `2.0.0` onward there is one standard version, and it moves on every release of this specification under the rules above.

The protocol number was reconciled at the same time and kept its value. `0.6.0` is what the normative OpenAPI document and the shipped client libraries had been reporting; the readings that disagreed — a `0.1.0` in a hosted implementation and a "v0.1" in this specification's own conformance sentence — were corrected to follow it.
