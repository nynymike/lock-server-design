# Lock TRACE MVP+1 demo: linking human authentication to capability invocation

## Purpose and status

This document defines the scope and the shared contracts of the MVP+1 demo for Lock TRACE. The demo shows three kinds of evidence in one verifiable path:

- human authentication at the Jans Auth Server (OP);
- the policy decision made by Cedarling (PDP);
- the capability invocation recorded by the enforcement point (PEP).

Status: final scope for the MVP+1 demo. The open items in §12 are closed during implementation. Component requirements are in separate documents (§13).

For the demo, this document replaces the broader draft `lock-identity-correlation-example.md`. That draft stays as background.

The design reuses event kinds, fields, and rules from the full TRACE design (`design.md`) where possible. Items marked **Proposed** are not in `design.md` or deviate from it. Field snippets show relevant fields only. They are not complete TRACE assertions.

## 1. Demo goal

The demo must answer two investigation questions from signed evidence:

1. Which executions did a given person start, and which capabilities were invoked in them?
2. Which invocations happened on a given resource during a given period, which agent performed them, and which person's authentication started the execution?

The answer must separate the person whose authentication started the work from the agent that performed it. Section 10 states exactly what the answer can and cannot establish.

## 2. Decisions

| # | Decision | Basis |
|---|---|---|
| D1 | The agent obtains its own token through RFC 8693 token exchange. The user's token is never sent to the gateway or the target API. | `design.md`: Execution Continuity Bootstrap at Token Exchange |
| D2 | The subject token is an ID token requested with `max_age`, so it always carries `auth_time`. | OIDC Core, ID Token |
| D3 | The agent token is a short-lived JWT access token (`accessTokenAsJwt`). Its `aud` is the API behind the gateway. `sub` is the person and `act.sub` is the agent. | RFC 8693 §4.1 |
| D4 | `AUTHENTICATION_EVENT` is session-scoped. The session pair is required. The execution pair is optional as a whole and is used only for step-up, which is not in this demo. | **Proposed**; deviates from `design.md` (see §5.1) |
| D5 | A bootstrap `EXECUTION_STARTED` record, signed by the OP, links the authentication, the session, the source token, and the execution. | `design.md` plus **Proposed** fields |
| D6 | The role of a session in an execution comes from the kind of record that references the session. There is no separate role label. | This profile |
| D7 | New relationship type `authenticated_by` links the bootstrap record to the authentication it is based on. | **Proposed** |
| D8 | The person identity key is `(issuer, sub)`. Records do not store email. The Lock API takes `(issuer, sub)`. The caller resolves an email to `sub`. | This profile |
| D9 | The PEP is a demo gateway with embedded Cedarling. | This profile |
| D10 | `FIDO_CEREMONY` is excluded from the demo. Passkey use is visible only through the OP's `amr`. | Scope (§11) |
| D11 | AWS, external observers, and `RUNTIME_EFFECT` are out of scope. | Scope |
| D12 | Whether Lock must show direct human actions (without an agent) is not decided. | Open |

## 3. Scenario

The example uses these placeholder values:

| Item | Value |
|---|---|
| OP issuer | `https://idp.example.org` |
| Person | `sub=7f3c9a`, searchable alias `contractor@example.com`. `sub` is a stable, non-pairwise subject identifier issued by the OP, so one person does not split across clients. |
| Agent | OAuth client and workload `spiffe://example.org/agent/agent-17` |
| Target service | Reports API at `https://reports.example.org`, behind the demo gateway |
| Capability | action `PublishReport`, resource type `Report` |
| Resource | `Report::"q3-revenue"` |

The person signs in to the agent application with a passkey and asks the agent to publish the report `q3-revenue`.

## 4. Participants

| Component | Role | Signs | `authorized_event_kinds` of its key |
|---|---|---|---|
| jans-auth (OP) | Authenticates the person. Performs the token exchange. Acts as execution initiator. | `AUTHENTICATION_EVENT`, `EXECUTION_STARTED` | `["AUTHENTICATION_EVENT", "EXECUTION_STARTED"]` |
| Agent app (`agent-17`) | Signs the person in and performs the task. | Nothing. An agent's own statement is not enforcement evidence. | none |
| Demo gateway | PEP between the agent and the Reports API. | `CAPABILITY_INVOKED` | `["CAPABILITY_INVOKED"]` |
| Cedarling, embedded in the gateway | PDP. | `AUTHORIZATION_DECISION` | `["AUTHORIZATION_DECISION"]` |
| Lock | Verifies, stores, derives edges, indexes, and answers queries. | None of the records in this flow | none |
| jans-fido2 | Verifies the passkey for the OP. | Nothing in the demo (D10) | none |

No core Jans component is used as the PEP:

- The OP issues tokens but is not on the request path to the resource.
- Lock verifies evidence. It must not also sign the evidence it verifies.
- Cedarling decides. It does not mediate the call.

The gateway and Cedarling run in one process but use separate producer IDs and separate keys. The MVP says that the decision and the invocation should come from different control points (`Lock-Server-TRACE-MVP-Design.md` §2). Separate keys are sufficient for the demo. Separate processes give stronger separation in production.

## 5. End-to-end flow

```mermaid
sequenceDiagram
    participant U as Person
    participant A as Agent app (agent-17)
    participant OP as jans-auth (OP)
    participant G as Demo gateway (PEP)
    participant C as Cedarling (embedded)
    participant R as Reports API
    participant L as Lock

    U->>A: Open agent app
    A->>OP: Authorization request (max_age)
    U->>OP: Passkey sign-in (session S)
    OP-->>L: AUTHENTICATION_EVENT (session S)
    OP-->>A: ID token (auth_time)
    U->>A: Publish report q3-revenue
    A->>OP: Token exchange (subject_token = ID token)
    OP->>OP: Mint execution T
    OP-->>A: Agent token (sub = person, act.sub = agent-17, T)
    OP-->>L: EXECUTION_STARTED bootstrap (T, session S)
    A->>G: PublishReport q3-revenue (agent token)
    G->>C: Authorize (T, agent token, Report::"q3-revenue")
    C-->>L: AUTHORIZATION_DECISION (T)
    C-->>G: ALLOW
    G->>R: Publish q3-revenue
    R-->>G: Success
    G-->>L: CAPABILITY_INVOKED (T, target)
```

Arrows to Lock show submission only. Lock must accept the records in any arrival order.

The resulting evidence path:

```text
AUTHENTICATION_EVENT            jans-auth   session S, human_principal, amr
   ^
   | authenticated_by
   |
EXECUTION_STARTED (bootstrap)   jans-auth   execution T, session S, human_sponsor, source and issued token
   .
   . same execution pair T
   .
AUTHORIZATION_DECISION          Cedarling   execution T, tokens[]
   ^
   | authorized
   |
CAPABILITY_INVOKED              gateway     execution T, tokens[], target
```

A solid arrow means the lower record names the upper record in `parent_record_ids`. A dotted line means the records share the execution pair and have no explicit reference.

### 5.1 Why authentication records are session-scoped

The MVP requires an execution pair on every record (`Lock-Server-TRACE-MVP-Design.md` §7.1). A person authenticates before any execution exists, so an `AUTHENTICATION_EVENT` has no execution pair at sign-in.

`design.md` and `auth-server-trace-design.md` handle this case with unattributed evidence and later correlation through `CORRELATION_ASSERTED`. MVP+1 uses a simpler model:

- `AUTHENTICATION_EVENT` belongs to a session. The session pair is required.
- The execution pair is optional as a whole. A producer sets it only when it receives the pair from a trusted request context, for example during a step-up inside an execution. A step-up also needs an explicit reference to `STEP_UP_REQUESTED`. Both are deferred.
- The bootstrap `EXECUTION_STARTED` record names the authentication record with `authenticated_by`.

This model needs no unattributed path and no backfill. `FIDO_CEREMONY` follows the same rule when it is added. The deviation must be reconciled with `design.md`.

### 5.2 Session roles

The relationship between sessions and executions is many-to-many:

- One session can start many executions.
- One execution can involve several sessions, for example a re-authentication or another person's approval.

Each execution has one initiating session. The role of a session comes from the record kind that references it:

| Role | Record kind | In MVP+1 |
|---|---|---|
| initiated | `EXECUTION_STARTED` | Yes |
| confirmed | `USER_CONFIRMATION_RECORDED` | Deferred |
| approved | `APPROVAL_GRANTED` | Deferred |
| re-authenticated | `STEP_UP_REQUESTED` with a new `AUTHENTICATION_EVENT` | Deferred |

In MVP+1, "initiated" means that the execution started from a token exchange whose source token is bound to this session's authentication. It does not mean that the person requested this specific task (see §10). Participation in an execution does not mean that the person performed or approved every action in it.

## 6. Record profiles

### 6.1 AUTHENTICATION_EVENT (jans-auth)

```text
event_kind:              AUTHENTICATION_EVENT
session_id:              S
session_issuer:          https://idp.example.org
subject.human_principal: { "issuer": "https://idp.example.org", "sub": "7f3c9a" }
trace_execution_id:      (absent at sign-in)
execution_authority:     (absent at sign-in)

event:
    outcome:     SUCCESS
    auth_method: passkey
    acr:         <achieved acr>
    amr:         [<amr values for the passkey method>]
```

- Event fields follow `auth-server-trace-design.md` (Correlation and Event payload).
- `session_id` is the public OIDC session identifier `sid` (`SessionId.outsideSid` in jans-auth). It must never be a value that can authenticate a browser session.
- **Proposed:** `subject.human_principal` is the person whom the OP authenticated. `auth-server-trace-design.md` uses `human_sponsor` here. MVP+1 keeps `human_sponsor` for the bootstrap record, where it means the person on whose behalf the agent works.
- When jans-auth issues the ID token, it stores a binding from that token's reference to this record's `record_id`. The bootstrap record uses this binding (§6.2).

### 6.2 EXECUTION_STARTED, bootstrap form (jans-auth)

```text
event_kind:            EXECUTION_STARTED
trace_execution_id:    T
execution_authority:   https://idp.example.org
session_id:            S
session_issuer:        https://idp.example.org
subject.workload_id:   spiffe://example.org/agent/agent-17
subject.human_sponsor: { "issuer": "https://idp.example.org", "sub": "7f3c9a" }
parent_record_ids:
    - { producer_id: jans-auth, record_id: <AUTHENTICATION_EVENT id>, relationship_type: authenticated_by }

event.bootstrap:
    source_token_fingerprint: sha256:<ID token>
    source_token_ref:         { "issuer": "https://idp.example.org", "token_type": "id_token", "jti": "<ID token jti>" }
    issued_token_ref:         { "issuer": "https://idp.example.org", "token_type": "access_token", "jti": "<agent token jti>" }
    initial_capability_constraints:
        capabilities: [<granted capabilities>]
        resources:    [Report::"q3-revenue"]
        audiences:    [https://reports.example.org]
        expiration:   <agent token expiry>
    exchange_context:
        grant_type:           urn:ietf:params:oauth:grant-type:token-exchange
        requested_token_type: urn:ietf:params:oauth:token-type:access_token
        exchange_service_id:  jans-auth
```

- jans-auth mints T at the exchange, as `design.md` describes for the bootstrap form.
- **Proposed:** `source_token_ref` and `issued_token_ref` reuse the `tokens[]` entry shape (`Lock-Server-TRACE-MVP-Design.md` §7.3). jans-auth sets `jti` on ID tokens (`IdTokenFactory`), so `source_token_ref` uses `jti`.
- **Selecting the `authenticated_by` parent.** jans-auth uses the binding stored at ID token issuance (§6.1). For the demo, a lookup by `(session_issuer, session_id, auth_time)` is acceptable only when it returns exactly one record. Otherwise jans-auth omits the edge, and Lock reports the link as `pending` or `conflict`. After a re-authentication, an older ID token still points to the older authentication record, even if the freshness policy no longer allows its exchange.
- `issued_token_ref` lets Lock check that the token used at invocation was issued for execution T.
- The session fields let Lock derive the `execution → associated_session` edge with `lock_resolved` provenance (`design.md`: Evidence Graph Relationships). The record kind gives the role `initiated`.

The agent token issued by this exchange carries:

```text
iss: https://idp.example.org
sub: 7f3c9a
aud: https://reports.example.org
act: { sub: spiffe://example.org/agent/agent-17 }
jti: <agent token jti>
exp: <short lifetime>
https://jans.io/trace/execution_id:        T
https://jans.io/trace/execution_authority: https://idp.example.org
```

The trace claim names follow `Lock-Server-TRACE-MVP-Design.md` §7.1 (Canonical propagation wire profile).

### 6.3 AUTHORIZATION_DECISION (Cedarling)

This record is unchanged from the MVP.

```text
event_kind:          AUTHORIZATION_DECISION
trace_execution_id:  T
execution_authority: https://idp.example.org
subject.workload_id: spiffe://example.org/agent/agent-17
tokens:              [{ issuer: https://idp.example.org, token_type: access_token, jti: <agent token jti> }]

event.decision:
    action:        PublishReport
    resource_type: Report
    outcome:       ALLOW
```

The record also carries the `trace.policy` block and `trace.runtime.pdp_id` that the MVP requires (§7.2). The gateway reads T from the validated agent token and passes it into the Cedarling context.

Cedarling may set a producer-defined `token_type`, for example a Cedar entity type (MVP §7.3). Token matching in Lock uses `(issuer, jti)` only and never compares `token_type`.

### 6.4 CAPABILITY_INVOKED (demo gateway)

```text
event_kind:           CAPABILITY_INVOKED
trace_execution_id:   T
execution_authority:  https://idp.example.org
subject.workload_id:  spiffe://example.org/agent/agent-17
enforcement_point_id: demo-gateway-1
tokens:               [{ issuer: https://idp.example.org, token_type: access_token, jti: <agent token jti> }]
parent_record_ids:
    - { producer_id: cedarling-gw-1, record_id: <decision id>, relationship_type: authorized }

event.invocation:
    action:        PublishReport
    resource_type: Report
    outcome:       SUCCESS

event.target:
    resource_type: Report
    resource_id:   Report::"q3-revenue"
```

- **Proposed:** `trace.event.target` holds the concrete resource. It is outside the `invocation` fact, so the MVP rule that rejects `resource_id` inside a fact stays unchanged (§7.2).
- One invocation has exactly one target. `target.resource_type` must equal `invocation.resource_type`.
- The resource ID is the Cedar entity UID that the gateway passes to Cedarling.
- If several services in one evidence domain can use the same resource ID, `target` needs a service namespace, and the resource index key must include it. The demo has one service and no namespace.
- The invocation time for the resource index is the record's `signed_at`. This is an approximation. If the gateway can sign much later than the call, add a signed observation time.

## 7. Lock changes for MVP+1

### 7.1 Catalog and correlation rules

1. **Event catalog.** Add `AUTHENTICATION_EVENT` and the bootstrap form of `EXECUTION_STARTED`.
2. **Correlation rule per event kind (Proposed).** `AUTHENTICATION_EVENT` requires the session pair. Its execution pair is optional, and the two fields are present together or not at all. All other kinds keep the MVP rule.
3. **Relationship type `authenticated_by` (Proposed).** It means that the bootstrap `EXECUTION_STARTED` record is based on the referenced `AUTHENTICATION_EVENT` in the same `(session_issuer, session_id)`. Lock cannot check this at ingestion, because the parent record can arrive later. Lock checks it in §7.2.
4. **`trace.event.target` on `CAPABILITY_INVOKED` (Proposed).**

### 7.2 Derived edges, findings, and link status

Lock derives these edges:

- `execution → associated_session` from the session fields of the bootstrap record;
- `parent_record` edges from `parent_record_ids`.

Lock never infers a missing edge. Each link in a query result has a status and a reason:

| Status | Reason | Meaning |
|---|---|---|
| `resolved` | — | All referenced records are present, and the checks below pass. |
| `pending` | `record_not_received` | A referenced or expected record has not arrived. It can still arrive. |
| `pending` | `no_reference` | The record that should hold the reference does not have it. Waiting does not change this. |
| `conflict` | `execution_mismatch`, `token_mismatch`, `session_mismatch`, `wrong_parent_kind` | A check below failed. |
| `conflict` | `multiple_candidates` | More than one record matches. |
| `removed` | `retention` | A referenced record was deleted by evidence retention (§7.5). |

The checks produce findings. They do not reject records at ingestion.

- The `authenticated_by` parent is an `AUTHENTICATION_EVENT` with the same session as the bootstrap record.
- The token in `CAPABILITY_INVOKED.tokens[]` equals `issued_token_ref` of the bootstrap record for the same execution.
- The decision and the invocation have the same execution pair.

Link status prevents a late OP record from producing a wrong conclusion about who started an operation.

### 7.3 Indexes

| Index | Key | Supports | Status |
|---|---|---|---|
| Session | `(evidence_domain_id, session_issuer, session_id)` | Records of one session | In `design.md`; deferred in MVP §13 |
| Initiator | `(evidence_domain_id, issuer, sub, signed_at)` taken from `human_sponsor` of the bootstrap record | Executions a person started | **Proposed** |
| Resource | `(evidence_domain_id, resource_type, resource_id, signed_at)` taken from `CAPABILITY_INVOKED` | Invocations on a resource in a period | **Proposed** |
| Execution, token | As in MVP §13 | Records of an execution; records that used a token | Existing |

The initiator index uses the bootstrap record only. This keeps the initiator separate from other participants of the same session.

### 7.4 Retrieval API (Proposed)

Two entry points under the Lock TRACE API base path (`/jans-lock/api/v1/audit/trace` in `docs/janssen-server/lock/trace.md`):

```text
GET <base>/executions?person_issuer=...&person_sub=...&from=...&to=...&cursor=...
GET <base>/invocations?resource_type=...&resource_id=...&from=...&to=...&cursor=...
```

- `/executions` returns the executions that the person started. The period applies to the `signed_at` of `EXECUTION_STARTED`.
- `/invocations` returns the invocations on the resource. Each result shows the agent, the initiator, the gateway outcome, the link status, and references to the supporting records. The period applies to the invocation time (§6.4).
- Both use the half-open interval `[from, to)`.
- The existing execution lookup `GET <base>/executions/{trace_execution_id}` is unchanged.

### 7.5 Access and retention

- **Proposed:** a new scope for the person and resource queries, for example `https://jans.io/oauth/lock/trace.investigate`. Lock today defines `trace.write`, `trace.readonly`, and `trace.admin`. Keep the evidence-domain restriction, and audit every query.
- Record retrieval by record ID and by execution uses `trace.readonly` today. If the identity of the person must stay confidential, apply the same restriction to responses that contain `human_principal` or `human_sponsor`.
- Search retention: 90 days for the demo, configurable.
- Evidence retention is a separate setting. An `AUTHENTICATION_EVENT` can be older than an invocation by up to the session lifetime. While an invocation is searchable, its chain must stay available, or the answer must mark the removed evidence as `removed`.
- Removing index rows does not remove personal data from the signed records.

## 8. Producer changes

| Component | Change |
|---|---|
| jans-auth | TRACE producer key and producer chain. Emit `AUTHENTICATION_EVENT`. At ID token issuance, store the binding from the token reference to the authentication `record_id`. Support the agent token exchange (§9). Emit the bootstrap `EXECUTION_STARTED` from core code, because the producer key belongs to the core. |
| Cedarling | No code change. The gateway passes the TRACE context and configures the producer. |
| Demo gateway | New component. Validate the agent JWT, read `jti`, `act`, and the execution pair. Call Cedarling, forward the call, and emit `CAPABILITY_INVOKED` with `target`. Use its own producer key. |
| Agent app | Request the ID token with `max_age`. Use token exchange. Send only the agent token to the gateway. Emit no TRACE records. |
| jans-fido2 | No change in the demo. |

## 9. Token exchange in jans-auth

This section was checked by reading the jans `main` source at commit `0bdb55fe8f0` (2026-12-01). The full exchange was not run on a target build. Treat the plan as unconfirmed until that test passes.

Current behavior:

- The built-in token exchange supports only the OpenID Connect Native SSO profile. `subject_token_type` must be `urn:ietf:params:oauth:token-type:id_token`, and `actor_token_type` must be `urn:x-oath:params:oauth:token-type:device-secret` (`TokenRestWebServiceValidator`). The session is found by the device secret.
- A second path issues an ID-JAG when `requested_token_type` is ID-JAG (`TokenExchangeService.processIdJagTokenExchange`). It does not issue an access token for the gateway.
- No handling of the `act` or `may_act` claim was found in the server code.
- A token-exchange custom script can reject the exchange, or skip the built-in validation and set the user (`ScriptTokenExchangeControl.setSkipBuiltinValidation`). If it skips validation, the new grant has no session (`sessionDn` is null).
- The script's `modifyResponse` changes the JSON response after the token is issued. It cannot change signed claims.
- `TokenExchangeGrant` uses `AuthorizationGrant.createAccessToken`. For a client with `accessTokenAsJwt`, that method calls the Update Token script (`modifyAccessToken`) with the JWT signer before it signs the token. The `jti` claim is already set at that point.

Plan for the demo:

1. A token-exchange script holds the exchange policy. It skips the built-in Native SSO validation and validates the ID token itself: signature, issuer, `aud` equal to the calling client or a client explicitly allowed to exchange it, and freshness from `auth_time`. It rejects everything else.
2. An Update Token script adds `act` and the trace claims before signing and reads the `jti`.
3. Core code in jans-auth emits the bootstrap `EXECUTION_STARTED` after the token is issued. It needs T, the session, the source token reference, the authentication `record_id`, and the issued `jti`.

Not defined yet: how the scripts pass these values to the core emitter. If the hooks cannot do this, add a core hook and keep the exchange policy in the script.

## 10. What the demo answer establishes

Example answer to question 2:

> Between `<start>` and `<end>`, the gateway recorded one successful `PublishReport` invocation on `Report::"q3-revenue"`. Agent `agent-17` performed it in execution T. Execution T started with a token exchange of an ID token that is bound to an OP authentication of `(https://idp.example.org, 7f3c9a)` in session S. That identity resolves to `contractor@example.com`. The OP reported a passkey authentication. Cedarling allowed the action under the recorded policy version. All links are `resolved`.

The answer establishes:

- Execution T started from a token exchange bound to the person's authentication. The OP signed this binding.
- The agent, not the person, performed the invocation.
- Cedarling allowed the action, and the gateway reported that the invocation succeeded.

The answer does not establish:

- Independent passkey evidence. `amr` is the OP's statement. `FIDO_CEREMONY` is excluded (D10).
- That the person requested this specific task. The agent app can exchange a stored ID token by itself while the token is fresh. A stronger claim needs a binding between the exchange and an authenticated task request from the application, for example `INTENT_RECORDED` (deferred).
- That the person approved this exact action. That requires `APPROVAL_GRANTED` (deferred).
- The actual effect in the Reports API. `RUNTIME_EFFECT` is out of scope. `SUCCESS` is the gateway's report.
- That nothing else happened to the resource. Calls that bypass the gateway are not visible. A negative answer also needs evidence that all relevant sources were recording during the whole period. Without that evidence, the demo reports "no matching evidence found", not "did not happen".

## 11. Deferred and out of scope

- `FIDO_CEREMONY`. State on jans `main` (commit `0bdb55fe8f0`): jans-fido2 has the record builder, chain state, signer, and Lock transport (`service/audit/trace`), but no call site emits a record when a ceremony completes. To add it later: wire the emission, make the OP pass its `sid` to jans-fido2, align `session_issuer` between both producers, and define a reference that links one ceremony to one `AUTHENTICATION_EVENT`.
- `INTENT_RECORDED` or another task-request binding (§10).
- `USER_CONFIRMATION_RECORDED`, `APPROVAL_GRANTED`, and `STEP_UP_REQUESTED`: the roles confirmed, approved, and re-authenticated.
- `DELEGATION_CREATED` (sub-agents).
- `RUNTIME_EFFECT`, external observers, and AWS.
- Unattributed evidence and `CORRELATION_ASSERTED`.
- Source-coverage evidence for negative answers.
- Access tokens as subject tokens. This becomes possible when the OP stores the same token-to-authentication binding for access tokens.
- gRPC versions of the new retrieval endpoints.
- Direct human actions without an agent (D12).

## 12. Open items

1. Run the full token exchange on the target jans-auth build: exchange script, Update Token script, and bootstrap emission (§9).
2. Define how the scripts pass T, the session, and the authentication reference to the core emitter.
3. Decide whether `target` needs a service namespace.
4. Decide whether the gateway needs a signed observation time in addition to `signed_at`.
5. Reconcile with `design.md`: session-scoped authentication records (§5.1) and `human_principal` (§6.1).

## 13. Component requirements and demo acceptance

Component requirements:

| Document | Component | Requirement IDs |
|---|---|---|
| `mvp1-req-lock-server.md` | Lock | `LOCK-*` |
| `mvp1-req-jans-auth.md` | jans-auth | `AUTH-*` |
| `mvp1-req-demo-gateway.md` | Demo gateway with embedded Cedarling | `GW-*` |
| `mvp1-req-agent-app.md` | Agent app | `APP-*` |
| `mvp1-req-demo-environment.md` | Shared setup: evidence domain, keys, clients, scripts | `ENV-*` |

End-to-end acceptance scenario:

1. The person signs in to the agent app with a passkey. Lock stores one `AUTHENTICATION_EVENT` for session S.
2. The person runs the task. Lock stores `EXECUTION_STARTED`, `AUTHORIZATION_DECISION`, and `CAPABILITY_INVOKED` for execution T.
3. `GET <base>/invocations` for `Report::"q3-revenue"` returns one invocation. The agent is `agent-17`, the initiator is `(https://idp.example.org, 7f3c9a)`, and all links are `resolved`.
4. `GET <base>/executions` for the person returns execution T.
5. After `max_age` expires, the person runs a second task and re-authenticates. The second bootstrap record points to the second `AUTHENTICATION_EVENT`. The first execution still points to the first one.
6. When the bootstrap record is submitted after the invocation, the invocation link is `pending` until the bootstrap record arrives, and `resolved` afterwards.
7. When the gateway uses a token that the bootstrap record did not issue, the link is `conflict`.
8. A client with only `trace.readonly` cannot call the two new endpoints.

## References

In the `lock-server-design` repository:

- `design.md`: event-kind catalog (Lifecycle and Checkpoint Event Kinds), Execution Continuity Bootstrap at Token Exchange, Evidence Graph Relationships, `parent_record_ids` relationship types, Security Considerations.
- `Lock-Server-TRACE-MVP-Design.md`: MVP outcome (§2), required fields and propagation profile (§7.1), event catalog (§7.2), token references (§7.3), indexes (§13).
- `auth-server-trace-design.md`: `AUTHENTICATION_EVENT` fields and the role of jans-auth in execution bootstrap.
- `auth-server-trace-design-MVP.md` and `fido-trace-design-MVP.md`: current MVP scope of jans-auth and jans-fido2.

In the jans repository:

- `docs/janssen-server/lock/trace.md`: current Lock TRACE documentation, including scopes.
- `docs/script-catalog/token_exchange/token-exchange.md`: token-exchange custom script.

External:

- OpenID Connect Core 1.0, ID Token: https://openid.net/specs/openid-connect-core-1_0.html#IDToken
- RFC 8693, OAuth 2.0 Token Exchange: https://www.rfc-editor.org/rfc/rfc8693.html

In this folder:

- `lock-identity-correlation-example.md`: the earlier, broader draft.
