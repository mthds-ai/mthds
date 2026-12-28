# Error Codes

Every code of the MTHDS core error registry has a page here, at the URL a problem's `type` names: `https://mthds.ai/errors/<code>`. Each page says what its code means, who must act and what to do, and gives the code's steps, parameters and templates. The last column says whether the output marker [`??`](../language/optionality.md#tolerating-a-failure) tolerates a failure with the code. The [Error Registry](../spec/error-registry.md) page describes the registry itself, and the [HTTP Runner Protocol](../spec/protocol.md#errors) how a problem document carries a code.

These pages are generated from the registry's data, which is published with every release of the standard as [`mthds-error-registry.json`](../spec/openapi/mthds-error-registry.json). This is version `14.0.0` of the registry.

## Extension prefixes

A code that is not a core code starts with a registered prefix, and its page is published by the prefix's owner, under the base URL the prefix is registered with.

| Prefix | Owner | Base URL |
|---|---|---|
| `pipelex.` | Pipelex | <https://docs.pipelex.com/errors> |

## request

The HTTP request itself, before any run.

| Code | Title | Domain | Retry | Status | Tolerated by `??` |
|---|---|---|---|---|---|
| [`request.malformed`](request/malformed.md) | The request body cannot be parsed | `input` | `no` | `422` | no |
| [`request.invalid`](request/invalid.md) | The request does not match the route's schema | `input` | `no` | `422` | no |
| [`request.too_large`](request/too_large.md) | The request exceeds a size limit | `input` | `no` | `413` | no |
| [`request.not_found`](request/not_found.md) | No such route | `input` | `no` | `404` | no |
| [`request.method_not_allowed`](request/method_not_allowed.md) | The route does not accept this HTTP method | `input` | `no` | `405` | no |
| [`request.unsupported`](request/unsupported.md) | The request uses a form this runtime does not accept | `input` | `no` | `422` | no |
| [`request.idempotency_conflict`](request/idempotency_conflict.md) | The idempotency key was used for a different request | `input` | `no` | `409` | no |
| [`request.idempotency_key_in_use`](request/idempotency_key_in_use.md) | A request under this idempotency key is still running | `runtime` | `yes` | `409` | no |
| [`request.already_executed`](request/already_executed.md) | The request already ran and its answer is not kept | `input` | `no` | `409` | no |
| [`request.pipe_not_found`](request/pipe_not_found.md) | The selected pipe is not in the method | `input` | `no` | `422` | no |
| [`request.pipe_ambiguous`](request/pipe_ambiguous.md) | The pipe selection matches several pipes | `input` | `no` | `422` | no |
| [`request.pipe_unspecified`](request/pipe_unspecified.md) | No pipe is selected | `input` | `no` | `422` | no |
| [`request.blobs_missing`](request/blobs_missing.md) | The runner does not hold some files sent by hash | `input` | `no` | `422` | no |

## auth

Credentials and permissions.

| Code | Title | Domain | Retry | Status | Tolerated by `??` |
|---|---|---|---|---|---|
| [`auth.missing_credential`](auth/missing_credential.md) | No credential was sent | `account` | `no` | `401` | no |
| [`auth.invalid_credential`](auth/invalid_credential.md) | The credential was refused | `account` | `no` | `401` | no |
| [`auth.credential_expired`](auth/credential_expired.md) | The credential has expired | `account` | `no` | `401` | no |
| [`auth.forbidden`](auth/forbidden.md) | The credential does not permit this | `account` | `no` | `403` | no |

## account

The account's limits.

| Code | Title | Domain | Retry | Status | Tolerated by `??` |
|---|---|---|---|---|---|
| [`account.rate_limited`](account/rate_limited.md) | The account is over its request rate | `account` | `yes` | `429` | no |
| [`account.quota_exhausted`](account/quota_exhausted.md) | The account's quota is used up | `account` | `no` | `429` | yes, and it stops a batch |

## input

A run's inputs.

| Code | Title | Domain | Retry | Status | Tolerated by `??` |
|---|---|---|---|---|---|
| [`input.missing`](input/missing.md) | A required input is missing | `input` | `no` | `422` | no |
| [`input.unexpected`](input/unexpected.md) | An input the method does not declare | `input` | `no` | `422` | no |
| [`input.wrong_concept`](input/wrong_concept.md) | An input is not of the kind the method declares | `input` | `no` | `422` | no |
| [`input.wrong_multiplicity`](input/wrong_multiplicity.md) | An input has the wrong form or the wrong number of items | `input` | `no` | `422` | no |
| [`input.invalid`](input/invalid.md) | An input does not have the structure the method declares | `input` | `no` | `422` | yes |
| [`input.file_unreadable`](input/file_unreadable.md) | An input file cannot be read | `input` | `no` | `422` | yes |
| [`input.file_type_unsupported`](input/file_type_unsupported.md) | An input file's type is not supported here | `input` | `no` | `422` | yes |
| [`input.too_large`](input/too_large.md) | An input exceeds a size limit | `input` | `no` | `422` | yes |
| [`input.reference_not_found`](input/reference_not_found.md) | An input refers to something that does not exist | `input` | `no` | `422` | yes |
| [`input.url_unreachable`](input/url_unreachable.md) | An input's URL could not be fetched | `input` | `yes` | `422` | yes |

## method

The method as written, the validation vocabulary included.

| Code | Title | Domain | Retry | Status | Tolerated by `??` |
|---|---|---|---|---|---|
| [`method.invalid`](method/invalid.md) | The method does not validate | `method` | `no` | `422` | no |
| [`method.syntax`](method/syntax.md) | The method does not parse | `method` | `no` | `422` | no |
| [`method.schema_violation`](method/schema_violation.md) | The method breaks a rule of the language | `method` | `no` | `422` | no |
| [`method.not_found`](method/not_found.md) | No method at this address | `input` | `no` | `404` | no |
| [`method.ambiguous`](method/ambiguous.md) | The method address matches several methods | `input` | `no` | `422` | no |
| [`method.fetch_failed`](method/fetch_failed.md) | The method could not be fetched | `runtime` | `yes` | `502` | no |
| [`method.package_invalid`](method/package_invalid.md) | The method's package breaks a package rule | `method` | `no` | `422` | no |
| [`method.dependency_missing`](method/dependency_missing.md) | A dependency of the method is not available | `method` | `no` | `422` | no |
| [`method.dependency_invalid`](method/dependency_invalid.md) | A dependency of the method does not load | `method` | `no` | `422` | no |
| [`method.resource_missing`](method/resource_missing.md) | A file the method refers to is not in its tree | `method` | `no` | `422` | no |
| [`method.concept_unresolved`](method/concept_unresolved.md) | The method names a concept no library declares | `method` | `no` | `422` | no |
| [`method.pipe_unresolved`](method/pipe_unresolved.md) | The method names a pipe that does not exist | `method` | `no` | `422` | no |
| [`method.pipe_not_exported`](method/pipe_not_exported.md) | The method calls a pipe its dependency does not export | `method` | `no` | `422` | no |
| [`method.ref_ambiguous`](method/ref_ambiguous.md) | A reference matches several declarations | `method` | `no` | `422` | no |
| [`method.name_conflict`](method/name_conflict.md) | A name is declared twice or collides with a reserved one | `method` | `no` | `422` | no |
| [`method.cycle`](method/cycle.md) | Declarations form a cycle | `method` | `no` | `422` | no |
| [`method.identifier_invalid`](method/identifier_invalid.md) | A name is not a valid identifier | `method` | `no` | `422` | no |
| [`method.pipe_type_invalid`](method/pipe_type_invalid.md) | A pipe's type is missing, unknown or retired | `method` | `no` | `422` | no |
| [`method.signature_mismatch`](method/signature_mismatch.md) | A pipe differs from its signature | `method` | `no` | `422` | no |
| [`method.not_runnable`](method/not_runnable.md) | The method still holds pipe signatures | `method` | `no` | `422` | no |
| [`method.input_undeclared`](method/input_undeclared.md) | A pipe reads an input it does not declare | `method` | `no` | `422` | no |
| [`method.input_unused`](method/input_unused.md) | A pipe declares an input it never reads | `method` | `no` | `422` | no |
| [`method.input_concept_mismatch`](method/input_concept_mismatch.md) | A pipe's input concept does not fit its use | `method` | `no` | `422` | no |
| [`method.output_concept_mismatch`](method/output_concept_mismatch.md) | A pipe's output concept does not fit | `method` | `no` | `422` | no |
| [`method.output_multiplicity_mismatch`](method/output_multiplicity_mismatch.md) | A pipe's declared multiplicity does not fit its use | `method` | `no` | `422` | no |
| [`method.wiring_invalid`](method/wiring_invalid.md) | A pipe's wiring does not give it what it reads | `method` | `no` | `422` | no |
| [`method.field_path_unresolved`](method/field_path_unresolved.md) | A path names a field its concept does not have | `method` | `no` | `422` | no |
| [`method.binding_step_invalid`](method/binding_step_invalid.md) | A binding step is malformed | `method` | `no` | `422` | no |
| [`method.optional_marker_invalid`](method/optional_marker_invalid.md) | An optional marker is misplaced | `method` | `no` | `422` | no |
| [`method.optional_unhandled`](method/optional_unhandled.md) | An optional value reaches a place that needs a required one | `method` | `no` | `422` | no |
| [`method.template_invalid`](method/template_invalid.md) | A template in the method is invalid | `method` | `no` | `422` | no |
| [`method.template_private_name`](method/template_private_name.md) | A template reads a name reserved to the runtime | `method` | `no` | `422` | no |
| [`method.function_invalid`](method/function_invalid.md) | A function the method declares cannot be used | `method` | `no` | `422` | no |
| [`method.concept_invalid`](method/concept_invalid.md) | A concept's structure cannot be built or described | `method` | `no` | `422` | no |
| [`method.choice_option_dubious`](method/choice_option_dubious.md) | A string choice option is empty or repeated | `method` | `no` | none (warning) | not applicable |
| [`method.contract_fact_invalid`](method/contract_fact_invalid.md) | A contract fact is misplaced or invalid | `method` | `no` | `422` | no |
| [`method.model_setting_invalid`](method/model_setting_invalid.md) | A model setting in the method is invalid | `method` | `no` | `422` | no |
| [`method.mock_unsatisfiable`](method/mock_unsatisfiable.md) | The dry run cannot mock an output concept | `method` | `no` | `422` | no |
| [`method.changed_concurrently`](method/changed_concurrently.md) | A method file changed while it was being fixed | `runtime` | `yes` | `409` | no |
| [`method.hint_invalid`](method/hint_invalid.md) | A hint is not understood | `method` | `no` | none (warning) | not applicable |
| [`method.input_presence_vacuous`](method/input_presence_vacuous.md) | A presence check always holds | `method` | `no` | none (warning) | not applicable |
| [`method.optional_force_redundant`](method/optional_force_redundant.md) | An optional force is redundant | `method` | `no` | none (warning) | not applicable |

## pipe

A pipe failing at run time because of what the method does.

| Code | Title | Domain | Retry | Status | Tolerated by `??` |
|---|---|---|---|---|---|
| [`pipe.output_multiplicity`](pipe/output_multiplicity.md) | A step produced a list instead of one result, or the reverse | `method` | `no` | `422` | no |
| [`pipe.output_invalid`](pipe/output_invalid.md) | A step's result does not have the structure the method declares | `method` | `no` | `422` | no |
| [`pipe.function_raised`](pipe/function_raised.md) | The method's function failed | `method` | `no` | `422` | yes |
| [`pipe.function_timed_out`](pipe/function_timed_out.md) | The method's function ran past its time limit | `method` | `no` | `422` | yes |
| [`pipe.template_render_failed`](pipe/template_render_failed.md) | A template in the method could not be filled in | `method` | `no` | `422` | no |
| [`pipe.template_budget_exceeded`](pipe/template_budget_exceeded.md) | A template in the method tried to do more than it may | `method` | `no` | `422` | no |
| [`pipe.condition_unmatched`](pipe/condition_unmatched.md) | A condition matched no outcome | `method` | `no` | `422` | yes |
| [`pipe.condition_refused`](pipe/condition_refused.md) | The method refused these inputs | `input` | `no` | `422` | yes |
| [`pipe.binding_failed`](pipe/binding_failed.md) | A step could not find a field in the value it reads | `method` | `no` | `422` | yes |
| [`pipe.input_unresolved`](pipe/input_unresolved.md) | A step could not read a value it needs | `method` | `no` | `422` | no |
| [`pipe.forced_input_absent`](pipe/forced_input_absent.md) | A value the method counts on was missing | `method` | `no` | `422` | yes |
| [`pipe.prompt_empty`](pipe/prompt_empty.md) | A step's prompt came out empty | `input` | `no` | `422` | yes |
| [`pipe.prompt_too_long`](pipe/prompt_too_long.md) | A step's prompt came out longer than its model takes | `input` | `no` | `422` | yes |
| [`pipe.stack_overflow`](pipe/stack_overflow.md) | The run nested its steps deeper than the limit | `method` | `no` | `422` | no |

## model

The model a step names.

| Code | Title | Domain | Retry | Status | Tolerated by `??` |
|---|---|---|---|---|---|
| [`model.unknown`](model/unknown.md) | The method names a model that does not exist | `method` | `no` | `422` | no |
| [`model.unavailable`](model/unavailable.md) | This deployment serves no backend for the model | `operator` | `no` | `501` | no |
| [`model.unspecified`](model/unspecified.md) | No model is named for this step | `method` | `no` | `422` | no |
| [`model.capability_unsupported`](model/capability_unsupported.md) | The model cannot do what the step asks | `method` | `no` | `422` | no |
| [`model.context_exceeded`](model/context_exceeded.md) | The inputs exceed what the model can read | `input` | `no` | `422` | yes |
| [`model.output_truncated`](model/output_truncated.md) | The model's answer was cut off at the method's length limit | `method` | `no` | `422` | yes |
| [`model.output_schema_mismatch`](model/output_schema_mismatch.md) | The model's answer did not have the expected structure | `runtime` | `yes` | `502` | yes |
| [`model.speaker_missing`](model/speaker_missing.md) | The model did not name a speaker for part of the recording | `method` | `no` | `422` | yes |
| [`model.content_refused`](model/content_refused.md) | The provider refused the content | `input` | `no` | `422` | yes |
| [`model.no_result`](model/no_result.md) | The model found nothing for this request | `input` | `no` | `422` | yes |

## provider

The inference provider behind a model.

| Code | Title | Domain | Retry | Status | Tolerated by `??` |
|---|---|---|---|---|---|
| [`provider.rate_limited`](provider/rate_limited.md) | The provider is rate limiting this deployment | `runtime` | `yes` | `429` | yes |
| [`provider.unavailable`](provider/unavailable.md) | The provider is unavailable | `runtime` | `yes` | `502` | yes |
| [`provider.timeout`](provider/timeout.md) | The provider did not answer in time | `runtime` | `yes` | `504` | yes |
| [`provider.failed`](provider/failed.md) | The provider failed | `runtime` | `yes` | `502` | yes |
| [`provider.response_invalid`](provider/response_invalid.md) | The provider's answer could not be used | `runtime` | `yes` | `502` | yes |
| [`provider.credential_refused`](provider/credential_refused.md) | The provider refused this deployment's credential | `operator` | `no` | `502` | yes |
| [`provider.quota_exhausted`](provider/quota_exhausted.md) | This deployment's provider account is out of quota | `operator` | `no` | `502` | yes, and it stops a batch |
| [`provider.outcome_unknown`](provider/outcome_unknown.md) | The provider call may have taken effect | `runtime` | `yes` | `502` | yes |

## run

A run's lifecycle and its reads.

| Code | Title | Domain | Retry | Status | Tolerated by `??` |
|---|---|---|---|---|---|
| [`run.not_found`](run/not_found.md) | No such run | `input` | `no` | `404` | no |
| [`run.failed`](run/failed.md) | The run did not succeed | `runtime` | `no` | `409` | no |
| [`run.not_finished`](run/not_finished.md) | The run has not finished | `runtime` | `yes` | `409` | no |
| [`run.cancelled`](run/cancelled.md) | The run was cancelled by its caller | `input` | `yes` | `409` | no |
| [`run.timed_out`](run/timed_out.md) | The run passed its time limit | `method` | `no` | `422` | no |
| [`run.lost`](run/lost.md) | The run's outcome is lost | `runtime` | `outcome_unknown` | `500` | no |
| [`run.outcome_unknown`](run/outcome_unknown.md) | The runtime cannot tell whether the run started or finished | `runtime` | `outcome_unknown` | `502` | no |
| [`run.already_ended`](run/already_ended.md) | The run has already ended | `input` | `no` | `409` | no |
| [`run.answer_not_kept`](run/answer_not_kept.md) | The run's answer was not kept | `input` | `no` | `409` | no |
| [`run.results_not_stored`](run/results_not_stored.md) | The run's results were not stored | `input` | `no` | `404` | no |
| [`run.terminated`](run/terminated.md) | The run was stopped by an operator or an erasure | `operator` | `no` | `409` | no |

## security

Refusals made for safety. An implementation may also record each one as a security event.

| Code | Title | Domain | Retry | Status | Tolerated by `??` |
|---|---|---|---|---|---|
| [`security.input_url_refused`](security/input_url_refused.md) | A URL in the request was refused | `input` | `no` | `422` | no |
| [`security.method_url_refused`](security/method_url_refused.md) | A URL the method names was refused | `method` | `no` | `422` | no |
| [`security.provider_url_refused`](security/provider_url_refused.md) | A URL a provider returned was refused | `runtime` | `no` | `502` | no |
| [`security.input_path_refused`](security/input_path_refused.md) | A path the caller supplied was refused | `input` | `no` | `422` | no |
| [`security.method_path_refused`](security/method_path_refused.md) | A path the method names was refused | `method` | `no` | `422` | no |
| [`security.template_refused`](security/template_refused.md) | A template in the method reached for something it may not use | `method` | `no` | `422` | no |
| [`security.schema_refused`](security/schema_refused.md) | The method declares an output structure the runtime refuses | `method` | `no` | `422` | no |
| [`security.integrity_mismatch`](security/integrity_mismatch.md) | A dependency's content differs from its lock | `method` | `no` | `422` | no |

## runtime

The runtime itself.

| Code | Title | Domain | Retry | Status | Tolerated by `??` |
|---|---|---|---|---|---|
| [`runtime.unexpected`](runtime/unexpected.md) | An unexpected error occurred | `runtime` | `no` | `500` | no |
| [`runtime.misconfigured`](runtime/misconfigured.md) | The runtime is misconfigured | `operator` | `no` | `500` | no |
| [`runtime.unavailable`](runtime/unavailable.md) | The runtime or a service it depends on is unavailable | `runtime` | `yes` | `503` | yes |
| [`runtime.unsupported`](runtime/unsupported.md) | This runtime cannot do what was asked | `operator` | `no` | `501` | no |

## client

What a client detects itself, and never receives as a response body.

| Code | Title | Domain | Retry | Status | Tolerated by `??` |
|---|---|---|---|---|---|
| [`client.unreachable`](client/unreachable.md) | The runtime could not be reached | `runtime` | `yes` | none (client) | not applicable |
| [`client.timeout`](client/timeout.md) | The runtime did not answer in time | `runtime` | `yes` | none (client) | not applicable |
| [`client.response_unreadable`](client/response_unreadable.md) | The runtime's answer could not be read | `runtime` | `no` | none (client) | not applicable |
| [`client.outcome_unknown`](client/outcome_unknown.md) | The call may have created a run | `runtime` | `outcome_unknown` | none (client) | not applicable |
| [`client.follow_failed`](client/follow_failed.md) | Following a started run stopped | `runtime` | `outcome_unknown` | none (client) | not applicable |
| [`client.not_configured`](client/not_configured.md) | The client has no usable configuration | `input` | `no` | none (client) | not applicable |
| [`client.argument_invalid`](client/argument_invalid.md) | An argument was refused before sending | `input` | `no` | none (client) | not applicable |
| [`client.file_unreadable`](client/file_unreadable.md) | A local file cannot be read | `input` | `no` | none (client) | not applicable |
| [`client.write_failed`](client/write_failed.md) | A local file could not be written | `input` | `no` | none (client) | not applicable |
| [`client.target_exists`](client/target_exists.md) | The target already exists | `input` | `no` | none (client) | not applicable |
| [`client.workspace_busy`](client/workspace_busy.md) | Local files changed underneath the client | `runtime` | `yes` | none (client) | not applicable |
| [`client.output_mismatch`](client/output_mismatch.md) | An output does not match the generated types | `input` | `no` | none (client) | not applicable |
| [`client.link_refused`](client/link_refused.md) | A download link was refused | `operator` | `no` | none (client) | not applicable |
| [`client.download_limit_exceeded`](client/download_limit_exceeded.md) | A download passed the client's limit | `input` | `no` | none (client) | not applicable |
| [`client.aborted`](client/aborted.md) | The call was stopped by the caller | `input` | `yes` | none (client) | not applicable |
| [`client.tool_missing`](client/tool_missing.md) | A local tool the client needs is missing | `input` | `no` | none (client) | not applicable |
| [`client.tool_outdated`](client/tool_outdated.md) | A local tool is too old | `input` | `no` | none (client) | not applicable |
