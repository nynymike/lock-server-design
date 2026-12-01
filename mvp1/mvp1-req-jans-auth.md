# MVP+1 demo requirements: jans-auth (OP)

## 1. Scope

This document lists the jans-auth work for the MVP+1 demo. The shared contracts are defined in `lock-mvp1-demo-identity-correlation.md` (the main document). If this document and the main document disagree, the main document wins and this document must be fixed.

jans-auth must:

- become a TRACE producer;
- emit `AUTHENTICATION_EVENT` for each authentication;
- remember which authentication each ID token is based on;
- exchange an ID token for a JWT agent token (RFC 8693);
- emit the bootstrap `EXECUTION_STARTED` record for each exchange.

Keywords MUST, SHOULD, and MAY follow RFC 2119.

## 2. Current state

Checked on jans `main`, commit `0bdb55fe8f0`. Paths are relative to `jans-auth-server/`.

| Area | Current behavior | Code |
|---|---|---|
| TRACE | jans-auth has no TRACE code. | — |
| Built-in token exchange | Native SSO only: `subject_token_type` `id_token`, `actor_token_type` `device-secret`. | `server/.../token/ws/rs/TokenExchangeService.java`, `TokenRestWebServiceValidator.java` |
| Token exchange script | Can reject the exchange, or skip the built-in validation and set the user. When it skips, the grant has no session. | `jans-core/script/.../ScriptTokenExchangeControl.java`; `docs/script-catalog/token_exchange/token-exchange.md` |
| `modifyResponse` | Runs after issuance. Cannot change signed claims. | same |
| JWT access token | `AuthorizationGrant.createAccessToken` calls the Update Token script (`modifyAccessToken`) with the JWT signer before signing. `jti` is already set. `TokenExchangeGrant` uses this method. | `server/.../model/common/AuthorizationGrant.java`, `TokenExchangeGrant.java`; `docs/script-catalog/update_token/` |
| JWT or reference token | Per client: `accessTokenAsJwt`, default `false`. | `common/.../model/registration/Client.java` |
| ID token `jti` | Set from the token reference ID. | `server/.../model/token/IdTokenFactory.java` |
| Public session ID | `SessionId.getOutsideSid()` (the `sid` used in logout flows). | `common/.../model/session/SessionId.java` |
| `act` / `may_act` | Not handled. | — |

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

### 3.2 AUTHENTICATION_EVENT

| ID | Requirement | Main doc |
|---|---|---|
| AUTH-9 | jans-auth MUST emit one `AUTHENTICATION_EVENT` when an authentication completes successfully. It SHOULD also emit one for a failed authentication when a session exists. | §6.1 |
| AUTH-10 | `trace.session_id` MUST be the public `sid` (`SessionId.getOutsideSid()`). `trace.session_issuer` MUST be the OP issuer. The record MUST NOT carry an execution pair at sign-in. | §6.1 |
| AUTH-11 | `subject.human_principal` MUST be `{issuer, sub}`. `sub` MUST be the same value that the OP puts into the ID token for the agent app. The agent app client MUST use the public subject type. | §3, §6.1 |
| AUTH-12 | `event` MUST contain `outcome`, `auth_method`, the achieved `acr`, and `amr` (fields of `auth-server-trace-design.md`, Event payload). | §6.1 |
| AUTH-13 | jans-auth MUST keep the `record_id` and `auth_time` of every `AUTHENTICATION_EVENT` of a session. A session can contain several authentications. | §6.1 |
| AUTH-14 | When jans-auth issues an ID token, it MUST store a binding from `(issuer, ID token jti)` to the `record_id` of the authentication on which the token is based, the `sid`, and `auth_time`. The binding MUST live at least as long as the ID token can be exchanged. The developer chooses the storage. | §6.1, §6.2 |

### 3.3 Token exchange

| ID | Requirement | Main doc |
|---|---|---|
| AUTH-15 | A token-exchange custom script MUST accept this profile: `grant_type` token exchange, `subject_token_type=urn:ietf:params:oauth:token-type:id_token`, `requested_token_type=urn:ietf:params:oauth:token-type:access_token`, and `audience` equal to the configured gateway API. For this profile only, the script skips the built-in validation and sets the user. | §9 |
| AUTH-16 | The script MUST validate the ID token: OP signature, `iss`, expiry, `aud` that contains the authenticated calling client (or a client explicitly allowed to exchange it), and `auth_time` not older than the configured freshness limit. It MUST reject every other case. It SHOULD reject the exchange when session `sid` has ended. | §9 |
| AUTH-17 | Native SSO token exchange and the ID-JAG path MUST keep their current behavior. | §9 |
| AUTH-18 | The agent app client MUST have `accessTokenAsJwt=true`, a short access token lifetime, and the token-exchange grant type. These are OP client settings for the demo. | D3 |
| AUTH-19 | jans-auth MUST mint `trace_execution_id` T for each successful exchange. T MUST be unique and at most 255 characters. `execution_authority` MUST be the OP issuer. | §6.2 |
| AUTH-20 | An Update Token script MUST add these claims to the agent token before signing: `act: {sub: <agent workload ID>}`, `https://jans.io/trace/execution_id`, and `https://jans.io/trace/execution_authority`. `aud` MUST be the gateway API. `sub` MUST be the person. The mapping from the client to the agent workload ID is OP configuration. | §6.2 |
| AUTH-21 | jans-auth MUST emit the bootstrap `EXECUTION_STARTED` from core code, only after the agent token is issued. Fields are listed in main doc §6.2. `issued_token_ref` uses the `jti` of the issued token. `initial_capability_constraints`: `capabilities` are the granted scopes, `audiences` and `expiration` come from the issued token, `resources` come from the `resource` request parameter when present. | §6.2 |
| AUTH-22 | The `authenticated_by` parent MUST come from the binding of AUTH-14. If the binding is missing, jans-auth MAY look up `(session_issuer, session_id, auth_time)`, but only a single match counts. With no single match, the edge is omitted. | §6.2 |
| AUTH-23 | The developer MUST define how the scripts pass T, the session, the source token reference, the authentication `record_id`, and the issued `jti` to the core emitter. Proposal to verify: the scripts put the values into the execution context attributes, and core code reads them after `createAccessToken`. If the hooks cannot do this, add a core hook and keep the exchange policy in the script. | §9, §12 item 2 |

## 4. Configuration

- TRACE emission: `enabledTraceEmission`, `traceProducerId`, `traceSigningKey`, `traceEndpoint` (AUTH-7).
- Token exchange profile: gateway audience, ID token freshness limit, clients allowed to exchange, mapping from client to agent workload ID.
- Agent app client: `accessTokenAsJwt=true`, short access token lifetime, token-exchange grant type, public subject type (AUTH-11, AUTH-18).

## 5. Acceptance tests

| ID | Test |
|---|---|
| AUTH-T1 | A passkey sign-in produces one `AUTHENTICATION_EVENT`. Lock accepts it. It carries `sid`, `human_principal`, and `amr`, and no execution pair. |
| AUTH-T2 | With Lock stopped, sign-in and token exchange still succeed. Records are delivered after Lock restarts, or the drop is logged. |
| AUTH-T3 | An exchange of a fresh ID token by its audience client returns a JWT with `sub`, `act.sub`, `aud`, `jti`, and both trace claims. Lock accepts a bootstrap record whose `issued_token_ref.jti` equals the token `jti` and whose `authenticated_by` points to the authentication of AUTH-T1. |
| AUTH-T4 | An exchange of an ID token older than the freshness limit is rejected. No bootstrap record is emitted. |
| AUTH-T5 | An exchange by a client that is not in the ID token `aud` and not allowed is rejected. |
| AUTH-T6 | After a re-authentication in the same session, a new ID token leads to a bootstrap record that points to the new authentication. An older ID token that is still fresh points to the older authentication. |
| AUTH-T7 | Native SSO token exchange works as before. |
| AUTH-T8 | No record contains a raw token or the session cookie value. |

## 6. Dependencies

- Lock accepts the two new kinds only after LOCK-1 to LOCK-8 are done. Before that, verify signatures with `jans-trace-core`, or test against a Lock development branch.
- The agent app (`mvp1-req-agent-app.md`) is the client for AUTH-T3 to AUTH-T6. A test client is sufficient.

## 7. Out of scope

- `FIDO_CEREMONY` and changes to jans-fido2.
- Access tokens as subject tokens.
- Step-up inside an execution.
- `RUNTIME_EFFECT`, `INTENT_RECORDED`, approvals.

## 8. Open items

1. Run the full exchange on the target build (main doc §12, item 1).
2. The script-to-core handoff (AUTH-23).
3. The ID token freshness limit and the access token lifetime for the demo.
4. Whether the exchange is rejected after logout of session `sid` (AUTH-16).
