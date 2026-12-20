---
description: "Formal specification of MTHDS default readings — how a method reads where its intent hints are silent: each step's stage, task, focus and stakes, each input's role, each value's standing and the subject's thread, every reading with its source."
---

# Default Readings

A method states some of what its parts are with [intent hints](./intent-hints.md), and leaves the rest unstated. Where it says nothing, MTHDS defines what it reads as anyway: its **default readings**. Take a method that reviews an NDA against the company playbook:

```toml
domain = "legal"

[concept.Nda]
description = "A non-disclosure agreement, as a PDF"
refines     = "Document"

[concept.Playbook]
description = "The company's positions on each kind of clause"
refines     = "Document"

[concept.ClauseReview]
description = "One clause of the NDA, held against the playbook"

[concept.ClauseReview.structure]
heading = { type = "text", description = "The clause heading", required = true, hints = { part = "title" } }
verdict = { description = "What to do with the clause", required = true, hints = { part = "verdict" }, choices = ["accept", "negotiate", "refuse"] }

[concept.NdaDecision]
description = "Whether to sign the NDA"

[concept.NdaDecision.structure]
decision = { description = "What to do with the NDA", required = true, hints = { part = "verdict" }, choices = ["sign", "negotiate", "refuse"] }

[pipe.review_nda]
type        = "PipeSequence"
description = "Review an NDA against the company playbook and decide whether to sign"
inputs      = { nda = "Nda", playbook = "Playbook", counterparty = "Text" }
output      = "NdaDecision"
steps = [
    { pipe = "read_nda", result = "nda_pages" },
    { pipe = "read_playbook", result = "positions" },
    { pipe = "review_clauses", result = "reviews" },
    { pipe = "decide_on_nda", result = "decision" },
]

[pipe.read_nda]
type        = "PipeExtract"
description = "Turn the NDA's PDF into pages"
inputs      = { nda = "Nda" }
output      = "Page[]"

[pipe.read_playbook]
type        = "PipeExtract"
description = "Turn the playbook's PDF into pages"
inputs      = { playbook = "Playbook" }
output      = "Page[]"

[pipe.review_clauses]
type        = "PipeLLM"
description = "Hold each clause of the NDA against the playbook"
inputs      = { nda_pages = "Page[]", positions = "Page[]", counterparty = "Text" }
output      = "ClauseReview[]"
prompt      = "Review this NDA with $counterparty clause by clause: @nda_pages\n\nOur positions: @positions"

[pipe.decide_on_nda]
type        = "PipeLLM"
description = "Weigh the clause reviews and decide whether to sign"
hints       = { stakes = "high" }
inputs      = { reviews = "ClauseReview[]" }
output      = "NdaDecision"
prompt      = "Decide whether to sign the NDA, given these clause reviews: @reviews"
```

Run from `review_nda`, the method states one hint about its steps, `stakes = "high"` on `decide_on_nda`, and none about its inputs. It reads as follows, each reading with its source:

| Part | Reading | Source |
|---|---|---|
| input `nda` | role `subject` | derived: [`role.first-file-input`](#the-role-of-an-input) |
| input `playbook` | role `reference` | derived: [`role.other-file-input`](#the-role-of-an-input) |
| input `counterparty` | role `context` | derived: [`role.non-file-input`](#the-role-of-an-input) |
| step `read_nda` | stage `intake`, focus `standard` | derived: [`stage.intake`](#stage), [`focus.standard`](#focus) |
| step `read_playbook` | stage `support`, focus `minor` | derived: [`stage.reads-reference`](#stage), [`focus.support`](#focus) |
| step `review_clauses` | stage `judgment`, task `decision`, focus `key` | derived: [`stage.verdict-output`](#stage), [`task.verdict-output`](#task), [`focus.judgment`](#focus) |
| step `decide_on_nda` | stage `judgment`, task `decision`, focus `key`, stakes `high` | derived, and stakes stated by the pipe's hint |
| value `reviews` | standing `finding` | derived: [`standing.finding-field`](#the-standing-of-a-value) |
| value `decision` | standing `deliverable` | derived: [`standing.main-output`](#the-standing-of-a-value) |
| the subject's thread | `nda`, `nda_pages`, `reviews`, `decision` | derived: [`thread.subject-input`, `thread.derived`](#the-subjects-thread) |

Had `read_playbook` stated `hints = { stage = "intake" }`, it would read as intake, stated, and its focus would be derived from that stage again, as `standard`. A stated hint always wins over a derived reading; a derived reading is what a method means where its author did not say.

## Specification Status

The default readings were first defined at MTHDS `13.0.0`. Before it, the standard left the parts a method's hints do not state to each consumer's own defaults, so two consumers presenting one method could read it differently. The rules on this page are pinned per standard version, like the [hint vocabularies](./intent-hints.md#the-intent-vocabulary) whose words they derive, and a change to one is recorded under [Versioning of the Rules](#versioning-of-the-rules).

## What a Reading Is

A **reading** says what one part of a method is, in the words of the hint vocabularies or in words this page defines. The standard defines these readings:

| Reading | Of | Words |
|---|---|---|
| [stage](#stage) | each site | a [`stage` word](./intent-hints.md#stage), or none |
| [task](#task) | each site | a [`task` word](./intent-hints.md#task), or none |
| [focus](#focus) | each site | a [`focus` word](./intent-hints.md#focus) |
| [stakes](#stakes) | each site | `high`, or none |
| [role](#the-role-of-an-input) | each method input | a [`role` word](./intent-hints.md#the-role-vocabulary) |
| [standing](#the-standing-of-a-value) | each value | `deliverable`, `finding` or `working` |
| [the subject's thread](#the-subjects-thread) | the method | the values derived from a subject input, and the sites that read them |

**Every reading carries its source**, which is one of two words:

- **`stated`**: a hint the method writes states it. A pipe's own `hints` state a site's stage, task, focus and stakes, and an input slot's effective `role` hint states a method input's role: the slot's own `role` over the one its concept declares, directly or along its refinement chain, as [Precedence and Inheritance](./intent-hints.md#precedence-and-inheritance) defines. A role a concept declares therefore counts as stated, by the concept, for every input it types that states none of its own.
- **`derived`**: no hint states it, and a rule of this page derives it. A derived reading names its rule, such as `stage.intake`, and the rule names on this page are stable: a name is never reused with another meaning.

**A stated hint overrides any derived reading.** Where a hint states a reading, the rules of this page do not apply to it, whatever they would derive. A hint states a reading only when its word is one of its key's vocabulary as pinned for the standard version read: an unknown word, or a key the standard does not define, states nothing, and the reading is derived as if it were absent. A standing and the subject's thread have no hint, so they are always derived.

**Each rule table is read top to bottom, and the first rule that applies decides.** A reading one rule depends on, such as the role of the inputs a step reads, is read before it: roles first, then the thread and the standings, then the steps.

### Readings Are Presentation

A reading changes nothing a method does, exactly as the hints it completes change nothing ([The Two Governing Rules](./intent-hints.md#the-two-governing-rules)). An implementation MUST NOT consult a reading when executing a pipe, validating a payload, deciding whether a run proceeds or producing any verdict about a bundle, a library or a method.

### What a Consumer Does With Them

A consumer is never required to present a reading: one that presents none stays correct, as one that ignores every hint does. **A consumer that presents a site's stage, task, focus or stakes, a method input's role, a value's standing or the subject's thread MUST present the reading this page defines**, the stated one where the method states it and the derived one otherwise, or a partial one as [a bounded walk](#sites) allows, so that every consumer presenting one method reads it alike: a drawing of the method, a view of its runs, a documentation page and a tool helping its author.

How a reading is presented stays the consumer's to decide, as for every hint. This page defines no presentation: not how much room an input takes, which groups a drawing opens first or folds, how steps are laid out, nor whether a step that lays out another step's text is drawn as part of it. A consumer that tells an author what a method reads as SHOULD give each reading's source, so the author can see which readings a hint would correct.

## The Method as Read

The readings are defined over a **method as written**: its bundles, every reference resolved as the [namespace resolution rules](./namespace-resolution.md) resolve it, and one pipe of them run as its **main pipe**: whichever pipe a run or a consumer selects, else the manifest's [`main_pipe`](./manifest-format.md#main-pipe), or, in a method with no manifest, the one `main_pipe` its bundles declare, as the [HTTP Runner Protocol](./protocol.md#executing-a-method) starts a run that names no pipe. They are never defined over the structure an implementation builds from the method, such as a graph, so two implementations building different structures read one method alike.

### A Method May Have No Entry

When no run or consumer selects a main pipe, a method has no entry in the cases below. A run of such a method that names no pipe is refused, under the code of the [core error registry](./error-registry.md) given for its case:

| Why the method has no entry | Code |
|---|---|
| It has no manifest, and its bundles declare no `main_pipe`, or several. | [`request.pipe_unspecified`](../errors/request/pipe_unspecified.md) |
| Its manifest declares no `main_pipe`. | [`request.pipe_unspecified`](../errors/request/pipe_unspecified.md) |
| Its manifest declares a `main_pipe` that no domain lists under `[exports]`, so the manifest itself is refused. | [`method.package_invalid`](../errors/method/package_invalid.md) |
| Its manifest declares a `main_pipe` that no bundle of a domain listing it defines. | [`method.pipe_unresolved`](../errors/method/pipe_unresolved.md), whose `pipe` parameter is `main_pipe` |
| Its manifest declares a `main_pipe` that bundles of several domains listing it define. | [`method.ref_ambiguous`](../errors/method/ref_ambiguous.md) |

A method with no entry has no site of a main pipe, no method input and no main output, and each of its pipes reads as a pipe the main pipe never runs ([The Readings of a Pipe](#the-readings-of-a-pipe)). A consumer SHOULD report a missing `main_pipe` as a warning, and a `main_pipe` that names no pipe a run could start from, or several bundles each declaring one, as an error, on whatever diagnostics channel it provides. It MUST NOT read another pipe as the main pipe in its place, such as one a bundle declares as its own `main_pipe` beside a manifest.

### Sites

One pipe may run at several places in a method, and a reading may differ between them: a step that produces the main output at one place is drafting there, and the same pipe run elsewhere is not. So the readings of steps are defined per **site**, one place in the tree of pipes the main pipe runs:

- The main pipe runs at the **root site**.
- A PipeSequence runs each of its `steps` at a site of its own, a binding step included.
- A PipeParallel runs each of its `branches` at a site of its own.
- A PipeCondition runs the pipe of each of its outcome groups at a site of its own. An **outcome group** is every outcome, `default_outcome` included, that runs one pipe: outcomes are grouped by the pipe their reference resolves to, never by how it is spelled. An outcome mapped to `fail` or `continue` runs no pipe and has no site.
- A **batch** runs the pipe it batches at one site, which stands for the runs of every item. A batch is a PipeBatch, which runs its `branch_pipe_code`, or a sequence step or a parallel branch carrying `batch_over`, which runs its `pipe`: such a step or branch is a batch site of its own, with no pipe of its own, and the pipe it batches runs at the site below it.
- A pipe that runs at a site runs its own children at sites below that one, and so on down the tree. A site whose pipe already runs at a site above it ends the tree there: its pipe's children have no sites under it.

A binding step is a site but runs no pipe, and so is a batch site written as a step or a branch carrying `batch_over`: neither carries hints, and both are read by their own rules.

**A consumer may bound its walk.** A method that reuses pipes can run far more sites than it has pipes, so a consumer MAY stop walking the tree of sites past a number of sites or a depth of nesting of its choosing, provided it reports that it stopped, and at which bound, on whatever diagnostics channel it provides: it MUST NOT leave sites out silently. A reading that depends on other sites, such as an input's role, a site's stage, a value's standing, the subject's thread or a pipe's shared reading, may then differ from the one this page defines for the whole tree. A consumer that stopped MAY present the readings of the sites it walked, computed over those sites alone, and its report that it stopped marks every reading it presents as partial. Consumers that stop at different bounds may present different partial readings; consumers that do not stop present the same ones. A pipe the main pipe never runs is decided on the pipes of the method, never on the sites a consumer walked, and is still read on its own, as [The Readings of a Pipe](#the-readings-of-a-pipe) defines, unless the same report says that the bound left it out. A pipe that runs only at sites past the bound has no reading, and a consumer MUST NOT read it as a pipe the main pipe never runs.

### Site Paths

Each site is addressed by its **site path**, the route from the root site to it, one segment per controller level, separated by `/`:

| Segment | Under | The site it names |
|---|---|---|
| *root* | — | The root site. The segment is the main pipe's domain-qualified reference, `<domain>.<pipe_code>`, such as `legal.review_nda`. |
| `step_<n>` | A PipeSequence | Its step `n`, numbered from 1 in the order the sequence writes its steps, binding steps included. A step carrying a dotted `batch_over` is one step and takes one number, although it [behaves as a binding followed by a batch](./mthds-format.md#dotted-batch_over). |
| `branch_<n>` | A PipeParallel | Its branch `n`, numbered from 1 in the order the parallel declares its branches. |
| `outcome_<key>` | A PipeCondition | The pipe of one outcome group, named by the first key of the `outcomes` table, in declared order, whose outcome is in the group. The key is percent-encoded: every byte of its UTF-8 form outside the unreserved set, letters, digits, `-`, `.`, `_` and `~`, is written as `%` and two upper-case hexadecimal digits, so the key `high risk` gives `outcome_high%20risk`. |
| `default` | A PipeCondition | The pipe of the outcome group that holds only `default_outcome`. |
| `item` | A batch | The site at which the batch runs the pipe it batches. |

An ordinal counts from 1 and has no leading zero. With the bundle above run from `review_nda`, `read_playbook` runs at `legal.review_nda/step_2`; had `review_clauses` been a PipeBatch running `review_clause` for each clause, that pipe would run at `legal.review_nda/step_3/item`, and the first step of a sequence it ran would be at `legal.review_nda/step_3/item/step_1`.

**A runtime's invocations map onto sites.** A runtime that names each run of a pipe by its route from the main pipe, one segment per controller level, with the segments above and an item's number in place of `item` (`item_1` for the item at index 0, `item_2` for the next), finds the site of a run by replacing each `item_<n>` segment of its route with `item`: the run named `legal.review_nda/step_3/item_2/step_1` is a run of the site `legal.review_nda/step_3/item/step_1`, and reads as that site does. A batch site's own run is named by the batch's segment, as a PipeBatch's is. A binding step runs no pipe, so no run maps onto its site.

### The Readings of a Pipe

A pipe's readings are those of the sites it runs at:

- A pipe the main pipe runs at one site reads as that site does.
- A pipe the main pipe runs at several sites has, for each reading, the reading all its sites share, value and source alike. Where its sites read a key differently, the pipe has no single reading of that key, and a consumer presenting the pipe rather than one of its sites presents each site's reading with its site path.
- A pipe the main pipe never runs reads as it would at the root site of a method whose main pipe it is. A consumer presenting a bundle with no main pipe reads each pipe that way.

A pipe the main pipe **never runs** is one that no chain of pipe references leads to from the main pipe. A pipe references the pipes it runs: a sequence step's or a parallel branch's `pipe`, the pipe of a condition's outcome, `default_outcome` included, and the pipe a batch batches, `branch_pipe_code` or the `pipe` of a step or a branch carrying `batch_over`. An outcome mapped to `fail` or `continue`, and a reference that resolves to no pipe, lead nowhere. Since a site ends the tree only where its pipe already runs at a site above it, whose children all have sites, a pipe has a site exactly when such a chain leads to it.

### Values

A **value** is what working memory holds under a name during a run, read off the method as written:

- each **method input**, an input the main pipe declares, in the order it declares them;
- the output of each site whose pipe is an operator, the result of each binding step, and the list a step carrying a dotted `batch_over` binds under its **private name**: `_bound_` followed by the path with each `.` written `_`, so `catalog.pages` gives `_bound_catalog_pages`, and, when an earlier step of the same sequence carrying a dotted `batch_over` already took that name, the same followed by `_2`, or `_3`, the first number no earlier step took (no name an author writes can take the prefix, [Stored Names](./mthds-format.md#stored-names));
- each **batch item**, the value the batched pipe receives under its item name (`input_item_name` or `batch_as`), which stands for every item of the list the batch runs over;
- the list a batch gathers from its runs, and the value a PipeParallel combines from its branches;
- the **alias** a PipeCondition stores under its `add_alias_from_expression_to` name, a text, made at the condition's site.

A PipeSequence makes no value of its own: its output is the value its last step makes. A PipeCondition makes none either: its output is the value the pipe of each of its outcome groups makes, one value whichever group runs. When either wraps that value into a list of one item, because it declares an open list ([A Single Value for a Declared List](./mthds-format.md#a-single-value-for-a-declared-list)), the readings still take its output as the value the last step or the outcome's pipe makes. The **main output** is the value the main pipe makes.

**What a site reads.** Each input a site's pipe declares holds the value working memory holds under that name where the site runs, as the [PipeSequence](./mthds-format.md#controller-pipesequence), [PipeParallel](./mthds-format.md#controller-pipeparallel), [PipeCondition](./mthds-format.md#controller-pipecondition) and [PipeBatch](./mthds-format.md#controller-pipebatch) sections define working memory: at the root site, the method input of that name; at a sequence's step, the value the latest earlier step stored under that name (a pipe step's or a binding step's `result`, a branch's result a parallel exposes with `add_each_output`, or a condition's alias), else the value the sequence holds under it; at a parallel's branch, the value the parallel holds under it; at a condition's outcome, the condition's alias under its `add_alias_from_expression_to` name, and under any other name the value the condition holds; at a batch's `item` site, the batch item under the item name, and under any other name the value the batch holds. A site **reads** a value when an input its pipe declares holds it there. A binding step reads the value at the root of its `from` path. A batch site written as a step or a branch has no pipe, and reads the list it batches over: under a plain `batch_over`, the value held under that name where the site runs, and under a dotted one, the value at the root of its path. Its `item` site reads the batch items, as its pipe's input named by `batch_as`. A PipeCondition's **expression reads** the values held by the inputs it declares whose names its `expression` or `expression_template` uses as the root of a variable, a name inside a quoted string not counting.

**Derived values.** A value is **derived from** another when one of these links leads from the other to it, directly or through a chain of them:

- a site whose pipe is an operator, a binding step, or a batch site carrying a dotted `batch_over` binding its list, reads the other and makes it;
- it is a batch item, and the other is the list the batch runs over, the list a dotted `batch_over` binds included;
- it is the list a batch gathers, and the other is the value the batched pipe makes;
- it is the value a PipeParallel combines, and the other is the value one of its branches makes;
- it is a PipeCondition's alias, and the other is a value the condition's expression reads.

**The concept of a value** is the one its maker declares: a method input's is its slot's; an operator's output's is the output its pipe declares; a binding step's result's, and that of the list a dotted `batch_over` binds, is the concept its walk derives ([The Concept of the Result](./mthds-format.md#the-concept-of-the-result)); a condition's alias's is `native.Text`; a batch's gathered list's and a parallel's combined value's are the output the batch or the parallel declares, a batch written as a step or a branch declaring the output of the pipe it batches. A value more than one pipe may make, as the output of a PipeCondition whose outcome groups run different pipes is, takes the output the condition declares.

### Terms the Rules Use

- A concept's **fields** are its effective structure fields, those it declares and those it inherits along its refinement chain, in declared order. A native concept's fields are those of its [pinned definition](./native-concepts.md), and a concept refining a native inherits them: they count as fields, as the binding walk reads them, but they carry no hints, so no rule reads a `part` or an `intent` from them, and they make no concept a structure of the method's own, since such a structure reaches no native concept. A field's **effective** `part` and `intent` are its own hints merged with those of the concept its `concept_ref` or `item_concept_ref` names, as [Precedence and Inheritance](./intent-hints.md#precedence-and-inheritance) defines, keeping only a word that applies to the field under its key's applicability ([intent](./intent-hints.md#the-intent-vocabulary), [part](./intent-hints.md#the-part-vocabulary)): a word that does not apply is absent. An **enumeration field**, one declaring `choices` and no `type`, is of no value class, although the binding walk derives `native.Text` for the value it holds: the `part` `verdict` applies to it, while `title`, `summary`, `metric` and every `intent` word do not.
- A concept **holds** a `part` when one of its fields has that effective `part`. It **holds** an `intent` when one of its fields has that effective `intent`, or when the concept declares that `intent` itself, directly or along its refinement chain, and the word applies to the concept, so `Essay`, refining `native.Text` with `intent = "prose"`, holds `prose`, and `Score`, refining `native.Number` with `intent = "rating"`, holds `rating`. A concept's **verdict field** is the first of its fields whose effective `part` is `verdict`.
- A concept **is** a native concept, such as `native.Text`, only when it is that concept itself, never when it refines it. A concept **reaches** a native concept when it is that concept or its refinement chain reaches it.
- An input slot, an output or a value is **file-valued** when its concept reaches `native.Image`, `native.Document` or `native.Audio`, single or plural, as [Naming Produced Files](./mthds-format.md#naming-produced-files) defines it.
- A **structure of the method's own** is a concept outside the `native` domain that reaches no native concept and has at least one field.
- An **AI step** is a site whose pipe is a PipeLLM, a PipeImgGen or a PipeStructure.
- A **condition routes on a verdict** when its routing reads exactly one field of one of its inputs, and that field is a field of the input's concept whose effective `part` is `verdict`. Its routing reads exactly the field `f` of its input `x` when its `expression` is the path `x.f`, whitespace around it ignored, or when its `expression_template` is `{{ x.f }}`, whitespace inside the braces ignored, with no text around it that the template would render: whitespace before it only when it opens with `{{-`, and after it nothing but a single line break, or any whitespace when it closes with `-}}`. A path of any other length reads no single field.
- A value **reaches a deliverable** when the main output, or a value a PipeDocGen site reads, is the value itself or derived from it. `PipeDocGen` is the operator [File Formats](./mthds-format.md#file-formats) describes, which this version of the standard does not define: an implementation that provides it lays its inputs out as a document, and the rules below read it where it is present.

## The Readings of a Step

### Stage

| Rule | The site | Stage |
|---|---|---|
| `stage.binding-step` | is a binding step | `support` |
| `stage.compose` | runs a PipeCompose | `support` |
| `stage.condition-on-verdict` | runs a PipeCondition that routes on a verdict | `judgment` |
| `stage.condition` | runs any other PipeCondition | none |
| `stage.group` | runs a PipeSequence, a PipeParallel or a PipeBatch, or is a batch site written as a step or a branch | none |
| `stage.verdict-output` | runs any other pipe whose output concept has a verdict field | `judgment` |
| `stage.doc-gen` | runs a PipeDocGen | `delivery` |
| `stage.speech-gen` | runs a PipeSpeechGen | `delivery` |
| `stage.search` | runs a PipeSearch | `research` |
| `stage.judge` | runs a PipeJudge | `judgment` |
| `stage.reads-reference` | runs a PipeExtract or a PipeTranscribe that reads a method input whose role is `reference` or `setting` | `support` |
| `stage.intake` | runs any other PipeExtract or PipeTranscribe | `intake` |
| `stage.writes-main-output` | is an AI step that makes the main output, directly or through batches and parallels alone: a batch gathers, or a parallel combines, the value it makes into the main output, at any depth | `drafting` |
| `stage.writes-toward-deliverable` | is an AI step whose output concept holds the `part` `body` or the `intent` `prose`, and whose output reaches a deliverable | `drafting` |
| `stage.ai-analysis` | is any other AI step | `analysis` |
| `stage.other` | runs any other pipe: a PipeFunc, or a contract-only signature | `analysis` |

`stage.reads-reference` reads the method input itself: a step that reads an item of it through a batch, or a field of it through a binding, does not read it. A method input's role is its [reading](#the-role-of-an-input), stated or derived.

### Task

The pipe type says what most steps do: a PipeExtract reads, a PipeSearch searches. Only a PipeLLM and a PipeStructure may do several kinds of work, so only they are given a derived task.

| Rule | The site | Task |
|---|---|---|
| `task.pipe-type` | runs anything but a PipeLLM or a PipeStructure | none |
| `task.verdict-output` | its output concept has a verdict field | `decision` |
| `task.choice-output` | its output concept reaches `native.Choice` or `native.YesNo` | `classification` |
| `task.reads-image` | an input its pipe declares has a concept that reaches `native.Image` | `inspection` |
| `task.prose-output` | its output concept holds the `part` `body` or the `intent` `prose` | `writing` |
| `task.rating-output` | its output concept reaches `native.Rating`, or holds the `intent` `rating` | `scoring` |
| `task.summary-output` | its output concept holds the `part` `summary` | `summarization` |
| `task.text-output` | its output concept reaches `native.Text` | `writing` |
| `task.document-to-structure` | an input its pipe declares has a concept that reaches `native.Document`, `native.Page` or `native.TextAndImages`, and its output concept is a structure of the method's own | `extraction` |
| `task.none` | any other PipeLLM or PipeStructure | none |

### Focus

A site's focus is derived from its stage reading, stated or derived, so a step whose hints state `stage = "judgment"` is `key` unless they state its focus too.

| Rule | The site's stage | Focus |
|---|---|---|
| `focus.support` | `support` | `minor` |
| `focus.judgment` | `judgment` | `key` |
| `focus.standard` | anything else, or none | `standard` |

### Stakes

Nothing in a method says reliably which mistake costs most, so stakes are never derived. A site whose pipe's hints state `stakes = "high"` reads as `high`, stated; any other site has no stakes, by the rule `stakes.unstated`.

### A Batch Read as One Step

A consumer may present a batch and the pipe it batches as one step, the batched pipe standing for the whole batch. That step reads key by key: each of stage, task, focus and stakes that the batch's own hints state is the batch's, stated; every other key is the reading of the batched pipe's site, at the batch's `item` site, with its source. When the batch's hints state its stage and neither the batch nor the batched pipe's site states a focus, the focus is derived again from that stage by the [focus rules](#focus), so a batch stated `support` over a step that reaches a verdict reads as `minor`. A batch over a batch is read from the inside out: the inner batch read as one step stands for the pipe the outer batch batches, and the outer batch's hints are laid over it the same way.

A batch written as a step or a branch carries no hints, so read as one step it reads as the pipe it batches.

## The Role of an Input

Each method input with no effective `role`, neither its slot's own nor one its concept declares along its refinement chain, reads by position:

| Rule | The input | Role |
|---|---|---|
| `role.first-file-input` | is the first file-valued input the main pipe declares | `subject` |
| `role.other-file-input` | is another file-valued input | `reference` |
| `role.non-file-input` | is not file-valued, and the main pipe declares a file-valued input | `context` |
| `role.first-input` | is the first input the main pipe declares, and none is file-valued | `subject` |
| `role.other-input` | is another input, and none is file-valued | `context` |

The order is the order in which the main pipe declares its inputs, every input counted, those that state a role included: when the first file-valued input states `role = "reference"`, the next file-valued one is not the first, and reads as `reference` too.

**File inputs read alike take one role.** Two or more file-valued method inputs that state no effective role, declare the same concept with the same multiplicity, and are read by the same sites, a non-empty set of them, are **read alike**: nothing the method says tells them apart. Each of them after the first the main pipe declares takes the first one's role, by the rule `role.read-alike`, whatever the rules above gave it. A panel review's `pictures` and `pages`, both `Image[]` and both read by the same two reviewers, are two subjects rather than a subject and a reference. The rule reads file-valued inputs only: two `Text` inputs read by one step, such as a `topic` and a `tone`, keep the roles their positions give them.

The **sites that read** a method input, for this rule, are the sites that read the input itself or a batch item taken from it, through any depth of batches, counting only these: a site whose pipe is an operator, a binding step, a batch site carrying a dotted `batch_over`, and a PipeCondition site, which counts only for the inputs it declares whose names its `expression` or `expression_template` uses as the root of a variable, a name inside a quoted string not counting. A PipeSequence, a PipeParallel, a PipeBatch and a batch site carrying a plain `batch_over` read nothing for this rule. Multiplicity is compared as single, open list (`X[]`) or a list of a fixed count, the count included, and `X[1]` is single.

## The Standing of a Value

A value's standing says what it is to a person reading the method: the deliverable they came for, a finding along the way, or working material.

| Rule | The value | Standing |
|---|---|---|
| `standing.method-input` | is a method input | `working` |
| `standing.main-output` | is the main output | `deliverable` |
| `standing.taken` | is a batch item, the result of a binding step, or the list a dotted `batch_over` binds: material taken from a value the method already holds | `working` |
| `standing.working-native` | has a concept that is `native.Page`, `native.TextAndImages`, `native.SearchResult`, `native.Html` or `native.JSON` | `working` |
| `standing.finding-field` | has a concept that holds the `part` `verdict`, `metric`, `evidence` or `summary` | `finding` |
| `standing.file` | is file-valued | `deliverable` |
| `standing.other` | is any other value | `working` |

## The Subject's Thread

The **subject's thread** is the material the method works on, followed from step to step: every value derived from a subject input.

- A method input whose role is `subject`, stated or derived, is on the thread, by the rule `thread.subject-input`.
- A value derived from a value on the thread is on it, by the rule `thread.derived`.
- A site is on the thread when it reads a value on the thread, or when it runs a controller and a site below it is on the thread.

A method none of whose inputs is a subject, such as one that takes no input, has an empty thread.

## Support and Plumbing

Two of the standard's ideas sound alike and answer different questions. A step in the `support` stage plays a supporting part in the method: it assembles what other steps need. A **plumbing** step is one a view of a run does not show, because a person following the run does not wait on it ([What a Run Shows](./mthds-format.md#what-a-run-shows)). Neither decides the other: a PipeExtract reading the company playbook is `support`, by `stage.reads-reference`, and a step a run shows, since a person waits on a slow extraction; a PipeFunc returning no file is plumbing in a run, and `analysis` here, since its code may compute the figure the method exists for.

## Versioning of the Rules

The rules on this page, their names and their order are pinned per standard version, as the [hint vocabularies](./intent-hints.md#vocabulary-growth-and-versioning) are: an implementation of standard version `V` reads a method by the rules of the greatest version less than or equal to `V` that pinned them. No rule changes what a document is or whether it is valid, so a change to a rule is a **MINOR** change of the standard (see [Versioning](./versioning.md#what-bumps-the-standard-version)), marked breaking in the changelog when it changes a reading a consumer presents. A rule name, once defined, is never reused with a different meaning.

The rules were first pinned at `13.0.0`, and no later version has changed them.
