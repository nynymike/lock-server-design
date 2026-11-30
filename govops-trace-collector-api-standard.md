# GovOps TRACE Collector API

**Status:** Editors' review draft, condensed from `govops-trace-collector-api.md` (Draft 1).
**Applies to:** TRACE record profile `tag:govops.owasp.org,2026:trace-v1` (`govops-trace-profile.md`).

This document states the normative behavior of the Collector API for review. The full draft remains the source of the requirement identifiers, rationale, examples, OpenAPI definition, test vectors, and conformance suite. Where the two documents differ, this document is in error.

## 1. Introduction

TRACE producers sign evidence records. Producers include policy decision points, enforcement points, identity systems, and effect observers. A **Collector** receives these records, verifies them, durably accepts them, and returns a receipt. This document specifies the REST interface for submitting records to a Collector and the metadata used to discover that interface, so that any producer can submit to any conforming Collector.

**In scope:** submission (single and bulk), optional receipt lookup, discovery, TLS and OAuth 2.0 access control, formats and limits, when acceptance may be acknowledged, idempotency, errors, and intermediaries.

**Out of scope:** storage, replication, internal receipt chains, anchoring, retrieval, analytics, derived assessments such as settlement or capability resolution, and how keys and evidence domains are provisioned.

The record schema and its cryptographic suite belong to the TRACE record profile. The profile governs record content and cryptography. This document governs API behavior.

**Principles.**

1. The evidence is the signed bytes, not the transport.
2. Receiving, verifying, accepting, and assessing a record are separate.
3. Nothing outside the signed record can select the evidence domain, raise trust, or replace the producer's signature.
4. A new cryptographic suite arrives as a new profile, not a new API version.

## 2. Conventions and terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" are to be interpreted as described in BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in all capitals.

| Term | Meaning |
|---|---|
| Record | The complete signed top-level JSON object, including `signature`. |
| Profile | The TRACE record profile named by `trace.eat_profile`. |
| Producer | The signer, named by the signed `producer` member. |
| Submitter | The authenticated OAuth client that sends a request, identified by `(issuer, client_id)`. |
| Forwarder | A submitter that relays records signed by other producers. |
| Evidence domain | The Collector's isolation partition, derived from the submitter. |
| Key registry | An administratively provisioned map from `(evidence domain, producer_id, kid)` to a public key and the event kinds that key may sign. |
| Record identity | `(evidence domain, producer_id, record_id)`. |
| `content_digest` | The Collector-computed fingerprint of the complete record, including `signature`, written `<algorithm>:<value>` as the profile defines. |

## 3. Endpoints

| Method and path | Purpose | Scope |
|---|---|---|
| `POST /api/v1/audit/trace` | Submit one record | Ingestion |
| `POST /api/v1/audit/trace/bulk` | Submit a batch (optional) | Ingestion |
| `GET /api/v1/audit/trace/receipts/{producer_id}/{record_id}` | Receipt lookup (optional) | Receipt |
| `GET /.well-known/govops-trace-configuration` | Metadata | None |

A Collector MAY add a path prefix. Clients MUST use the URLs published in the metadata.

## 4. Authentication and authorization

### 4.1 Transport and tokens

**Transport.**

- Ingestion requests MUST use TLS 1.2 or later, and TLS 1.3 SHOULD be supported.
- SSL 3.0, TLS 1.0, and TLS 1.1 MUST NOT be negotiated.
- A Collector MUST NOT serve these endpoints over cleartext HTTP, and MUST NOT redirect such requests to HTTPS.
- Clients MUST validate the certificate chain and host name.

**Tokens.** A request MUST carry an OAuth 2.0 access token in the `Authorization` header, never in the query or the body. A Collector MUST support:

- bearer tokens (RFC 6750);
- JWT access tokens (RFC 9068) issued under the client credentials grant.

JWT validation works as follows:

- The Collector validates the token with the issuer's keys, obtained from the `jwks_uri` in the issuer's RFC 8414 metadata.
- It checks `iss`, `aud`, `exp`, `nbf`, the client identifier, and the scope.
- It MUST reject the `none` algorithm and symmetric algorithms.
- It MUST NOT fetch keys from the `jku`, `x5u`, or `jwk` header parameters.
- A token that carries `cnf` MUST be rejected if its proof cannot be verified. It is never treated as a bearer token.

Introspection (RFC 7662), DPoP (RFC 9449), and certificate-bound tokens (RFC 8705) are OPTIONAL. Introspection is REQUIRED for any authorization server listed with `token_format: "introspection"`. Sender-constrained tokens are RECOMMENDED for forwarders, which SHOULD also authenticate to their authorization server with `private_key_jwt` or `tls_client_auth`.

The token MUST be validated before the body is processed, and its `aud` MUST contain the Collector's metadata `issuer`.

- A token failure yields `401 UNAUTHENTICATED` with a `WWW-Authenticate` header.
- If the Collector cannot obtain validation keys or an introspection result, and has nothing valid cached, it MUST respond `503 COLLECTOR_UNAVAILABLE` and accept nothing.
- Introspection results MUST NOT be cached beyond the token's `exp`. A limit of five minutes or less is RECOMMENDED.
- A Collector SHOULD reject JWTs whose lifetime exceeds a configured maximum.

### 4.2 Submitter identity, scopes, and evidence domain

**Identity.** The submitter identity is `(issuer, client_id)`. Two identities are equal only when both parts match as exact strings.

- `client_id` alone MUST NOT identify a submitter, bind a domain, or grant a permission. The pair MUST NOT be concatenated into one string unless the encoding is unambiguous.
- For a JWT, `issuer` is the validated `iss`, and it MUST be a configured issuer.
- For introspection, `issuer` is the server whose endpoint returned `active: true`. An `iss` in the response, if present, MUST match it.
- `client_id` is the claim named by that server's `client_id_claim`, which defaults to `client_id`.
- If that claim is missing or is not a non-empty string, the request fails with `401`. The Collector MUST NOT fall back to `sub`, `azp`, or a certificate subject.
- The identity MUST NOT come from headers, the body, the record, or a client certificate.

**Scopes.**

- The Collector MUST publish exactly one ingestion scope as `ingestion_scope`. The RECOMMENDED value is `trace.write`.
- A token without that scope yields `403 INSUFFICIENT_SCOPE`.
- The ingestion scope MUST NOT authorize anything else. Receipt lookup uses a separate `receipt_scope`.

**Evidence domain.**

- The Collector MUST derive the evidence domain from the submitter identity and its own configuration. It does this before any key lookup, identity lookup, or routing.
- An unbound submitter MUST be rejected with `403 EVIDENCE_DOMAIN_NOT_BOUND`. A multi-domain Collector MUST NOT apply a default domain.
- The domain MUST NOT be read from the request or the record. A signed `evidence_domain_id` member is ignored.
- Every read and write MUST be scoped to the domain. No response, error, controllable timing, or idempotency result may reveal another domain's records, keys, or receipts.

### 4.3 Submission authorization and producer verification

These are independent checks, and neither substitutes for the other.

**Submission authorization.**

- The Collector MUST configure which submitter identities may submit for which `producer_id` values.
- By default, a submitter may submit only for its own producer.
- A submitter that isn't permitted MUST be rejected with `403 SUBMITTER_NOT_AUTHORIZED`, before any key or signature processing.

**Producer verification.**

- Keys come only from the key registry. A Collector MUST NOT accept a key from a request.
- Producer identity and `kid` come only from the signed record.
- A key may sign a record only if it is registered for the record's `producer_id`, is valid at the evaluation time, and lists the record's `trace.event_kind`.
- A registry entry holds at least `producer_id`, `kid`, the public key, `authorized_event_kinds`, `valid_from`, `valid_until`, and `revoked_at`.

### 4.4 Time used for key validity

The evaluation time `T` is the Collector's own clock when it checks the key of a record that has not been accepted before. The Collector MUST NOT use any time supplied by the client or the record. This excludes `trace.signed_at`, the `Date` header, and broker timestamps.

A key is valid at `T` when:

- `valid_from` is absent or at most `T`;
- `valid_until` is absent or later than `T`; and
- `revoked_at` is absent or later than `T`.

`T` is no later than `received_at`. For each accepted record, the Collector MUST retain the identity of the verifying key and the value of `T`. A replay is answered before any key check, and the key of an accepted record is never re-evaluated.

This rule stops anyone holding an expired or revoked key from backdating records. It also means an honestly signed record that arrives after its key expired is rejected with `KEY_NOT_VALID`. To limit this, operators SHOULD:

- keep rotated-out keys valid for at least the longest delivery delay they tolerate;
- not revoke keys for routine rotation; and
- set `valid_from` earlier than first use by at least the expected clock skew.

After the operator extends a key's validity, the same bytes can be resubmitted. Intermediaries SHOULD keep records that were rejected with `KEY_NOT_VALID`.

## 5. Processing order

A Collector MUST produce results as if it ran these steps in order, and MUST report the first failure. Steps 1 to 6 apply to the request, and steps 7 to 16 to each record. A replay skips steps 10a to 14.

| # | Step | Failure |
|---|---|---|
| 1 | TLS | Connection refused |
| 2 | Validate token, derive submitter | `401 UNAUTHENTICATED`; `503` if keys are unavailable |
| 3 | Ingestion scope | `403 INSUFFICIENT_SCOPE` |
| 4 | Evidence domain | `403 EVIDENCE_DOMAIN_NOT_BOUND` |
| 5 | Media type, encoding, body size, rate | `415`, `413`, `429` |
| 6a | Strict-parse the whole body | `400 MALFORMED_JSON` (whole request) |
| 6b | Envelope: an object for single submission, a valid array for bulk | `400 SCHEMA_INVALID` or `BATCH_*` (whole request) |
| 7 | Submitter-to-producer permission | `403 SUBMITTER_NOT_AUTHORIZED` |
| 8 | Record size | `413 RECORD_TOO_LARGE` |
| 9 | Identify: an object with string `producer`, `record_id`, and `trace.eat_profile`, in a profile the Collector can canonicalize | `400 SCHEMA_INVALID`, `UNSUPPORTED_PROFILE` |
| 10 | Compute `content_digest`. If an accepted record has the same identity and digest, and its replay data is retained, return its receipt | None (replay) |
| 10a | Current rules for new records: profile accepted, required members, `record_id` form, `producer` equals `producer_chain.producer_id`, event-kind schema, array limits, correlation context | `400 SCHEMA_INVALID`, `UNSUPPORTED_PROFILE`, `PRODUCER_IDENTITY_MISMATCH`, `MISSING_EXECUTION_CONTEXT` |
| 11 | Key lookup, validity at `T`, event-kind permission | `400 KEY_UNKNOWN`, `KEY_NOT_VALID`, `EVENT_KIND_NOT_AUTHORIZED` |
| 12 | Signature encoding, algorithm, verification | `400 SIGNATURE_MALFORMED`, `UNSUPPORTED_ALGORITHM`, `SIGNATURE_INVALID` |
| 13 | Identity exists with a different digest | `409 RECORD_ID_CONFLICT` |
| 14 | Chain admission, then integrity and completeness | `400 CHAIN_NOT_REGISTERED`; otherwise flags |
| 15 | Atomic, durable commit | `503 COLLECTOR_UNAVAILABLE`, `500 INTERNAL_ERROR` |
| 16 | Return the receipt | None |

A failure in step 6a or 6b rejects the whole request. Any other failure rejects only the affected record.

## 6. Wire format

### 6.1 Media types and strict JSON

**Media types.**

- Requests use `application/json` in UTF-8. Any other type yields `415 UNSUPPORTED_MEDIA_TYPE`.
- `Content-Encoding: gzip` is OPTIONAL. A Collector that supports it MUST list it in `content_encodings_supported`, and clients MUST NOT send unlisted encodings.
- Limits apply to the decoded body and MUST be enforced during decoding.
- Errors use `application/problem+json`.
- Headers that claim to carry producer identity, `kid`, domain, or correlation values MUST be ignored.

**Strict JSON.** The body MUST be parsed as one document before any element is processed. The whole request MUST be rejected with `400 MALFORMED_JSON` if the body contains any of the following:

- invalid UTF-8 or Unicode;
- a duplicate member name at any depth;
- `NaN` or `Infinity`;
- a value the profile cannot canonicalize;
- trailing content after the document;
- nesting deeper than `max_nesting_depth`.

### 6.2 The profile contract

**What the profile defines:**

- the signature algorithms and key representation;
- the signature input and its encoding;
- canonicalization;
- the digest algorithm and its textual form;
- the genesis sentinel;
- event kinds and their schemas;
- any strictness beyond §6.1.

**Collector rules.** The Collector MUST apply the rules of the record's own profile, as advertised in its metadata. It MUST NOT negotiate an algorithm, accept one named in a request or header, or apply one profile's rules to another profile's record.

**What a usable profile provides:**

- a deterministic canonicalization, under which two records share a canonical form only if they are semantically identical;
- a collision-resistant digest of the complete record, with exactly one textual form;
- a signed scope covering every member except `signature`;
- keys that state their algorithm.

**Members the Collector reads:**

| Member | Rule |
|---|---|
| `producer` | MUST equal `producer_chain.producer_id` byte for byte. |
| `kid` | Selects the key. |
| `record_id` | Part of the record identity. |
| `trace.eat_profile` | MUST be listed in `trace_profiles`. |
| `trace.event_kind` | MUST be permitted for the key. |
| `trace.signed_at` | A claim only. Never used for ordering or for key validity. |
| `producer_chain.*` | Chain position and linkage. |
| `signature` | The producer's signature. |

Unknown members MUST be preserved, and are covered by the signature. A Collector MUST NOT add, remove, or rename members.

### 6.3 Verification, identity, and preservation

**Verification.** Verification uses the key named by the signed `kid` and the algorithm the profile defines. That algorithm MUST be listed for the profile and MUST match the registered key. No key or algorithm is ever taken from the request.

**Digest.** `content_digest` is computed by the Collector. A producer-supplied value has no effect. Digests are compared as exact strings.

**Record ID.**

- `record_id` MUST be either a lowercase canonical UUID (RFC 9562) or an uppercase 26-character ULID. Any other form yields `SCHEMA_INVALID`.
- It is compared exactly.
- Different producers may use the same value.

**Preservation.**

- The Collector MUST store the record so that its canonical form, signature input, and digest can be reproduced exactly.
- It MUST NOT insert anything into the record.
- It SHOULD keep the received bytes.
- A resubmission that differs only in whitespace, member order, or number spelling is the same record.

### 6.4 Limits

Limits MUST be enforced before any cryptographic work, published in the metadata, and honored for every authorized submitter. A Collector MAY grant some submitters higher limits, but MUST NOT enforce limits lower than the ones it publishes.

| Limit | Member | Minimum | Recommended | Failure |
|---|---|---|---|---|
| Bytes per record | `max_record_bytes` | 65,536 | 262,144 | `413 RECORD_TOO_LARGE` |
| Bytes per bulk body | `max_batch_bytes` | 1,048,576 | 8 MiB | `413 REQUEST_TOO_LARGE` |
| Records per batch | `max_batch_records` | 100 | 500 | `400 BATCH_TOO_MANY_RECORDS` |
| Nesting depth | `max_nesting_depth` | 16 | 32 | `400 MALFORMED_JSON` |

The profile sets array limits inside a record. Violations are reported as `SCHEMA_INVALID`. A signed array is never truncated.

## 7. Submission and acceptance

### 7.1 Acceptance and responses

**Verification** shows that a registered, valid, authorized key signed the bytes. **Acceptance** means the Collector durably holds the record and its receipt, and returns the same receipt for any identical resubmission. **Assessment** happens later and is outside this API.

- A record that fails verification MUST NOT be reported as accepted.
- A Collector MAY quarantine such a record under separate access control. It still rejects the submission, and the quarantined record stays out of retrieval and correlation.
- Acceptance does not mean the record is true, complete, or authorized.
- A Collector MUST NOT label a record as settled, complete, or anchored because it was accepted.
- Assessments MUST NOT modify the record.

The body of a single submission is exactly one record.

| Status | Meaning |
|---|---|
| `201` | First acceptance |
| `200` | Replay of an earlier acceptance |
| `400`, `409`, `413`, `415` | Rejection |
| `401`, `403` | Authentication or authorization failure |
| `429`, `500`, `503` | Nothing was accepted. Retrying is safe. |

`202` is not used. Clients MUST treat both `201` and `200` as acceptance, and use `idempotent_replay` to tell them apart.

### 7.2 Receipt

| Member | Requirement |
|---|---|
| `accepted`, `producer_id`, `record_id` | REQUIRED |
| `content_digest` | REQUIRED. Producers SHOULD compare it with their own. |
| `receipt_id` | REQUIRED. Opaque, unique in the domain, and identical on every replay. |
| `received_at` | REQUIRED. RFC 3339 UTC with exactly millisecond precision and `Z`. Identical on every replay. |
| `idempotent_replay` | REQUIRED. `true` only on replay. |
| The four chain flags (§8.2) | REQUIRED if `synchronous_integrity_flags` is `true`, otherwise omitted. |
| `unattributed_flag` | REQUIRED if the Collector accepts records without correlation context (§9). |
| `chain_admission`, `receipt_sequence` | OPTIONAL. Clients MUST NOT depend on `receipt_sequence`. |

Collectors MAY add members, and clients MUST ignore unknown ones. A receipt states only that this Collector, in this domain, verified these bytes against a registered key and durably accepted them at `received_at`. It is not a Collector signature.

### 7.3 Durability

A Collector MUST NOT return a receipt until all of the following are true:

- steps 2 to 14 have succeeded (steps 2 to 10 for a replay);
- the record and its receipt data are committed to storage that survives a crash and a restart (and, under `acceptance_durability: "replicated_durable"`, the loss of one storage node);
- the receipt being returned is the one that was persisted.

It MUST NOT acknowledge from memory, from an unflushed queue, or from an internal broker that has not confirmed the write. If the commit fails, it MUST return `503` or `500`, and MUST leave no visible record, receipt, or index entry. A client that times out resubmits the same bytes. It then receives either a first acceptance or a replay, never two receipts.

### 7.4 Receipt lookup (optional)

A Collector MAY offer receipt lookup so that producers behind intermediaries can reconcile. If it does, it publishes `trace_receipt_endpoint` (an RFC 6570 template) and `receipt_scope`.

**Access.** A lookup needs, in order:

1. a valid token (`401` otherwise);
2. the receipt scope (`403 INSUFFICIENT_SCOPE`);
3. a bound domain (`403 EVIDENCE_DOMAIN_NOT_BOUND`);
4. receipt-read permission for the `producer_id`.

Receipt-read permission is configured separately from submission permission, and is denied by default. Without it, the Collector returns `403 RECEIPT_ACCESS_DENIED` whether or not a receipt exists.

**Responses.**

- `200` returns the stored receipt, without `idempotent_replay` and without any part of the record. It MAY be cached privately.
- `404 RECEIPT_NOT_FOUND` MUST NOT be cached, and is not evidence of rejection. Within `idempotency_retention_seconds` of the first submission it means "not accepted yet". After that period it is inconclusive.
- If the returned digest differs from the caller's own, the caller MUST NOT treat its record as accepted, and SHOULD raise an alert.

Lookups SHOULD be rate-limited per submitter.

## 8. Producer chains

A chain is identified by `(producer_id, producer_instance_id, producer_chain_id)` and ordered by `sequence_number`. Records may arrive in any order.

- Admission can reject a record. Integrity and completeness findings never do.
- Admission does not depend on integrity, completeness, or arrival order.
- A record that fails verification MUST NOT create or alter chain state.

### 8.1 Admission

`producer_chain_registration_modes_supported` MUST include `first_observed_genesis`, `pre_registered_genesis`, or both.

**`pre_registered_genesis`.** An administrator registers the chain in advance, and the chain is admitted whatever the arrival order. If this is the only mode listed, a record of an unregistered chain is rejected with `400 CHAIN_NOT_REGISTERED` at any position, and nothing is stored.

**`first_observed_genesis`.** The Collector anchors an unregistered chain at its first verified record. If that record is not at position 1, `coverage_gap_flag` is set. A genesis record that arrives later is still accepted.

**`linked_restart_genesis`** (optional). The Collector also admits a genesis record carrying a profile-defined signed link to an admitted chain of the same producer, in the same domain.

An admitted chain stays admitted. Once an administrator registers a rejected chain, the same bytes can be resubmitted.

### 8.2 Flags and assessment

| Flag | Set when |
|---|---|
| `chain_link_failure_flag` | The held predecessor's digest differs from `prev_record_hash`. Also set if position 1 lacks the genesis sentinel, or a later position carries it. |
| `equivocation_flag` | Another validly signed record holds the same position. Both are kept, and neither is chosen. |
| `coverage_gap_flag` | The predecessor is not held, and the record is not at position 1. |
| `late_flag` | `received_at` exceeds `signed_at` by more than the lateness policy. Lateness alone never causes rejection. |

Flags describe the state at first acceptance and are repeated unchanged on replay.

A Collector MAY assess chains after acceptance instead. If it does:

- it MUST omit all four flags from every receipt, and MUST NOT advertise `synchronous_integrity_flags: true`;
- an absent flag means "not assessed", and clients MUST NOT read it as `false`;
- it MUST NOT present a chain as intact while the assessment is pending.

A Collector that advertises `synchronous_integrity_flags: true` MUST return all four flags in every receipt. Admission is always evaluated before acceptance.

## 9. Correlation context

If `execution_correlation_required` is `true` (the default), a record that lacks `trace_execution_id` or `execution_authority` MUST be rejected with `MISSING_EXECUTION_CONTEXT`. If it is `false`, such a record MAY be accepted, and the receipt then MUST include `unattributed_flag: true`.

## 10. Idempotency and conflicts

Idempotency is keyed on record identity and `content_digest`. No `Idempotency-Key` header is used.

**Replays.** A submission with the same identity and digest as an accepted record whose replay data is retained receives `200` and the original receipt. The receipt carries the same `receipt_id`, `received_at`, digest, and flags, and nothing new is created.

- Later key rotation, expiry, or revocation MUST NOT turn a replay into a rejection.
- A replay is returned only to a submitter that is currently permitted.

**Conflicts.** A verified submission with the same identity and a different digest receives `409 RECORD_ID_CONFLICT`.

- The first record stays authoritative and MUST NOT be replaced.
- The response SHOULD include `existing_content_digest` and `submitted_content_digest`.
- A conflicting record MAY be quarantined, but MUST NOT be admitted under the contested identity.
- Concurrent submissions MUST be serialized per identity.

**Not conflicts.**

- A different `record_id` at the same chain position is accepted, and flagged as equivocation.
- The same `record_id` from another producer or domain is a different identity.

**Retention.** Replay data is the identity, digest, and receipt of an accepted record. It MUST be kept for at least `idempotency_retention_seconds` after `received_at`, and for as long as the record is held.

- The value MUST be at least 86,400. At least 604,800 is RECOMMENDED.
- When retention varies by domain, the shortest value is published.
- Replay data may be deleted earlier only to meet a legal or contractual obligation.

**What applies to a replay.** Within retention, a matching resubmission MUST receive the original receipt if it passes the current request-admission rules:

- authentication, scope, domain binding, and permission;
- media type and rate;
- strict JSON and the envelope;
- size limits.

Record-content rules do not apply to a replay:

- whether the profile is still accepted for new records;
- schema and correlation rules;
- key validity and signature;
- chain admission.

A withdrawn profile MUST remain available for replay until all of its records are past retention, and it is listed in `trace_profiles_replay_only` during that time. A Collector SHOULD NOT lower its size limits while it holds replay data that the lower limits would exclude.

**After retention.** A resubmission is evaluated as a new record, and gets a new receipt if accepted. Conflict protection ends with retention.

- Clients that need longer deduplication MUST NOT rely on the Collector.
- Consumers MUST treat accepted records with the same identity and digest as one record.
- A record's maximum time in a broker pipeline SHOULD be shorter than `idempotency_retention_seconds`.

## 11. Bulk submission (optional)

**Request.** The body is a JSON array of 1 to `max_batch_records` records, no larger than `max_batch_bytes`. Unless `bulk_mixed_producers_supported` is `true`, every element that has a string `producer` MUST name the same producer. A Collector that does not offer bulk submission omits `trace_bulk_ingestion_endpoint`.

**Whole-request failures.** These reject the entire request: `MALFORMED_JSON`, `BATCH_NOT_ARRAY`, `BATCH_EMPTY`, `BATCH_TOO_MANY_RECORDS`, `REQUEST_TOO_LARGE` (`413`), `BATCH_MIXED_PRODUCERS`, and `SUBMITTER_NOT_AUTHORIZED` (`403`). With mixed producers, `SUBMITTER_NOT_AUTHORIZED` is reported per element instead.

**Processing.** A batch is a set of independent submissions, not a transaction.

- One element's failure MUST NOT affect another.
- Each element MUST be committed durably before it is reported as accepted.
- Identity decisions MUST match one-at-a-time processing in array order. `[R, R]` gives an acceptance and then a replay. `[R, R′]`, with the same identity and different content, gives an acceptance and then a conflict.

**Response.** With a valid envelope the status is `200`, even if every element failed. `207` is not used. The body is `{"results": [...]}`, with one entry per element, in order, each with a zero-based `index`.

- An accepted entry is a receipt plus `index`.
- A rejected entry has `accepted: false`, `index`, `error`, and also `producer_id` and `record_id` when they can be read. `error` is a Problem Details object whose status is the one the single endpoint would have returned.
- If the batch cannot be processed at all, the response is a request-level `503`, `500`, or `429`, and nothing is accepted.

**Ordering and retry.**

- Producers SHOULD order each chain's records by `sequence_number`. No outcome may depend on whether a predecessor has arrived.
- Clients surface entries marked `retryable: false` to an operator.
- Clients resubmit entries marked `retryable: true` unchanged, either alone or as part of the whole batch.
- After a request-level error or a timeout, clients MUST resubmit the same bytes.

## 12. Errors and retry

**Format.** Every error is an RFC 9457 Problem Details object.

- REQUIRED members: `type` (`https://govops.owasp.org/trace/errors/` followed by the code in lowercase with hyphens), `title`, `status`, `code`, and `retryable`. `retryable` is `true` if the same bytes can succeed later without operator action.
- OPTIONAL members: `detail`, `instance`, `producer_id`, `record_id`, and, on a conflict, both digests.
- Error bodies MUST NOT contain tokens, record content, signatures, or information about another domain.
- Collectors MUST NOT define new codes within `v1`.

| Status | Codes |
|---|---|
| 401 | `UNAUTHENTICATED` |
| 403 | `INSUFFICIENT_SCOPE`, `EVIDENCE_DOMAIN_NOT_BOUND`, `SUBMITTER_NOT_AUTHORIZED`, `RECEIPT_ACCESS_DENIED` |
| 404 | `RECEIPT_NOT_FOUND` |
| 409 | `RECORD_ID_CONFLICT` |
| 413 | `REQUEST_TOO_LARGE`, `RECORD_TOO_LARGE` |
| 415 | `UNSUPPORTED_MEDIA_TYPE` |
| 400 (request) | `MALFORMED_JSON`, `BATCH_NOT_ARRAY`, `BATCH_EMPTY`, `BATCH_TOO_MANY_RECORDS`, `BATCH_MIXED_PRODUCERS` |
| 400 (record) | `SCHEMA_INVALID`, `UNSUPPORTED_PROFILE`, `MISSING_EXECUTION_CONTEXT`, `PRODUCER_IDENTITY_MISMATCH`, `CHAIN_NOT_REGISTERED` |
| 400 (key or signature) | `KEY_UNKNOWN`, `KEY_NOT_VALID`, `EVENT_KIND_NOT_AUTHORIZED`, `SIGNATURE_MALFORMED`, `UNSUPPORTED_ALGORITHM`, `SIGNATURE_INVALID` |
| 429 | `RATE_LIMITED` |
| 500 | `INTERNAL_ERROR` |
| 503 | `COLLECTOR_UNAVAILABLE`, `COLLECTOR_INTEGRITY_HOLD` |

Only the codes with status 404, 429, 500, and 503 are retryable. The statuses are normative. A Collector MAY report `KEY_NOT_VALID` and `EVENT_KIND_NOT_AUTHORIZED` as `KEY_UNKNOWN`.

**Client retry rules.**

- A client MUST NOT resubmit a non-retryable result unchanged until an operator has acted.
- It MUST retry retryable results, timeouts, and connection failures with the same bytes, using exponential backoff with jitter, and MUST honor `Retry-After`. RECOMMENDED values are a 1 s initial delay, a factor of 2, and a 5-minute cap.
- It SHOULD keep unacknowledged records in durable storage.
- It MUST NOT change a record and resubmit it under the same `record_id`.

## 13. Discovery

The metadata document is served at `/.well-known/govops-trace-configuration` over HTTPS, without authentication.

- It MUST contain no per-tenant, per-client, or secret data.
- Clients SHOULD cache it for its `max-age`, or one hour if none is given.
- Clients MUST re-fetch it after repeated profile errors or limit errors, and MUST ignore members they don't recognize.

| Member | Requirement |
|---|---|
| `issuer` | REQUIRED. The Collector's HTTPS identifier and the token audience. It MUST equal the origin, plus any prefix, from which the document was fetched. |
| `api_versions_supported`, `trace_ingestion_endpoint`, `trace_profiles`, `ingestion_scope`, `max_record_bytes`, `producer_chain_registration_modes_supported`, `idempotency_retention_seconds` | REQUIRED |
| `authorization_servers` | REQUIRED. Each entry has `issuer` and `token_format` (`jwt` or `introspection`), and optionally `client_id_claim` and `scope_claim`. |
| `trace_bulk_ingestion_endpoint`, `max_batch_bytes`, `max_batch_records` | REQUIRED if bulk is offered |
| `trace_receipt_endpoint`, `receipt_scope` | REQUIRED if lookup is offered. The receipt scope MUST differ from the ingestion scope. |
| `max_nesting_depth`, `execution_correlation_required` | RECOMMENDED |
| `sender_constrained_tokens_supported`, `scopes_supported`, `bulk_mixed_producers_supported`, `synchronous_integrity_flags`, `trace_profiles_replay_only`, `acceptance_durability`, `content_encodings_supported` | OPTIONAL |

Each `trace_profiles` entry has:

- `profile`;
- `signature_algorithms_supported`, `canonicalization`, and `content_digest_algorithm`, which are REQUIRED. For the v1 profile these are `Ed25519`, `RFC8785`, and `sha256`;
- `event_kinds_supported`, which is RECOMMENDED.

A Collector MUST list only values it enforces, and MUST verify each record against the entry for that record's profile only.

## 14. Intermediaries

An intermediary receives signed records and submits them later. Examples are an HTTP gateway, an OpenTelemetry Collector, and a Kafka consumer. It is a courier with no authority to alter, vouch for, or complete a record.

**A forwarder MUST:**

1. Authenticate with its own credentials, using a separate credential and durable queue for each evidence domain.
2. Deliver records whose canonical form is identical to the signed one. It adds, removes, normalizes, and re-signs nothing. Sending the original bytes is RECOMMENDED.
3. Take no evidence fields from transport metadata.
4. Submit only for producers it is permitted to forward for.
5. Never drop or repair records.
6. Report acceptance upstream only when it holds a receipt. It MAY acknowledge custody earlier, once the record is durably stored, but only in a form that can't be mistaken for acceptance. For example, an OTLP `Export` success means only that the record was received.
7. Keep records across restarts until each is accepted or terminally rejected, and deliver every record at least once.
8. Send terminal rejections to an operator or a dead-letter destination.
9. Not commit a broker position for a record before its outcome is known.
10. Follow §12 and the published limits.
11. Never log tokens.

A forwarder SHOULD hold records for less than `idempotency_retention_seconds`, and SHOULD keep the receipts it receives.

**A Collector MUST** treat forwarded records like direct submissions. It binds the domain to the forwarder's identity, and stores the records unchanged without recording the forwarder as the producer.

**Reconciliation.** A producer behind an intermediary keeps the identity, digest, and first submission time of each record, then uses receipt lookup:

| Lookup result | Meaning |
|---|---|
| `200`, matching digest | Accepted |
| `200`, different digest | Raise an alert |
| `404` within retention | Retry later. Resubmit if the pipeline lost the record. |
| `404` after retention | Inconclusive |
| `401` or `403` | An access problem, not a verdict on the record |

## 15. Security and privacy considerations

**Threat model.** This specification considers network attackers, clients exceeding their permissions, compromised producers and intermediaries, and malicious tenants. The operator is trusted. This API does not protect against an operator that rewrites its own storage.

**Identity, time, and verification.**

- Bind every permission to `(issuer, client_id)`, and select validation keys only by configured `iss`.
- `signed_at` MUST NOT be used for replay decisions, key validity, or receipt order. The Collector's clock is a security input: keep it synchronized and alert on large corrections.
- Use reviewed, constant-time cryptographic implementations, and reject duplicate members so that one signed value cannot have two meanings.
- A valid signature does not prove truth, completeness, or independent observation. Evidence MUST NOT be presented as more than its record kind establishes.

**Exhaustion and oracles.**

- Apply limits before cryptographic work, and return `429` rather than queuing without bound.
- Receipt lookup can reveal whether a record exists. Protect it with its own scope and permission, answer the same way whether or not a receipt exists, and rate-limit it.

**Compromised intermediaries.** An intermediary can drop, delay, duplicate, or reorder records, but cannot forge them. Altered records fail verification, idempotency absorbs duplicates, and dropped records show up as coverage gaps. Collectors SHOULD limit each forwarder credential to one domain.

**Privacy.**

- Records describe who did what and when.
- Records MUST NOT contain bearer tokens or other credentials.
- Producers SHOULD minimize personal data in records, because an accepted record cannot be edited. Erasure therefore means deleting whole records under a documented retention policy.
- A Collector MUST isolate evidence by domain, and MUST protect it with access control and encryption at rest.
- Responses MUST NOT expose evidence beyond the receipt.
- Metadata MUST NOT reveal tenants, clients, producers, or keys.
- Errors, logs, and metrics MUST NOT contain record content or tokens.

## 16. Conformance, IANA, and references

**Conformance.** There are four conformance classes:

- Collector: the single-record endpoint and metadata.
- Collector-Bulk: a Collector that also offers bulk submission.
- Producer.
- Forwarder: includes §14.

A claim states the class, the API version, the profiles tested, the optional capabilities, and the admission modes. A Collector that advertises a limit or capability it does not enforce is not conforming. Tests of an optional capability apply only to implementations that advertise it. The requirement register, tests, fixtures, vectors, and reference model are in `conformance/`.

**IANA.** This document requests provisional registration of the well-known URI suffix `govops-trace-configuration` (RFC 8615), with the GovOps working group as change controller.

**Normative references:**

- RFC 2119 and RFC 8174 (requirement keywords)
- RFC 3339 (timestamps)
- RFC 6749 and RFC 6750 (OAuth 2.0, bearer tokens)
- RFC 8259 (JSON)
- RFC 8414 (authorization server metadata)
- RFC 8446 (TLS 1.3)
- RFC 8615 (well-known URIs)
- RFC 9068 (JWT access tokens)
- RFC 9110 (HTTP)
- RFC 9457 (Problem Details)
- RFC 9562 (UUIDs)
- The TRACE record profile `tag:govops.owasp.org,2026:trace-v1`

**Informative references:**

- RFC 4648, RFC 8032, and RFC 8785 (used by the v1 profile)
- RFC 6570 (URI templates)
- RFC 7662 (introspection)
- RFC 8705 (mutual TLS)
- RFC 9449 (DPoP)
- OTLP
- OpenAPI 3.1

## Appendix A. Omitted from this version

These parts of the full draft are omitted here:

- requirement identifiers;
- the conformance method;
- examples;
- the OpenAPI definition;
- test vectors;
- the OTLP and Kafka bindings;
- rationale.

None of the omitted material changes normative behavior.
