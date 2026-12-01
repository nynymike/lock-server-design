# MVP+1 demo requirements: demo gateway with embedded Cedarling

## 1. Scope

This document lists the work for the demo gateway, the PEP between the agent app and the Reports API. The gateway embeds Cedarling as the PDP. The shared contracts are defined in `lock-mvp1-demo-identity-correlation.md` (the main document). If this document and the main document disagree, the main document wins and this document must be fixed.

The gateway must:

- validate the agent token;
- ask Cedarling for a decision, with the TRACE context from the token;
- forward allowed calls to the Reports API;
- emit `CAPABILITY_INVOKED` with the concrete target.

Cedarling needs no code change. It emits `AUTHORIZATION_DECISION` itself.

Keywords MUST, SHOULD, and MAY follow RFC 2119.

## 2. Current state

The gateway is a new component. Relevant existing code, checked on jans `main`, commit `0bdb55fe8f0`:

| Area | Current behavior | Code |
|---|---|---|
| TRACE context for Cedarling | The host passes `TraceContext(execution_id, execution_authority, workload_id)` through `AuthorizeOptions::with_trace`. | `jans-cedarling/cedarling/src/authz/options.rs` |
| Bindings with TRACE context | Python and UniFFI (Java, Kotlin) expose the TRACE context. Other bindings were not checked. | `bindings/cedarling_python/src/authorize/trace_context.rs`, `bindings/cedarling_uniffi/src/lib.rs` |
| Decision record ID | Cedarling uses the request ID as the `record_id` of the decision record. The authorize result returns `request_id`. Confirmed by code reading only. | `cedarling/src/trace/recorder.rs`, `cedarling/src/authz/authorize_result.rs` |
| Decision record content | Cedarling fills `tokens[]` from the tokens it used, and the policy block. | `cedarling/src/authz/mod.rs` |
| Signing library | `jans-trace-core` canonicalizes and signs records. The host keeps keys, time, and chain state. Bindings: `jans-trace-java`, `jans_trace_uniffi`. | `jans-cedarling/jans-trace-core/README.md` |

## 3. Requirements

### 3.1 Request handling

| ID | Requirement | Main doc |
|---|---|---|
| GW-1 | The gateway MUST expose an endpoint for `PublishReport` on a report and forward allowed calls to the Reports API. A stub Reports API is sufficient for the demo. | §3 |
| GW-2 | The gateway MUST accept only a Bearer JWT agent token. It MUST validate the signature with the OP keys, `iss`, `aud` (the gateway API), `exp`, and `nbf` when present. It MUST require `jti`, `client_id`, `https://jans.io/trace/execution_id`, and `https://jans.io/trace/execution_authority`. It MUST also require `act.sub` (D3). It rejects any other token with `401`. jans-auth issues this token through the JWT bearer grant with an ID-JAG (main doc §9). For the gateway it is an ordinary JWT access token. | §6.2 |
| GW-3 | The gateway MUST take the execution pair only from the validated token. It MUST ignore `Audit-Trace-ID`, `Audit-Execution-Authority`, and OTel baggage sent by the agent. | §6.2 |
| GW-4 | The gateway SHOULD NOT forward the agent token to the Reports API. It calls the Reports API with its own credential. | D1 |
| GW-5 | The gateway MUST NOT log or store raw tokens. | — |

### 3.2 Authorization with Cedarling

| ID | Requirement | Main doc |
|---|---|---|
| GW-6 | The gateway MUST ask Cedarling for a decision with action `PublishReport`, resource `Report::"<id>"` (Cedar entity UID), and the agent token as input. | §6.3 |
| GW-7 | The gateway MUST pass the TRACE context: `execution_id` = T, `execution_authority` from the token, `workload_id` = `act.sub`. | §6.3 |
| GW-8 | Cedarling MUST run as its own producer, for example `cedarling-gw-1`, with its own Ed25519 key registered in Lock with `["AUTHORIZATION_DECISION"]`. Cedarling submits its records to Lock with `trace.write`. | §4 |
| GW-9 | The gateway policy store MUST define the `Report` entity type, the `PublishReport` action, and a policy that allows the demo agent. | §3 |
| GW-10 | On `DENY`, the gateway MUST NOT forward the call. It MUST return `403` and MUST NOT emit `CAPABILITY_INVOKED`. | — |

### 3.3 CAPABILITY_INVOKED

| ID | Requirement | Main doc |
|---|---|---|
| GW-11 | On `ALLOW`, after the Reports API responds, the gateway MUST emit one `CAPABILITY_INVOKED` with the fields of main doc §6.4. `invocation.outcome` is `SUCCESS` for a `2xx` response and `FAILURE` for any other result, including a timeout. | §6.4 |
| GW-12 | `parent_record_ids` MUST contain `{producer_id: <Cedarling producer ID>, record_id: <request_id of the decision>, relationship_type: authorized}`. | §6.4 |
| GW-13 | `tokens[]` MUST contain the agent token as `{issuer, token_type: access_token, jti}`. | §6.4 |
| GW-14 | `event.target` MUST be `{resource_type: Report, resource_id: <the same Cedar UID as in GW-6>}`. `target.resource_type` MUST equal `invocation.resource_type`. | §6.4 |
| GW-15 | `subject.workload_id` MUST be the same value as in GW-7. `enforcement_point_id` identifies the gateway instance. | §6.4 |
| GW-16 | The gateway MUST sign `CAPABILITY_INVOKED` with its own Ed25519 key, different from the Cedarling key, registered in Lock with `["CAPABILITY_INVOKED"]`. It keeps a producer chain. Use `jans-trace-core` or one of its bindings. | §4 |
| GW-17 | The gateway MUST sign the record right after the Reports API responds, because Lock uses `signed_at` as the invocation time. | §6.4 |
| GW-18 | Submission to Lock MUST be asynchronous with retries and `trace.write`. The response to the agent MUST NOT wait for Lock. | — |

## 4. Configuration

- OP issuer and JWKS location; gateway audience.
- Cedarling policy store; Cedarling producer ID and key.
- Gateway producer ID, key, and `enforcement_point_id`.
- Lock endpoint and the client credential for `trace.write`.
- Reports API location and credential.

## 5. Acceptance tests

| ID | Test |
|---|---|
| GW-T1 | A valid agent token with `ALLOW`: the call is forwarded. Lock accepts one decision and one invocation with the same T. The invocation parent is the decision `record_id`. |
| GW-T2 | A token without the trace claims, with a wrong `aud`, or expired: `401`. Nothing is forwarded, and no record is emitted. |
| GW-T3 | `DENY`: `403`. Lock receives only the decision record. |
| GW-T4 | The Reports API fails: `CAPABILITY_INVOKED` has `outcome: FAILURE`. |
| GW-T5 | The agent sends an `Audit-Trace-ID` header with another value: both records use T from the token. |
| GW-T6 | With Lock stopped, the call succeeds. Records are delivered after Lock restarts. |
| GW-T7 | `target.resource_id` equals the Cedar resource UID used for the decision. |
| GW-T8 | Lock rejects a `CAPABILITY_INVOKED` signed with the Cedarling key. |
| GW-T9 | The decision `record_id` returned to the gateway equals the `record_id` of the record that Cedarling sent to Lock. |

## 6. Dependencies

- A test JWT with the claims of main doc §6.2 is sufficient until jans-auth (AUTH-18 to AUTH-22) is ready.
- Lock accepts `event.target` only after LOCK-9 is done.

## 7. Out of scope

- Reference tokens and introspection.
- `RUNTIME_EFFECT`.
- Batch invocations (`invocations[]`).

## 8. Open items

1. Implementation language and Cedarling binding. Python and UniFFI expose the TRACE context. Check any other binding before choosing it.
2. Whether the gateway needs a signed observation time in addition to `signed_at` (main doc §12, item 4).
3. Service namespace in `target` (main doc §12, item 3).
4. The Cedar principal. The agent token has `sub` = person, and `client_id` and `act.sub` identify the agent. Depending on the token mapping in the policy store, Cedarling may build the principal from `sub` and authorize the person instead of the agent. Check how Cedarling maps `act`, and define the policy so that the agent is authorized on behalf of the person. This was not verified.
5. Tests MUST NOT assert `token_type` in `tokens[]`. Cedarling may set a producer-defined value.
