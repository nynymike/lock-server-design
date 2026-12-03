# MVP+1 demo requirements: agent app

## 1. Scope

This document lists the work for the agent app (`agent-17`). The agent app signs the person in, obtains an agent token for each task in two ID-JAG steps, and calls the gateway. It emits no TRACE records. The shared contracts are defined in `lock-mvp1-demo-identity-correlation.md` (the main document). If this document and the main document disagree, the main document wins and this document must be fixed.

The document also covers an optional investigator view that shows the Lock query results in the demo.

Keywords MUST, SHOULD, and MAY follow RFC 2119.

## 2. Requirements

### 2.1 Client registration and sign-in

| ID | Requirement | Main doc |
|---|---|---|
| APP-1 | The agent app MUST be a confidential OAuth client of jans-auth with: authorization code grant, token-exchange grant, JWT bearer grant, `accessTokenAsJwt=true`, a short access token lifetime, and the public subject type. | D1, D3, §3 |
| APP-2 | The agent app MUST sign the person in with the authorization code flow and PKCE, scope `openid`, and `max_age`. It MUST select the passkey authentication method with `acr_values`. The ACR name comes from the OP configuration. | D2 |
| APP-3 | The agent app MUST check that the ID token contains `auth_time`. | D2 |
| APP-4 | The agent app MUST keep the ID token and the ID-JAG on its server side. It MUST NOT send them or any user token to the gateway or the Reports API, and MUST NOT log them. | D1 |

### 2.2 Tasks

| ID | Requirement | Main doc |
|---|---|---|
| APP-5 | For each task, the agent app MUST run step 1: a token exchange with `grant_type=urn:ietf:params:oauth:grant-type:token-exchange`, `subject_token` = ID token, `subject_token_type=urn:ietf:params:oauth:token-type:id_token`, `requested_token_type=urn:ietf:params:oauth:token-type:id-jag`, `audience` = the jans-auth issuer, `resource` = the gateway API, and the needed `scope`, with client authentication. | §5, §9 |
| APP-6 | The agent app MUST then run step 2: `grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer`, `assertion` = the ID-JAG, with client authentication. The result is the agent token. | §5, §9 |
| APP-7 | The agent app MUST NOT reuse an ID-JAG or an agent token for another task. Each task gets its own execution T. | §5.2, §6.2 |
| APP-8 | If step 1 is rejected because the ID token expired, or step 2 is refused (`403 access_denied`) because `auth_time` is too old, the agent app MUST send the person to sign in again (with `max_age`) and then repeat both steps. | §6.2, §9 |
| APP-9 | The agent app MUST call the gateway with the agent token as the Bearer token. It SHOULD NOT send `Audit-*` headers. The gateway ignores them. | §6.2 |
| APP-10 | The agent app MUST NOT emit TRACE records. | §4 |

### 2.3 Demo UI

| ID | Requirement | Main doc |
|---|---|---|
| APP-11 | The UI MUST let the person sign in, start the task "publish report `<id>`", and see the result. | §3 |
| APP-12 | The UI SHOULD show T for each task, so the presenter can find it in Lock. | — |
| APP-13 | The UI SHOULD let the presenter run a second task after `max_age` expires, to show the re-authentication case (main doc §13, step 5). | §13 |

### 2.4 Investigator view (optional)

| ID | Requirement | Main doc |
|---|---|---|
| APP-14 | The investigator view MAY call `GET <base>/invocations` and `GET <base>/executions` on Lock and show the chain with link status. | §7.4 |
| APP-15 | The investigator view MUST use a separate OAuth client with the investigation scope. The agent client MUST NOT have this scope. | §7.5 |
| APP-16 | The investigator view resolves an email to `sub` before it calls Lock. A lookup in the OP user store is sufficient. Lock does not do this. | D8 |

## 3. Configuration

- OP issuer, client ID, client credential, redirect URI.
- `max_age` value and the passkey ACR name.
- Gateway URL and the gateway audience.
- Investigator view: Lock base URL and a separate client.

## 4. Acceptance tests

| ID | Test |
|---|---|
| APP-T1 | After sign-in, the ID token contains `auth_time`, and Lock has one `AUTHENTICATION_EVENT`. |
| APP-T2 | A task results in one step 1, one step 2, and one gateway call. The gateway receives only the agent token. |
| APP-T3 | Two tasks result in two different values of T. |
| APP-T4 | A task after the freshness limit leads to a refused step 2, a new sign-in, and then two successful steps. |
| APP-T5 | The investigator view shows the invocation, the agent, the initiator, and all links `resolved` for the demo task. |

## 5. Dependencies

- jans-auth: AUTH-15 and AUTH-18 to AUTH-21 for the two steps. Step 1 and step 2 are already implemented on jans `main` behind the feature flag, with tests, but without the TRACE claims. The agent app can start against them early. The flow was not yet run end to end.
- Gateway: GW-1 and GW-2. A stub gateway that prints the received token is sufficient at first.
- Lock: LOCK-21, LOCK-22, and LOCK-27 for the investigator view.

## 6. Out of scope

- A real AI agent. A scripted agent that runs fixed tasks is sufficient.
- `INTENT_RECORDED` or another task-request binding (main doc §10).

## 7. Open items

1. The `max_age` value for the demo. It must be short enough to show re-authentication and long enough to present one task.
2. Whether the investigator view is part of the demo or replaced by direct API calls.
