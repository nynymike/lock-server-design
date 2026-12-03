# MVP+1 demo requirements: jans-auth (OP)

## 1. Scope

This document lists the jans-auth work for the MVP+1 demo. The shared contracts are defined in `lock-mvp1-demo-identity-correlation.md` (the main document). If this document and the main document disagree, the main document wins and this document must be fixed.

jans-auth must:

- become a TRACE producer;
- emit `AUTHENTICATION_EVENT` for each authentication;
- remember which authentication each ID token and each ID-JAG is based on;
- issue the agent token in two ID-JAG steps (main doc §9);
- emit the bootstrap `EXECUTION_STARTED` record at step 2.

Keywords MUST, SHOULD, and MAY follow RFC 2119.

## 2. Current state

Checked on jans `main`, commit `0bdb55fe8f0`. Paths are relative to `jans-auth-server/`.

| Area | Current behavior | Code |
|---|---|---|
| TRACE | jans-auth has no TRACE code. | — |
| ID-JAG feature | Behind the feature flag `identity_assertion_authz_grant`. Settings: `idJagLifetime` (default 300 s), `idJagTrustedIdpIssuers`, `idJagIssueRefreshToken` (default `false`). | `model/.../FeatureFlagType.java`, `model/.../AppConfiguration.java` |
| Step 1: ID-JAG issuance | Token exchange with `requested_token_type=urn:ietf:params:oauth:token-type:id-jag`. Runs before the token-exchange script. Validates the ID token (signature, `iss`, `aud` contains the client, expiry). Copies `email`, `auth_time`, `acr`, `amr`. Sets `jti` to a random UUID. | `server/.../token/ws/rs/TokenExchangeService.java`, `IdJagService.java` |
| Step 1 script | `modifyIdJagPayload` runs before signing. Returning `false` reverts the claims; it does not reject. | `server/.../service/external/ExternalIdentityAssertionService.java` |
| Step 2: JWT bearer grant | Detects an ID-JAG by `typ`. Validates `typ`, issuer, signature, `aud` equal to the OP issuer, `client_id` equal to the client, expiry. Issues the access token through `createAccessToken`. | `server/.../token/ws/rs/JwtGrantService.java`, `IdJagValidatorService.java` |
| JWT access token | Update Token script (`modifyAccessToken`) runs before signing; `jti` is already set; returning `false` refuses the token (`403`). Core sets `client_id`, `scope`, `jti`, `auth_time`, `acr`. `aud` comes from the client (`Audience.setAudience`). | `server/.../model/common/AuthorizationGrant.java`; `docs/script-catalog/update_token/` |
| JWT or reference token | Per client: `accessTokenAsJwt`, default `false`. | `common/.../model/registration/Client.java` |
| ID token `jti` | Set from the token reference ID. | `server/.../model/token/IdTokenFactory.java` |
| Public session ID | `SessionId.getOutsideSid()` (the `sid` used in logout flows). | `common/.../model/session/SessionId.java` |
| `act` / `may_act` | Not handled. | — |
| Tests | `IdJagServiceTest`, `IdJagValidatorServiceTest`, `IdJagHttpTest`. | `server/src/test`, `client/src/test` |

Reference implementations of a Java TRACE producer:

- `jans-cedarling/bindings/jans-trace-java`: Java binding of `jans-trace-core` (canonicalization and Ed25519 signing, the same code that Lock uses to verify).
- `jans-fido2/server/.../service/audit/trace/`: signer, chain state, key loader, and Lock transport (`TraceLockTransport`, `LockAuditTokenService`).

## 3. Requirements

### 3.1 TRACE producer

| ID | Requirement | Main doc |
|---|---|---|
| AUTH-1 | jans-auth MUST sign records with a dedicated Ed25519 producer key. The key MUST be different from the OP token-signing keys (JWKS). It is registered in Lock with `authorized_event_kinds: ["AUTHENTICATION_EVENT", "EXECUTION_STARTED"]`. | §4 |
| AUTH-2 | `producer_id` MUST be stable (for example `jans-auth`). `producer_instance_id` identifies the node. | §4 |
| AUTH-3 | Each node MUST keep a producer chain (`producer_chain_id`, `sequence_number`, `prev_record_hash`). A `first_observed` genesis is sufficient for the demo. | — |
| AUTH-4 | Canonicalization and signing MUST produce bytes that Lock verifies. Use `jans-trace-java` (recommended) or follow the jans-fido2 implementation. | — |
| AUTH-5 | jans-auth MUST submit records to Lock with an access token that has `https://jans.io/oauth/lock/trace.write`. | — |
| AUTH-6 | Submission MUST be asynchronous with retries. Authentication and token issuance MUST NOT fail or wait because Lock is unavailable. A record dropped after retries MUST be logged. | — |
| AUTH-7 | Emission MUST be disabled by default. Use the configuration names proposed in `auth-server-trace-design.md` (Configuration): `enabledTraceEmission`, `traceProducerId`, `traceSigningKey`, `traceEndpoint`. | — |
| AUTH-8 | Records MUST NOT contain raw tokens or a value that can authenticate a browser session. Token fingerprints use `sha256:` plus lowercase hex of the token as issued (MVP §7.3). | §6 |

### 3.2 AUTHENTICATION_EVENT and binding 1

| ID | Requirement | Main doc |
|---|---|---|
| AUTH-9 | jans-auth MUST emit one `AUTHENTICATION_EVENT` when an authentication completes successfully. It SHOULD also emit one for a failed authentication when a session exists. | §6.1 |
| AUTH-10 | `trace.session_id` MUST be the public `sid` (`SessionId.getOutsideSid()`). `trace.session_issuer` MUST be the OP issuer. The record MUST NOT carry an execution pair at sign-in. | §6.1 |
| AUTH-11 | `subject.human_principal` MUST be `{issuer, sub}`. `sub` MUST be the same value that the OP puts into the ID token for the agent app. The agent app client MUST use the public subject type. | §3, §6.1 |
| AUTH-12 | `event` MUST contain `outcome`, `auth_method`, the achieved `acr`, and `amr` (fields of `auth-server-trace-design.md`, Event payload). | §6.1 |
| AUTH-13 | jans-auth MUST keep the `record_id` and `auth_time` of every `AUTHENTICATION_EVENT` of a session. A session can contain several authentications. | §6.1 |
| AUTH-14 | Binding 1. When jans-auth issues an ID token, it MUST store a binding from `(issuer, ID token jti)` to the `record_id` of the authentication on which the token is based, the `sid`, and `auth_time`. The binding MUST live at least as long as the ID token can be used at step 1. The developer chooses the storage. | §6.2 |

### 3.3 Step 1: ID-JAG issuance and binding 2

| ID | Requirement | Main doc |
|---|---|---|
| AUTH-15 | The feature flag `identity_assertion_authz_grant` MUST be enabled for the demo. Step 1 MUST use the built-in ID token validation. No token-exchange script is needed for step 1. | §9 |
| AUTH-16 | Binding 2. When jans-auth issues an ID-JAG for an ID token subject, core code MUST store a binding from `(issuer, ID-JAG jti)` to the ID token reference and the values of binding 1 (authentication `record_id`, `sid`, `auth_time`). The binding MUST live at least as long as the ID-JAG (`idJagLifetime`). If binding 1 is missing, binding 2 is stored without the authentication values. | §6.2 |
| AUTH-17 | Native SSO token exchange and other token-exchange behavior MUST stay unchanged. | §9 |

### 3.4 Step 2: agent token and bootstrap record

| ID | Requirement | Main doc |
|---|---|---|
| AUTH-18 | The agent app client MUST have the token-exchange and JWT bearer grant types, `accessTokenAsJwt=true`, a short access token lifetime, and the public subject type. `idJagIssueRefreshToken` stays `false`. | D3 |
| AUTH-19 | Step 2 MUST refuse the token when the ID-JAG has no `auth_time`, or when `auth_time` is older than the configured freshness limit. The Update Token script can do this by returning `false`, or core code does it. | §9 |
| AUTH-20 | jans-auth MUST mint `trace_execution_id` T for each successful step 2. T MUST be unique and at most 255 characters. `execution_authority` MUST be the OP issuer. | §6.2 |
| AUTH-21 | The agent token MUST carry `https://jans.io/trace/execution_id`, `https://jans.io/trace/execution_authority`, and `aud` with the gateway API. It MUST carry `act: {sub: <agent workload ID>}` (D3). `sub` is the person and `client_id` is the agent client. Claims that core and client configuration do not set are added by the Update Token script before signing. The mapping from client to agent workload ID is OP configuration. | §6.2 |
| AUTH-22 | Core code MUST emit the bootstrap `EXECUTION_STARTED` in the ID-JAG path of the JWT bearer grant, only after the agent token is issued. Fields are listed in main doc §6.2: `source_token_ref` is the ID-JAG, `upstream_token_ref` is the ID token, `issued_token_ref` is the agent token. `initial_capability_constraints`: `capabilities` are the granted scopes, `resources` come from the ID-JAG `resource` claim, `audiences` and `expiration` come from the agent token. | §6.2 |
| AUTH-23 | The `authenticated_by` parent MUST come from binding 2, looked up by the ID-JAG `jti`. If binding 2 or its authentication values are missing, the edge is omitted. | §6.2 |
| AUTH-24 | The developer MUST define how T and the binding values pass between core code and the Update Token script. Proposal to verify: core code mints T and resolves binding 2 before `createAccessToken` and puts the values into the execution context; the Update Token script reads them from there. | §12 item 2 |

## 4. Configuration

- TRACE emission: `enabledTraceEmission`, `traceProducerId`, `traceSigningKey`, `traceEndpoint` (AUTH-7).
- ID-JAG: feature flag `identity_assertion_authz_grant`; `idJagLifetime`; `idJagIssueRefreshToken=false`.
- `idJagTrustedIdpIssuers`: leave it empty, or list the OP's own issuer without a key source. Step 2 does not allow the own issuer automatically when the list is not empty (`IdJagValidatorService.verifyIssuer`). Without a key source, step 2 verifies the signature with the server's local keys (`verifySignature`). `IdJagHttpTest` covers the same-server case.
- Step 2: `auth_time` freshness limit; gateway audience; mapping from client to agent workload ID.
- Agent app client: grant types, `accessTokenAsJwt=true`, short access token lifetime, public subject type (AUTH-11, AUTH-18).

## 5. Acceptance tests

| ID | Test |
|---|---|
| AUTH-T1 | A passkey sign-in produces one `AUTHENTICATION_EVENT`. Lock accepts it. It carries `sid`, `human_principal`, and `amr`, and no execution pair. |
| AUTH-T2 | With Lock stopped, sign-in, step 1, and step 2 still succeed. Records are delivered after Lock restarts, or the drop is logged. |
| AUTH-T3 | Step 1 with a fresh ID token returns an ID-JAG with `auth_time`, `acr`, `amr`, and `client_id`. Step 2 returns a JWT with `sub`, `client_id`, `aud`, `jti`, both trace claims, and `act`. Lock accepts a bootstrap record with the ID-JAG in `source_token_ref`, the ID token in `upstream_token_ref`, the token `jti` in `issued_token_ref`, and `authenticated_by` pointing to the authentication of AUTH-T1. |
| AUTH-T4 | Step 2 with an ID-JAG whose `auth_time` is older than the freshness limit is refused. No bootstrap record is emitted. |
| AUTH-T5 | Step 1 by a client that is not in the ID token `aud` is rejected. Step 2 by a client other than the ID-JAG `client_id` is rejected. |
| AUTH-T6 | After a re-authentication in the same session, an ID-JAG from the new ID token leads to a bootstrap record that points to the new authentication. An ID-JAG from the older ID token points to the older authentication. |
| AUTH-T7 | If jans-auth accepts the same ID-JAG twice at step 2, each use produces a new T with the same `source_token_ref`. A later replay check that refuses the second use also passes this test. |
| AUTH-T8 | Native SSO token exchange works as before. |
| AUTH-T9 | No record contains a raw token or the session cookie value. |

## 6. Dependencies

- Lock accepts the two new kinds only after LOCK-1 to LOCK-8 are done. Before that, verify signatures with `jans-trace-core`, or test against a Lock development branch.
- The agent app (`mvp1-req-agent-app.md`) is the client for AUTH-T3 to AUTH-T7. A test client is sufficient.

## 7. Out of scope

- `FIDO_CEREMONY` and changes to jans-fido2.
- `refresh_token` and access tokens as subject tokens of step 1.
- A separate authorization server for the gateway API.
- Step-up inside an execution.
- `RUNTIME_EFFECT`, `INTENT_RECORDED`, approvals.

## 8. Open items

1. Run the full flow on the target build (main doc §12, item 1).
2. The handoff between core code and the Update Token script (AUTH-24).
3. The `auth_time` freshness limit and the access token lifetime for the demo.
4. Whether `aud` can be set to the gateway API through client configuration, or only through the Update Token script.
