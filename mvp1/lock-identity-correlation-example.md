# Lock identity and action correlation: an end-to-end example

## Purpose and status

This example explains a proposed extension to Lock's TRACE model: retain the existing execution identifier semantics while adding explicit relationships between human identity, authentication, delegated work, capability decisions, concrete operations, and observed results.

It is a design illustration, not a description of an already implemented end-to-end flow. `AUTHORIZATION_DECISION`, `CAPABILITY_INVOKED`, and `RUNTIME_EFFECT` exist in the TRACE MVP. Authentication, task-initiation, credential-lineage, operation-detail, and cross-execution correlation behavior described below requires additional implementation and a defined record profile. Proposed fields and relationships are illustrative, not an existing wire contract.

## Scenario

Aleks signs in with a passkey and asks an agent to enable versioning on the S3 bucket `reports-prod`. His searchable email alias is `contractor@company.com`.

The investigation question is:

> Did contractor@company.com update this S3 bucket in the last 30 days?

A useful answer must distinguish an action performed directly by the person from an action performed by an agent on that person's behalf. It should also explain the evidence connecting the person to the operation.

## 1. Keep authentication and task execution separate

The example uses two execution correlation pairs:

```text
L = (execution_authority=https://id.company.com, trace_execution_id=login-123)
T = (execution_authority=agent-gateway, trace_execution_id=task-789)
```

`L` identifies one authentication workflow. `T` identifies one agent task. A subsequent task receives a different execution ID even if it uses the same authenticated session.

The execution initiator allocates the pair and propagates it to participating producers. Lock uses the signed pair to group records; it does not infer an execution ID by looking for similar records.

`execution_authority` scopes the execution identifier. It does not identify every producer signing records in that execution. For example, both the FIDO service and the OP may produce records carrying `L`.

All identities, relationships, and indexes in this example remain scoped to an evidence domain. The execution lookup key is therefore `(evidence_domain_id, execution_authority, trace_execution_id)`.

| Record | Meaning | Execution pair | Support status |
|---|---|---|---|
| F1 | FIDO service reports successful passkey authentication | L | Proposed extension |
| A1 | OpenID Provider (OP) records successful authentication of Aleks | L | Proposed extension |
| T1 | OP records token issuance based on that authentication | L | Proposed extension |
| S1 | Gateway records the user's task request and assignment to agent-17 | T | Proposed extension |
| B1 | Credential broker records the AWS session made available to the agent for the task | T | Proposed extension |
| D1 | Policy decision point (PDP) records an authorization decision | T | Existing AUTHORIZATION_DECISION kind |
| I1 | Policy enforcement point (PEP) records the capability invocation | T | Existing CAPABILITY_INVOKED kind |
| O1 | Signed operation details identify the concrete bucket and AWS request | T | Proposed extension |
| E1 | Observer records the result associated with the invocation | T | Existing RUNTIME_EFFECT kind; external correlation requires integration |

The pair requirement alone does not make F1, A1, or T1 acceptable to today's MVP: its event-kind catalog must also be extended.

## 2. Build explicit evidence relationships

The intended evidence path is:

```text
F1: Passkey authentication succeeded
 |
 v
A1: OP authenticated Aleks
 |
 v
T1: OP issued a token
 |
 | Gateway validated the referenced token
 v
S1: Aleks initiated task-789; agent-17 is the executor
 |
 +--------------------> B1: AWS session associated with the task
 |
 v
D1: AUTHORIZATION_DECISION
 |
 | authorized
 v
I1: CAPABILITY_INVOKED <--- AWS session from B1 was used
 |
 +--------------------> O1: Concrete request details
 |
 | produced_effect
 v
E1: RUNTIME_EFFECT <------ Correlated external observation
```

Arrows describe evidence relationships, not an assertion that all records arrive in this order. Proposed relationships need precise semantics in the record profile. `authorized` and `produced_effect` are existing MVP parent-relationship conventions.

Each reference must identify its target unambiguously. For record references, use the producer ID and record ID within the evidence domain, rather than an unqualified label such as `A1`.

| Relationship | Required basis |
|---|---|
| F1 to A1 | OP binds the FIDO result to the particular authentication workflow. |
| A1 to T1 | OP identifies the authentication on which token issuance was based. |
| T1 to S1 | Gateway identifies the token it validated, using an issuer-scoped token reference such as a jti or fingerprint. |
| S1 to B1 | Credential broker records the relationship between task, acting workload, and issued AWS session, including any relevant delegation context. |
| S1 to D1 | PDP receives the task context and relevant principal context. |
| D1 to I1 | PEP identifies the particular decision applied to this invocation. |
| I1 to O1 | Signed operation details identify the particular invocation they describe. |
| I1/O1/B1 to E1 | Observer or correlation service links the external observation to the request and AWS session using available identifiers. |

Token validity establishes an authentication or credential fact; it does not by itself establish authorization for the task or the S3 operation. Likewise, recording a human as an agent's sponsor does not prove that the human initiated or approved every action the agent takes.

## 3. Separate capability facts from concrete operation evidence

The following snippets show relevant fields only. They are not complete valid TRACE assertions.

### D1: Authorization decision

```text
execution: T
subject.workload_id: agent-17

decision:
    action: UpdateBucketConfiguration
    resource_type: S3Bucket
    outcome: ALLOW
```

The action and resource-type names are illustrative application vocabulary. They describe the capability being governed. The record also needs the policy and runtime context required by the existing AUTHORIZATION_DECISION schema.

An ALLOW decision for this capability is not proof that every bucket was authorized. If the policy evaluated a concrete resource, the evidence must bind the decision to the corresponding request and resource context.

### I1: Capability invocation

```text
execution: T
subject.workload_id: agent-17
parent_record: D1
relationship_type: authorized

invocation:
    action: UpdateBucketConfiguration
    resource_type: S3Bucket
    outcome: SUCCESS
```

The PEP records the invocation and its reported outcome. A separate observer can provide additional evidence about what happened in AWS.

### O1: Concrete operation details

```text
execution: T
invocation_ref: I1
operation_id: op-456

target: arn:aws:s3:::reports-prod
aws_api_action: PutBucketVersioning
request_parameters: versioning=Enabled
aws_session_ref: B1
aws_request_id: request-abc
```

O1 is a proposed signed operation-detail record, not an existing MVP event kind. A future profile could instead include these details in a defined signed context associated with I1.

The existing capability facts remain `(action, resource_type)`. The current MVP rejects `resource_id` inside a decision or invocation fact; this proposal does not require changing that rule.

### E1: Observed runtime effect

```text
execution: T
event_kind: RUNTIME_EFFECT
parent_record: I1
relationship_type: produced_effect

effect_status: confirmed
target_id: arn:aws:s3:::reports-prod
outcome: SUCCESS
result_digest: sha256:<digest-of-recorded-result>
```

An AWS observer integration must additionally preserve a reference to the source event and the basis for matching it to `request-abc` and the AWS session. If it cannot obtain a trustworthy execution pair, the current MVP cannot accept its record as an unattributed event. A trusted integration must establish the binding, or a later profile must explicitly support missing context and subsequent correlation.

The result digest identifies the recorded result. It does not automatically prove the external effect, establish causality, or bind the result to a request. Those claims depend on the observer, source evidence, and explicit relationships.

## 4. What Lock would derive and index

Lock would retain immutable signed assertions and maintain derived relationships and search indexes separately. Each derived relationship should identify its supporting evidence and correlation method. Ambiguous or missing relationships should remain visible rather than being silently treated as established.

| Index or relationship | Investigation it supports |
|---|---|
| Stable person identity to task initiations | Which tasks did this person initiate? |
| Issuer-scoped session to authentication and tasks | What happened within this authenticated session? |
| Execution pair to records | What evidence belongs to this execution? |
| Concrete resource and event time to operations | What happened to this bucket during the requested period? |
| Operation to decision, invocation, credentials, and result | What was authorized, what was called, and what was observed? |

Email is a searchable alias, not the sole durable identity key. The person model needs a stable identity, such as an issuer-scoped subject, and explicit mappings where systems use different identifiers.

An event-time query must also distinguish when an operation occurred from when Lock received its evidence. Late-arriving records should not be mistaken for newly performed operations.

## 5. What the resulting answer can establish

With the proposed producers, relationships, and indexes in place, Lock could return:

> A successful PutBucketVersioning operation was observed against reports-prod during the requested period. Agent-17 performed it as part of a task initiated by this user. The task is linked to an OP authentication supported by a passkey event. The associated authorization decision, invocation, AWS session, and result evidence are available.

This establishes a traceable evidence path:

```text
Person
 -> Passkey authentication
 -> OP authentication
 -> Token issuance
 -> Task initiation
 -> Agent and AWS session
 -> Capability authorization
 -> Concrete invocation
 -> Observed result
```

It does not establish that Aleks personally approved this exact bucket change. That stronger claim requires a separate approval or confirmation record bound to the particular operation.

Nor does one complete evidence path establish complete visibility over 30 days. A confident negative answer requires evidence that the relevant sources and operation categories were covered throughout the period. Otherwise, the correct conclusion is that no matching evidence was found.

## 6. Current MVP versus the proposed extension

The MVP supplies useful foundations: signed evidence, producer verification, execution grouping, token references, parent references, and the decision/invocation/runtime-effect event kinds.

It does not yet supply this complete identity-to-action graph. Additional event kinds, identity and credential bindings, external-source integration, relationship validation, search indexes, and cross-execution retrieval are needed.

Implementing the GovOps TRACE Collector API alone does not add those features: that specification explicitly leaves correlation, graph, analytics, and retrieval APIs outside its scope.

## References

- [TRACE MVP design](mvp/Lock-Server-TRACE-MVP-Design.md)
- [Current TRACE documentation](docs/trace.md)
- [GovOps TRACE Collector API](govops-trace-collector-api.md)
- [TrailTool: CloudTrail for AI Agents](https://engseclabs.com/blog/cloudtrail-for-ai-agents/)
- [TrailTool 1.0: Identity-First Sessions for CloudTrail](https://engseclabs.com/blog/trailtool-1-0-identity-first-sessions/)
