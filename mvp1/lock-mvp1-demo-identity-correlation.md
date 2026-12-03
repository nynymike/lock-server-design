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
| D1 | The agent obtains its own token in two steps with ID-JAG. Step 1: token exchange of the ID token for an ID-JAG. Step 2: JWT bearer grant with the ID-JAG for an access token. The user's tokens are never sent to the gateway or the target API. | Identity Assertion JWT Authorization Grant (IETF draft); RFC 8693; RFC 7523 |
| D2 | The subject token of step 1 is an ID token requested with `max_age`, so it always carries `auth_time`. | OIDC Core, ID Token |
| D3 | The agent token is a short-lived JWT access token (`accessTokenAsJwt`). Its `aud` is the API behind the gateway. `sub` is the person, `client_id` is the agent client, and `act.sub` is the agent workload. `act` stays in MVP+1. | RFC 8693 §4.1 |
| D4 | `AUTHENTICATION_EVENT` is session-scoped. The session pair is required. The execution pair is optional as a whole and is used only for step-up, which is not in this demo. | **Proposed**; deviates from `design.md` (see §5.1) |
| D5 | A bootstrap `EXECUTION_STARTED` record, signed by the OP at step 2, links the authentication, the session, the source token (the ID-JAG), and the execution. | `design.md` plus **Proposed** fields |
| D6 | The role of a session in an execution comes from the kind of record that references the session. There is no separate role label. | This profile |
| D7 | New relationship type `authenticated_by` links the bootstrap record to the authentication it is based on. | **Proposed** |
| D8 | The person identity key is `(issuer, sub)`. Records do not store email. The Lock API takes `(issuer, sub)`. The caller resolves an email to `sub`. | This profile |
| D9 | The PEP is a demo gateway with embedded Cedarling. | This profile |
| D10 | `FIDO_CEREMONY` is excluded from the demo. Passkey use is visible only through the OP's `amr`. | Scope (§11) |
| D11 | AWS, external observers, and `RUNTIME_EFFECT` are out of scope. | Scope |
| D12 | Whether Lock must show direct human actions (without an agent) is not decided. | Open |
| D13 | jans-auth is both the IdP (step 1) and the authorization server of the gateway API (step 2). | Scope (§11) |

## 3. Scenario

The example uses these placeholder values:

| Item | Value |
|---|---|
| OP issuer | `https://idp.example.org` |
| Person | `sub=7f3c9a`, searchable alias `contractor@example.com`. `sub` is a stable, non-pairwise subject identifier issued by the OP, so one person does not split across clients. |
| Agent | OAuth client `agent-17`, workload `spiffe://example.org/agent/agent-17` |
| Target service | Reports API at `https://reports.example.org`, behind the demo gateway |
| Capability | action `PublishReport`, resource type `Report` |
| Resource | `Report::"q3-revenue"` |

The person signs in to the agent application with a passkey and asks the agent to publish the report `q3-revenue`.

## 4. Participants

| Component | Role | Signs | `authorized_event_kinds` of its key |
|---|---|---|---|
| jans-auth (OP) | Authenticates the person. Issues the ID-JAG and the agent token. Acts as execution initiator. | `AUTHENTICATION_EVENT`, `EXECUTION_STARTED` | `["AUTHENTICATION_EVENT", "EXECUTION_STARTED"]` |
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
    A->>OP: Step 1: token exchange (subject_token = ID token, requested_token_type = id-jag)
    OP-->>A: ID-JAG
    A->>OP: Step 2: JWT bearer grant (assertion = ID-JAG)
    OP->>OP: Mint execution T
    OP-->>A: Agent token (sub = person, client_id = agent-17, T)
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
EXECUTION_STARTED (bootstrap)   jans-auth   execution T, session S, human_sponsor, ID-JAG, ID token, agent token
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

In MVP+1, "initiated" means that the execution started from an ID-JAG that is bound to this session's authentication. It does not mean that the person requested this specific task (see §10). Participation in an execution does not mean that the person performed or approved every action in it.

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
- When jans-auth issues the ID token, it stores a binding from that token's reference to this record's `record_id` (binding 1, §6.2).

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
    source_token_fingerprint: sha256:<ID-JAG>
    source_token_ref:         { "issuer": "https://idp.example.org", "token_type": "id-jag", "jti": "<ID-JAG jti>" }
    upstream_token_ref:       { "issuer": "https://idp.example.org", "token_type": "id_token", "jti": "<ID token jti>" }
    issued_token_ref:         { "issuer": "https://idp.example.org", "token_type": "access_token", "jti": "<agent token jti>" }
    initial_capability_constraints:
        capabilities: [<granted scopes>]
        resources:    [<resource from the ID-JAG>]
        audiences:    [https://reports.example.org]
        expiration:   <agent token expiry>
    exchange_context:
        grant_type:           urn:ietf:params:oauth:grant-type:jwt-bearer
        requested_token_type: urn:ietf:params:oauth:token-type:access_token
        exchange_service_id:  jans-auth
```

- jans-auth mints T at step 2, as `design.md` describes for the bootstrap form. Each step 2 creates a new execution, even when the same ID-JAG is used again. Executions from the same ID-JAG share `source_token_ref`.
- The source token is the ID-JAG, because step 2 consumes it. **Proposed:** `upstream_token_ref` names the ID token from which step 1 issued the ID-JAG.
- **Proposed:** `source_token_ref`, `upstream_token_ref`, and `issued_token_ref` reuse the `tokens[]` entry shape (`Lock-Server-TRACE-MVP-Design.md` §7.3). jans-auth sets `jti` on ID tokens (`IdTokenFactory`), on ID-JAGs (`IdJagService`), and on JWT access tokens (`AuthorizationGrant`).
- For the JWT bearer grant, `exchange_context.requested_token_type` records the type of the issued token.
- **Selecting the `authenticated_by` parent.** jans-auth uses two server-side bindings:
  1. At ID token issuance: ID token reference to the authentication `record_id`, `sid`, and `auth_time` (§6.1).
  2. At step 1: ID-JAG reference to the ID token reference, plus the values of binding 1.

  At step 2, jans-auth looks up binding 2 by the ID-JAG `jti`. If a binding is missing, jans-auth omits the edge, and Lock reports `pending/no_reference`. After a re-authentication, an older ID token and the ID-JAGs issued from it still point to the older authentication record.
- `issued_token_ref` lets Lock check that the token used at invocation was issued for execution T.
- The session fields let Lock derive the `execution → associated_session` edge with `lock_resolved` provenance (`design.md`: Evidence Graph Relationships). The record kind gives the role `initiated`.

The agent token issued at step 2 carries:

```text
iss:       https://idp.example.org
sub:       7f3c9a
aud:       https://reports.example.org
client_id: agent-17
act:       { sub: spiffe://example.org/agent/agent-17 }
jti:       <agent token jti>
exp:       <short lifetime>
https://jans.io/trace/execution_id:        T
https://jans.io/trace/execution_authority: https://idp.example.org
```

The trace claim names follow `Lock-Server-TRACE-MVP-Design.md` §7.1 (Canonical propagation wire profile). jans-auth core sets `client_id` and `jti`. `act`, `aud`, and the trace claims need configuration or the Update Token script (§9).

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
5. **`event.bootstrap.upstream_token_ref` on `EXECUTION_STARTED` (Proposed, optional).**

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
| jans-auth | TRACE producer key and producer chain. Emit `AUTHENTICATION_EVENT`. Store binding 1 at ID token issuance and binding 2 at ID-JAG issuance. At step 2, check freshness, mint T, add the token claims, and emit the bootstrap `EXECUTION_STARTED` from core code. |
| Cedarling | No code change. The gateway passes the TRACE context and configures the producer. |
| Demo gateway | New component. Validate the agent JWT, read `jti`, the agent identity, and the execution pair. Call Cedarling, forward the call, and emit `CAPABILITY_INVOKED` with `target`. Use its own producer key. |
| Agent app | Request the ID token with `max_age`. Run step 1 and step 2 for each task. Send only the agent token to the gateway. Emit no TRACE records. |
| jans-fido2 | No change in the demo. |

## 9. ID-JAG in jans-auth

This section was checked by reading the jans `main` source at commit `0bdb55fe8f0` (2026-12-01). The full flow was not run on a target build. Treat the plan as unconfirmed until that test passes.

Current behavior:

- The ID-JAG feature is behind the feature flag `identity_assertion_authz_grant` (`FeatureFlagType.IDENTITY_ASSERTION_AUTHZ_GRANT`).
- **Step 1.** `TokenExchangeService` sends a request with `requested_token_type=urn:ietf:params:oauth:token-type:id-jag` to `processIdJagTokenExchange`. This happens before the token-exchange custom script runs, so that script does not apply to step 1.
  - Subject token types: `id_token` and `refresh_token`. `saml2` is rejected as unsupported.
  - ID token checks (`IdJagService.validateSubjectToken`): signature, `iss` (the OP itself or an entry of `idJagTrustedIdpIssuers`), `aud` that contains the requesting client, and expiry.
  - ID-JAG claims: `aud` (the `audience` parameter), `sub`, `client_id`, `jti` (random UUID), `iat`, `exp` (`idJagLifetime`, default 300 seconds), `scope`, `resource`, `authorization_details`. jans-auth copies `email`, `auth_time`, `acr`, and `amr` from the ID token.
  - The identity assertion script `modifyIdJagPayload` runs before signing. If it returns `false`, jans-auth reverts the claims but still issues the ID-JAG. The script cannot reject the request.
  - There is no `auth_time` freshness check and no session lookup.
- **Step 2.** `JwtGrantService` detects an ID-JAG by its `typ` (`oauth-id-jag+jwt`). `IdJagValidatorService.validateIdJag` checks `typ`, issuer, signature, `aud` equal to the OP issuer, `client_id` equal to the authenticated client, expiry, and `authorization_details`. Then `JwtBearerGrant.createAccessToken` issues the token.
  - Same-server use (D13) is supported. When `idJagTrustedIdpIssuers` has no key source for the issuer, the signature is verified with the server's local keys. `IdJagHttpTest` covers this case. If `idJagTrustedIdpIssuers` is not empty, it must list the OP's own issuer, because step 2, unlike step 1, does not allow the own issuer automatically.
  - For a client with `accessTokenAsJwt`, the Update Token script (`modifyAccessToken`) runs before signing, and `jti` is already set. If the script returns `false`, jans-auth refuses to issue the token (`403`, `access_denied`).
  - Core sets `client_id`, `scope`, `jti`, `auth_time`, and `acr` in the JWT access token. `aud` comes from the client configuration (`Audience.setAudience`).
  - A refresh token is issued only when `idJagIssueRefreshToken` is `true` (default `false`).
- Tests exist: `IdJagServiceTest`, `IdJagValidatorServiceTest`, `IdJagHttpTest`.

Plan for the demo:

1. Enable the feature flag. Give the agent client the token-exchange and JWT bearer grant types and `accessTokenAsJwt`.
2. Core code stores binding 2 when it issues an ID-JAG (§6.2).
3. Step 2 rejects an ID-JAG whose `auth_time` is older than the freshness limit. The Update Token script can do this by returning `false`, or core code does it.
4. At step 2, jans-auth mints T. The Update Token script adds `act`, the trace claims, and `aud` if the client configuration cannot set it. Core code emits the bootstrap record after the token is issued.

Not defined yet: how T and the binding values pass between core code and the Update Token script.

## 10. What the demo answer establishes

Example answer to question 2:

> Between `<start>` and `<end>`, the gateway recorded one successful `PublishReport` invocation on `Report::"q3-revenue"`. Agent `agent-17` performed it in execution T. Execution T started from an ID-JAG that is bound to an OP authentication of `(https://idp.example.org, 7f3c9a)` in session S. That identity resolves to `contractor@example.com`. The OP reported a passkey authentication. Cedarling allowed the action under the recorded policy version. All links are `resolved`.

The answer establishes:

- Execution T started from an ID-JAG bound to the person's authentication. The OP signed this binding.
- The agent, not the person, performed the invocation.
- Cedarling allowed the action, and the gateway reported that the invocation succeeded.

The answer does not establish:

- Independent passkey evidence. `amr` is the OP's statement. `FIDO_CEREMONY` is excluded (D10).
- That the person requested this specific task. The agent app can run both steps with a stored ID token by itself while the token is fresh. A stronger claim needs a binding between step 2 and an authenticated task request from the application, for example `INTENT_RECORDED` (deferred).
- That the person approved this exact action. That requires `APPROVAL_GRANTED` (deferred).
- The actual effect in the Reports API. `RUNTIME_EFFECT` is out of scope. `SUCCESS` is the gateway's report.
- That nothing else happened to the resource. Calls that bypass the gateway are not visible. A negative answer also needs evidence that all relevant sources were recording during the whole period. Without that evidence, the demo reports "no matching evidence found", not "did not happen".

## 11. Deferred and out of scope

- `FIDO_CEREMONY`. State on jans `main` (commit `0bdb55fe8f0`): jans-fido2 has the record builder, chain state, signer, and Lock transport (`service/audit/trace`), but no call site emits a record when a ceremony completes. To add it later: wire the emission, make the OP pass its `sid` to jans-fido2, align `session_issuer` between both producers, and define a reference that links one ceremony to one `AUTHENTICATION_EVENT`.
- A separate authorization server for the gateway API (cross-domain ID-JAG). The bootstrap record then comes from that server.
- `refresh_token` and access tokens as subject tokens of step 1. They have no binding to an authentication record.
- `INTENT_RECORDED` or another task-request binding (§10).
- `USER_CONFIRMATION_RECORDED`, `APPROVAL_GRANTED`, and `STEP_UP_REQUESTED`: the roles confirmed, approved, and re-authenticated.
- `DELEGATION_CREATED` (sub-agents).
- `RUNTIME_EFFECT`, external observers, and AWS.
- Unattributed evidence and `CORRELATION_ASSERTED`.
- Source-coverage evidence for negative answers.
- gRPC versions of the new retrieval endpoints.
- Identifying the agent by `client_id` only, without `act`. jans-auth already sets `client_id`, so this would remove one claim from the Update Token script. Revisit after the demo.
- Direct human actions without an agent (D12).

## 12. Open items

1. Run the full flow (sign-in, step 1, step 2, bootstrap emission) on the target jans-auth build (§9).
2. Define how T and the binding values pass between core code and the Update Token script (§9).
3. Decide whether `target` needs a service namespace.
4. Decide whether the gateway needs a signed observation time in addition to `signed_at`.
5. Reconcile with `design.md`: session-scoped authentication records (§5.1), `human_principal` (§6.1), and `upstream_token_ref` (§6.2).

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
2. The person runs the task. The agent app runs step 1 and step 2. Lock stores `EXECUTION_STARTED`, `AUTHORIZATION_DECISION`, and `CAPABILITY_INVOKED` for execution T.
3. `GET <base>/invocations` for `Report::"q3-revenue"` returns one invocation. The agent is `agent-17`, the initiator is `(https://idp.example.org, 7f3c9a)`, and all links are `resolved`.
4. `GET <base>/executions` for the person returns execution T.
5. After `max_age` expires, step 2 is rejected. The person re-authenticates and runs a second task. The second bootstrap record points to the second `AUTHENTICATION_EVENT`. The first execution still points to the first one.
6. When the bootstrap record is submitted after the invocation, the invocation link is `pending/record_not_received` until the bootstrap record arrives, and `resolved` afterwards.
7. When the gateway uses a token that the bootstrap record did not issue, the link is `conflict/token_mismatch`.
8. A client with only `trace.readonly` cannot call the two new endpoints.

## References

In the `lock-server-design` repository:

- `design.md`: event-kind catalog (Lifecycle and Checkpoint Event Kinds), Execution Continuity Bootstrap at Token Exchange, Evidence Graph Relationships, `parent_record_ids` relationship types, Security Considerations.
- `Lock-Server-TRACE-MVP-Design.md`: MVP outcome (§2), required fields and propagation profile (§7.1), event catalog (§7.2), token references (§7.3), indexes (§13).
- `auth-server-trace-design.md`: `AUTHENTICATION_EVENT` fields and the role of jans-auth in execution bootstrap.
- `auth-server-trace-design-MVP.md` and `fido-trace-design-MVP.md`: current MVP scope of jans-auth and jans-fido2.

In the jans repository:

- `docs/janssen-server/lock/trace.md`: current Lock TRACE documentation, including scopes.
- `docs/script-catalog/update_token/`: Update Token script.
- `jans-auth-server/server/.../token/ws/rs/IdJagService.java`, `IdJagValidatorService.java`, `JwtGrantService.java`: ID-JAG implementation.

External:

- Identity Assertion JWT Authorization Grant (IETF OAuth WG draft): https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-assertion-authz-grant/
- RFC 7523, JWT Profile for OAuth 2.0 Client Authentication and Authorization Grants: https://www.rfc-editor.org/rfc/rfc7523.html
- OpenID Connect Core 1.0, ID Token: https://openid.net/specs/openid-connect-core-1_0.html#IDToken
- RFC 8693, OAuth 2.0 Token Exchange: https://www.rfc-editor.org/rfc/rfc8693.html

In this folder:

- `lock-identity-correlation-example.md`: the earlier, broader draft.
