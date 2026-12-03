# MVP+1 demo requirements: Lock Server

## 1. Scope

This document lists the Lock Server work for the MVP+1 demo. The shared contracts (record profiles, link status, indexes, API) are defined in `lock-mvp1-demo-identity-correlation.md` (the main document). If this document and the main document disagree, the main document wins and this document must be fixed.

Lock must:

- accept two new event kinds and one new optional context on `CAPABILITY_INVOKED`;
- apply the correlation rule per event kind;
- compute link status and findings;
- maintain three new indexes;
- serve two new query endpoints with a new scope;
- apply search and evidence retention.

Keywords MUST, SHOULD, and MAY follow RFC 2119.

## 2. Current state

Checked on jans `main`, commit `0bdb55fe8f0`. Paths are relative to `jans-lock/lock-server/service/src/main/java/io/jans/lock/`.

| Area | Current behavior | Code |
|---|---|---|
| Event catalog | `AUTHORIZATION_DECISION`, `CAPABILITY_INVOKED`, `RUNTIME_EFFECT` | `service/trace/TraceConstants.java` (`EVENT_KINDS`) |
| Execution pair | Required on every record | `service/trace/parse/CommonAssertionValidator.java` |
| Per-kind validation | One validator per kind, selected by a registry | `service/trace/validate/EventKindValidatorRegistry.java` and the `*Validator.java` classes |
| Correlation | Execution and token correlation | `service/trace/correlation/TraceCorrelationService.java` |
| Storage and keys | Records, receipts, index keys | `service/trace/store/TraceStore.java`, `TraceKeys.java` |
| Retrieval | Record search, record by ID, execution by ID | `service/trace/retrieve/TraceRetrievalService.java`, `service/ws/rs/trace/TraceRestWebService.java` |
| Scopes | `trace.write`, `trace.readonly`, `trace.admin` | `ApiAccessConstants`, `@ProtectedApi` and `@ProtectedCedarlingApi` on endpoints |
| Search conventions | RFC 3339 times; paging with `start` and `count` (1–1000) | `GET /audit/trace/records` |

## 3. Requirements

### 3.1 Ingestion

| ID | Requirement | Main doc |
|---|---|---|
| LOCK-1 | Lock MUST add `AUTHENTICATION_EVENT` and `EXECUTION_STARTED` to the event catalog. Producer key registration MUST accept both kinds in `authorized_event_kinds`. | §7.1 |
| LOCK-2 | For `AUTHENTICATION_EVENT`, Lock MUST require `trace.session_id` and `trace.session_issuer`. The execution pair is optional. If one of `trace_execution_id` and `execution_authority` is present, the other MUST be present, else Lock rejects the record. | §5.1, §7.1 |
| LOCK-3 | For `EXECUTION_STARTED`, Lock MUST require the execution pair (MVP rule) and, in MVP+1, the session pair. | §6.2 |
| LOCK-4 | All other kinds MUST keep the MVP correlation rule. | §7.1 |
| LOCK-5 | `session_id` MUST follow the length limit of `trace_execution_id`. `session_issuer` MUST be an `https` issuer URL (`http` only for `localhost`), the same rule as the other issuer fields of the record. Unlike `tokens[]` issuers (MVP §7.3), the Cedarling custom-issuer URN form `urn:jans:cedarling:custom-issuer:<name>` is not accepted, because a session is always issued by an OP. | §6.1 |
| LOCK-6 | `AUTHENTICATION_EVENT` schema: `event.outcome` is `SUCCESS` or `FAILURE` (required). `event.auth_method` is a non-empty string (required). `event.acr` is an optional string. `event.amr` is an optional array of strings. `subject.human_principal` with non-empty `issuer` and `sub` is required when `outcome` is `SUCCESS`. Lock MUST reject `decision`, `decisions[]`, `invocation`, `invocations[]`, and `trace.policy` on this kind. | §6.1 |
| LOCK-7 | `EXECUTION_STARTED` schema: Lock MUST accept only the bootstrap form in MVP+1. Required: `subject.workload_id`; `subject.human_sponsor` with `issuer` and `sub`; `event.bootstrap.source_token_fingerprint`; `event.bootstrap.source_token_ref`; `event.bootstrap.issued_token_ref`; `event.bootstrap.initial_capability_constraints` (object); `event.bootstrap.exchange_context` with `grant_type`, `requested_token_type`, and `exchange_service_id`. Optional: `event.bootstrap.upstream_token_ref`. All token references MUST follow the `tokens[]` entry rules, including the rejection of raw JWS or JWE values (MVP §7.3). `token_type` values are producer-defined; in the demo they are `id-jag`, `id_token`, and `access_token`. Lock MUST reject `decision`, `invocation`, and `trace.policy` on this kind. | §6.2 |
| LOCK-8 | `relationship_type: authenticated_by` MUST be accepted only on `EXECUTION_STARTED`, at most once per record. Lock MUST reject it on other kinds. Lock MUST NOT check the parent at ingestion. | §7.1 |
| LOCK-9 | `CAPABILITY_INVOKED` MAY carry `event.target` with non-empty `resource_type` and `resource_id` (at most 512 characters each, as for facts). Lock MUST reject the record if `target.resource_type` differs from `invocation.resource_type`, or if `target` appears together with `invocations[]`. The rule that rejects `resource_id` inside the `invocation` fact MUST stay unchanged. | §6.4 |
| LOCK-10 | Behavior for `AUTHORIZATION_DECISION`, `CAPABILITY_INVOKED` without `target`, and `RUNTIME_EFFECT` MUST stay unchanged. | — |

### 3.2 Derived links, findings, and status

| ID | Requirement | Main doc |
|---|---|---|
| LOCK-11 | Lock MUST derive `execution → associated_session` from the session fields of the bootstrap record, and `parent_record` edges from `parent_record_ids`. Lock MUST NOT infer a missing edge. | §7.2 |
| LOCK-12 | Each link in a query result MUST carry `status` and `reason` exactly as defined in the main document §7.2. | §7.2 |
| LOCK-13 | Invocation to decision (`authorized`): `pending/record_not_received` if the decision is missing; `conflict/execution_mismatch` if the execution pairs differ. | §7.2 |
| LOCK-14 | Execution to bootstrap: `pending/record_not_received` if no bootstrap record exists for the execution pair; `conflict/multiple_candidates` if more than one exists; `conflict/token_mismatch` if the invocation `tokens[]` does not contain the bootstrap `issued_token_ref`. Tokens match on `(issuer, jti)`, or on `(issuer, fingerprint)` when no `jti` exists. `token_type` MUST NOT be compared. | §6.3, §7.2 |
| LOCK-15 | Bootstrap to authentication (`authenticated_by`): `pending/no_reference` if the bootstrap record has no such edge; `pending/record_not_received` if the parent is missing; `conflict/wrong_parent_kind` if the parent is not an `AUTHENTICATION_EVENT`; `conflict/session_mismatch` if the sessions differ. | §6.2, §7.2 |
| LOCK-16 | A link whose target was deleted by evidence retention MUST be `removed/retention`. | §7.5 |
| LOCK-17 | Status MUST reflect records that arrived after the first query. Computing status at query time is the recommended approach for the demo. | §7.2 |

### 3.3 Indexes

All indexes are derived data. Lock MUST be able to rebuild them from the stored records.

| ID | Requirement | Main doc |
|---|---|---|
| LOCK-18 | Session index: `(evidence_domain_id, session_issuer, session_id)` to records. | §7.3 |
| LOCK-19 | Initiator index: `(evidence_domain_id, human_sponsor.issuer, human_sponsor.sub, signed_at)` from bootstrap `EXECUTION_STARTED` records only. | §7.3 |
| LOCK-20 | Resource index: `(evidence_domain_id, target.resource_type, target.resource_id, signed_at)` from `CAPABILITY_INVOKED` records with `target`. | §7.3 |

### 3.4 Retrieval API

| ID | Requirement | Main doc |
|---|---|---|
| LOCK-21 | `GET <base>/executions` with required `person_issuer`, `person_sub`, `from`, `to`, and optional `cursor` and `count`. It returns the executions whose bootstrap record has this `human_sponsor` and a `signed_at` in the period. Each item contains: the execution pair, `started_at` (bootstrap `signed_at`), `workload_id`, the session pair, the bootstrap record reference, and the authentication link with status. | §7.4 |
| LOCK-22 | `GET <base>/invocations` with required `resource_type`, `resource_id`, `from`, `to`, and optional `cursor` and `count`. Each item contains: the invocation record reference, `invoked_at` (`signed_at`), `action`, `outcome`, `workload_id`, the execution pair, the initiator `(issuer, sub)` only when the bootstrap link is `resolved`, the decision, bootstrap, and authentication links with status, and the findings. When the bootstrap link is `pending` or `conflict`, the initiator is omitted, so that a missing or conflicting OP record cannot produce a wrong conclusion about who started the operation (main doc §7.2). | §7.4 |
| LOCK-23 | `from` and `to` use RFC 3339, like `GET /records`. The interval is half-open: `from` is inclusive, `to` is exclusive. | §7.4 |
| LOCK-24 | Paging uses an opaque `cursor` and `count` (1–1000, default 100). Results are ordered by time, then by record identity, so paging is stable. | §7.4 |
| LOCK-25 | Errors use the existing TRACE error body. A missing or invalid parameter returns `400 invalid_request`. | — |
| LOCK-26 | The existing `GET <base>/executions/{trace_execution_id}` MUST keep its behavior. The new collection query on `/executions` MUST NOT break it. | §7.4 |

### 3.5 Access, audit, and retention

| ID | Requirement | Main doc |
|---|---|---|
| LOCK-27 | Both new endpoints MUST require a new scope (proposed name `https://jans.io/oauth/lock/trace.investigate`). `trace.readonly` alone MUST NOT be sufficient. Add the scope wherever the existing Lock scopes are defined and registered, and protect the endpoints like the existing ones (`@ProtectedApi`, `@ProtectedCedarlingApi`). | §7.5 |
| LOCK-28 | Results MUST be limited to the evidence domain of the calling client, as for the existing retrieval endpoints. | §7.5 |
| LOCK-29 | Lock MUST log every call to the new endpoints: client ID, parameters, time, and result count. It MUST NOT log the result content. | §7.5 |
| LOCK-30 | Search retention MUST be configurable, default 90 days. Index entries older than this MUST NOT be returned. | §7.5 |
| LOCK-31 | Evidence retention MUST be a separate setting. Removing index entries MUST NOT be described as removing personal data from signed records. | §7.5 |
| LOCK-32 | Lock MAY add a switch that restricts `human_principal` and `human_sponsor` in the existing `trace.readonly` responses. Not required for the demo. | §7.5 |

## 4. Configuration

New settings. The developer chooses the property names and follows the existing Lock TRACE configuration conventions.

- search retention in days (default 90);
- evidence retention, if Lock does not already have one;
- maximum page size for the new endpoints;
- the scope name for the new endpoints.

## 5. Acceptance tests

| ID | Test |
|---|---|
| LOCK-T1 | `AUTHENTICATION_EVENT` with the session pair and no execution pair is accepted. |
| LOCK-T2 | `AUTHENTICATION_EVENT` without `session_id` or without `session_issuer` is rejected. |
| LOCK-T3 | `AUTHENTICATION_EVENT` with only one field of the execution pair is rejected. |
| LOCK-T4 | `AUTHENTICATION_EVENT` with a `decision` member is rejected. |
| LOCK-T5 | `EXECUTION_STARTED` without `human_sponsor`, without the session pair, or with a raw JWS in a token reference is rejected. |
| LOCK-T6 | `authenticated_by` on `CAPABILITY_INVOKED` is rejected. |
| LOCK-T7 | `CAPABILITY_INVOKED` with `target.resource_type` different from `invocation.resource_type` is rejected. |
| LOCK-T8 | A record of a new kind signed by a key without that kind in `authorized_event_kinds` is rejected as in the MVP. |
| LOCK-T9 | Full chain submitted in order: `/invocations` returns all links `resolved`, and the initiator is correct. |
| LOCK-T10 | Invocation submitted before the bootstrap record: the bootstrap link is `pending/record_not_received`, then `resolved` after the bootstrap record arrives. |
| LOCK-T11 | Invocation `tokens[]` does not contain the bootstrap `issued_token_ref`: `conflict/token_mismatch`. |
| LOCK-T12 | Bootstrap record without `authenticated_by`: `pending/no_reference`. Parent in another session: `conflict/session_mismatch`. |
| LOCK-T13 | Two executions in one session with two authentications: each execution shows its own authentication record. |
| LOCK-T14 | `/executions` and `/invocations` respect `[from, to)` at both boundaries. |
| LOCK-T15 | A client with only `trace.readonly` gets `403` on both new endpoints. A client from another evidence domain gets no records. |
| LOCK-T16 | Every call to the new endpoints produces one audit log entry without result content. |
| LOCK-T17 | All existing MVP acceptance tests pass. |

## 6. Dependencies

- The developer can start without jans-auth and the gateway. Test records can be signed with the existing test key kit (`TraceTestKeys`) or with `jans-trace-core`.
- The record shapes come from the main document §6. A change there needs a matching change here.

## 7. Out of scope

- gRPC versions of the new endpoints.
- `FIDO_CEREMONY`, `RUNTIME_EFFECT` changes, unattributed evidence, and `CORRELATION_ASSERTED`.
- Resolving an email to `sub`. The caller does this.

## 8. Open items

1. Service namespace in `target` and in the resource index key (main doc §12, item 3).
2. A signed observation time in addition to `signed_at` (main doc §12, item 4).
3. Reconciliation of the session-scoped rule and `human_principal` with `design.md` (main doc §12, item 5).
