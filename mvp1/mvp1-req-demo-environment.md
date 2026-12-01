# MVP+1 demo requirements: shared demo environment

## 1. Scope

This document lists the setup that connects the components of the MVP+1 demo. One owner (for example DevOps or the Lock developer) does this work. Without it, each component can pass its own tests while the end-to-end chain stays `pending`.

The shared contracts are defined in `lock-mvp1-demo-identity-correlation.md` (the main document).

Keywords MUST, SHOULD, and MAY follow RFC 2119.

## 2. Current state

Checked on jans `main`, commit `0bdb55fe8f0`.

- Lock derives the evidence domain from the submitting OAuth client. The Lock TRACE configuration has `clientDomainBindings` (entries with `clientId`, `evidenceDomainId`, `allowedProducerIds`) and `defaultEvidenceDomainId`. A client without a binding and without a usable default is rejected with `client_not_bound` (`EvidenceDomainResolver`).
- Producer keys are registered through `<base>/admin/producer-keys` with `https://jans.io/oauth/lock/trace.admin`. Keys are create-only. A key is rotated by registering a new `kid` (`Lock-Server-TRACE-MVP-Design.md` §6).
- Lock rejects a record whose `signed_at` is more than the configured skew (default 300 seconds) ahead of the Lock clock (MVP §7.1).

## 3. Requirements

| ID | Requirement | Main doc |
|---|---|---|
| ENV-1 | All demo clients that submit or read TRACE records MUST be bound to one evidence domain, for example `demo-mvp1`: the jans-auth client, the Cedarling client, the gateway client, and the investigator client. | §7.5 |
| ENV-2 | Each submitting client MUST list exactly its producers in `allowedProducerIds`: `jans-auth` for jans-auth; the Cedarling producer ID and the gateway producer ID for the gateway (one client or two). The investigator client lists none. | §4 |
| ENV-3 | Three producer keys MUST be registered in the demo domain: `jans-auth` with `["AUTHENTICATION_EVENT", "EXECUTION_STARTED"]`; the Cedarling producer with `["AUTHORIZATION_DECISION"]`; the gateway producer with `["CAPABILITY_INVOKED"]`. | §4 |
| ENV-4 | Lock MUST allow `first_observed` chain genesis for the demo producers, or their chains MUST be pre-registered through `<base>/admin/producer-chains`. | — |
| ENV-5 | The OP MUST have these clients: the agent app client (APP-1); the investigator client with the investigation scope; one or more Lock-submitting clients with `trace.write`; a setup client with `trace.admin`. | §7.5 |
| ENV-6 | The investigation scope (LOCK-27) MUST be registered in the OP, in the same way as the existing Lock scopes. | §7.5 |
| ENV-7 | The feature flag `identity_assertion_authz_grant` MUST be enabled in jans-auth. The Update Token script (AUTH-19, AUTH-21) MUST be enabled and apply to the agent app client. | §9 |
| ENV-8 | `idJagTrustedIdpIssuers` MUST be empty, or MUST list the OP's own issuer without a key source. Otherwise step 2 rejects the ID-JAG that jans-auth itself issued. | §9 |
| ENV-9 | The passkey authentication method MUST be enabled in the OP. The demo user MUST have an enrolled passkey. | §5 |
| ENV-10 | The gateway policy store (GW-9) and the Reports API stub (GW-1) MUST be deployed. | §3 |
| ENV-11 | All hosts MUST have synchronized clocks. | — |

## 4. Acceptance tests

| ID | Test |
|---|---|
| ENV-T1 | One record from each of the three producers is accepted by Lock in the demo domain. |
| ENV-T2 | A record submitted by a client bound to another domain does not appear in the investigator queries of the demo domain. The demo chain shows the link to it as `pending`. This test proves that a wrong binding is visible. |
| ENV-T3 | A submitting client cannot submit a record for a producer that is not in its `allowedProducerIds`. |
| ENV-T4 | The full scenario of main doc §13 passes in this environment. |

## 5. Open items

1. The name of the demo evidence domain.
2. One Lock client for the gateway and Cedarling together, or one client each.
