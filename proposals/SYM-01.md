# SYM-01 — Distributed entity operations
**Zeptosphere · Morpheus companion specification**  
Revision 0.1 · 18 December 2026 · Experimental implementation candidate  
Audience: Hermes, implementing and testing the first two-server experiment.

## 1. Purpose

SYM extends an entity space beyond a single hosting server. An entity's identity and relationships remain independent of where its object is hosted. Morpheus resolves the target of an entity operation and either executes locally or forwards the operation through SYM to the authoritative server.

The first experiment shall demonstrate that an application and an entity hook can operate against the same target identity without changing their code or stored relationship when the target is hosted on another configured server.

This is a companion specification, not a replacement for the existing Morpheus server contract. Requirements expressed with MUST or MUST NOT are normative for the SYM-01 profile. SHOULD indicates a recommendation. Proposed interface names in §5 and §6 are normative for this experiment except where an implementation mapping is explicitly allowed.

## 2. Baseline and scope

Before coding, Hermes MUST inspect its actual Morpheus checkout, identify the commit, read the current SPEC, errata, architecture, design and tests, and record applicable differences.

The public repository (zeptosphere/morpheus, main, inspected 18 December 2026) currently documents SPEC-5 in docs/SPEC.md, not SPEC-6. In particular:
- The current canonical object identifier is the string `@id`. Read resolution distinguishes colon-containing IDs/aliases from slugs. Do not silently replace this with a new UUID-only model.
- The documented API supports GET, PUT, DELETE and POST to invoke a hook. PATCH is not in the public SPEC-5 route table.
- Existing Python hook load/save/delete helpers are low-level storage primitives and differ from ordinary HTTP operations; JavaScript hooks return results without those helpers. Raw storage access is not equivalent to a governed entity operation.
- Erratum E01 records preservation of omitted private state in PUT; it does not establish a right to change private state.

SPEC-6 may be ahead of the public repository. Where the local SPEC-6 defines PATCH, private-state governance or security behaviour, use its agreed semantics. If PATCH is absent, implement its agreed local contract and conformance tests as a separate prerequisite; do not invent a patch dialect or emulate a PATCH with a remote read-modify-PUT. GET and hook exchange may be tested before that prerequisite, but SYM-01 is incomplete until PATCH also passes.

### 2.1 In scope

- Two independently running Morpheus servers, Alpha and Beta.
- Stable server identities; configured peer endpoints and credentials.
- Persistent, operator-maintained routing records for known remote entities.
- One governed operation pipeline for target resolution, local execution and remote exchange.
- GET (public object projection), PATCH (existing object, governed partial update) and explicit hook invocation.
- A minimal hook-side interface that uses the same pipeline.
- Authenticated peer requests, receiver-side authorization, bounded network calls, errors and trace correlation.
- Local regression tests and two-server integration tests.

### 2.2 Explicitly out of scope

Automatic federation/discovery, global registries, broadcasts, entity relocation or authority transfer protocol, distributed transactions, replication, remote create/delete/PUT, remote collection/search/slug resolution, distributed publish/subscribe, remote linked-hook code loading, media/history/render federation, offline delivery, automatic retries, request-signing PKI, certificate lifecycle, and a production-grade delegated authority scheme.

SYM-01 is for controlled test deployments only. It is not approval to expose the current trusted-hook runtime to untrusted users or peers.

## 3. Identity, authority and routing

### 3.1 Entity identity

The canonical identifier remains the object's immutable `@id`. Newly generated SYM test entities MUST use globally unambiguous UUID-based URNs (e.g. `urn:uuid:11111111-1111-4111-8111-111111111111`). Existing valid identities MUST remain unchanged; only globally unambiguous exact IDs may be registered for remote resolution.

The entity's ID MUST NOT encode its server address or authority. Ordinary application relationships can remain strings containing the target ID. No new fields are required in existing entity representations.

### 3.2 Server identity

Each SYM-enabled instance MUST have a persistent UUID identifying the logical server, independent of host, port, process and endpoint. It MUST survive restart and be retained in recovery configuration. Two independent test servers MUST have distinct server IDs and distinct storage namespaces. Do not clone a live server identity into a second active server.

For SYM-01 there is exactly one configured authoritative server for each participating entity. Authority means responsibility for serving and governing the authoritative object, not ownership of the business data; object owners and ACL principals remain separate concepts.

### 3.3 Routing information

Keep routing information in server-managed metadata, separate from ordinary entity state. The logical model is:

```json
{
  "entityId": "urn:uuid:22222222-2222-4222-8222-222222222222",
  "authorityId": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb"
}
```

A peer directory maps the authority ID to a trusted endpoint and configured authentication material. For example (illustrative configuration shape; secret values must not be stored in this record):

```json
{
  "enabled": true,
  "serverId": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "peers": {
    "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb": {
      "endpoint": "http://127.0.0.1:5020",
      "credentialRef": "ALPHA_TO_BETA_SECRET"
    }
  },
  "routes": {
    "urn:uuid:22222222-2222-4222-8222-222222222222":
      "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb"
  }
}
```

Configuration names, storage choice and secret-loading mechanism are implementation details. Routing records MUST persist through restart; credentials MUST be loaded from protected configuration or environment. Operators MAY initially provision routes by configuration files. No public route-management API is needed.

An authority already knows the objects it hosts through its ordinary exact-ID lookup. A remote server needs only the mapping for entities it interacts with. When first exchanging an entity reference, its authority and endpoint can accompany the ID out of band:

```json
{
  "id": "urn:uuid:22222222-2222-4222-8222-222222222222",
  "authority": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
  "endpoint": "http://127.0.0.1:5020"
}
```

This is an illustrative locator bundle, not a required entity field or a trusted routing instruction. In this experiment an operator explicitly verifies and provisions it; untrusted object data and request fields MUST NOT cause peer registration or network access. No global entity registration service is introduced.

### 3.4 Resolution algorithm

For an operation against a reference:
1. Apply existing local reference rules appropriate to the operation. For an exact globally unambiguous ID, check the exact local store first.
2. If a local object exists, execute locally. If that ID is also explicitly registered as remote, fail closed with a routing conflict rather than selecting one copy.
3. Otherwise, for eligible exact IDs, check the remote route table. If a peer is configured, produce a remote resolution result. Never interpret a slug or alias as a remote URL.
4. Unknown reference: return the normal not-found result. Known route with missing/invalid peer configuration: resolution error; do not search the internet, broadcast or create a local placeholder.
5. The authoritative peer MUST resolve inbound SYM targets by exact local ID only. No recursive forwarding, redirects, alias fallback or implicit object creation.

Routing success is not authorization. Resolve and authorize separately. Do not use knowledge of a route to grant access. Local names/aliases retain their existing semantics; do not resolve an unauthorized local result by falling back to remote.

## 4. Unified entity operation pipeline

Use one logical dispatcher for client operations, hook-originated operations and inbound SYM operations. Reuse existing validation, ACL, execution and persistence services, not duplicate implementations in transport handlers.

```mermaid
flowchart TD
    C[Client API] --> P[Normalize operation and authenticate caller]
    H[Governed hook operation] --> P
    P --> R[Resolve target identity]
    R -->|Local| A[Local authorization]
    A --> E[Existing operation handler]
    R -->|Remote| S[Outbound peer policy and SYM transport]
    S --> I[Remote peer authentication]
    I --> L[Exact local target resolution]
    L --> B[Remote authorization]
    B --> F[Same local operation handler on peer]
    E --> O[Return result]
    F --> O
```

A normalized operation contains target ID, operation kind, arguments, authenticated execution context and correlation metadata. Authentication, identity binding, routing, authorization, execution and reporting MUST be separable stages. Neither the object model nor the caller should need to select a transport.

Example conceptual interface (language-neutral pseudocode):

```text
dispatch(operation, trusted_context):
    validate_operation(operation)
    target = resolve(operation.target, trusted_context)
    if target.is_local:
        authorize(trusted_context, operation, target)
        return execute_local(operation, target)
    if trusted_context.is_inbound_sym:
        return routing_error
    authorize_outbound(trusted_context, operation, target)
    return sym_exchange(target.authority, operation, trusted_context)
```

Only the hosting server decides whether the operation is authorized and how it changes its objects. The source server MUST also control which locally authenticated callers may use its peer credentials. It MUST NOT turn its ability to contact a peer into an unrestricted proxy.

Route decisions lie above physical storage. Raw load/save/delete remain local and are NOT implicitly converted into remote calls; that would alter their semantics and bypass governance. SYM-disabled deployments MUST preserve existing behaviour. Unsupported operations directed at a known remote ID MUST fail clearly, never accidentally create or modify a local copy. In particular check known remote IDs before PUT creation and prevent accidental dual hosting.

## 5. Client and hook interfaces

### 5.1 Existing client API

For a known exact target ID, support the existing GET /objects/{id}, PATCH /objects/{id} (SPEC-6 dependency) and POST /objects/{id}/hooks/{name} interfaces. No client-side peer address or SYM-specific header is necessary. A successful response MUST have the normal local operation's shape, status and projection. The authoritative server owns versioning, schema validation, private-state handling, lifecycle effects and persistence.

Ordinary GET only is federated in this profile. Requests for remote full/private views or other unsupported modes MUST be rejected without exposing private state. Clients can still use their existing local-only operations against local targets. No silent emulation of remote operations that are outside this profile.

### 5.2 Hook-originated operations

Provide an additive governed operation helper for trusted hooks. A suitable conceptual API is:

```text
entity.get(target_id)
entity.patch(target_id, patch_document)
entity.invoke(target_id, hook_name, params)
```

Implement the helper in at least one currently supported hook runtime first. Hermes MAY select language-appropriate names or a single dispatch helper, but MUST document the exact callable interface, parameters, return shape, error semantics and identity binding. A hook receives a trusted execution context from Morpheus, not an arbitrary ability to choose its own principal. Hooks MUST NOT carry peer credentials or specify endpoint URLs. Use one unchanged hook for local and remote trials.

For JavaScript, the current process/return model may require a separate host-mediated interface. Do not implement arbitrary networking or broaden sandbox permissions merely to add SYM. An initial Python integration is acceptable for the trusted development profile; no new universal hook language or Graphe implementation is required.

The new helper expresses an ordinary governed operation, unlike raw local storage helpers. No automatic rewriting of existing hooks is required. Failure is delivered as an explicit structured error or a documented exception, never represented as a successful null result.

## 6. Minimal SYM wire protocol

Use an authenticated JSON-over-HTTP peer interface. Recommended normative route for both test peers: POST /sym/v1/operations. This route is not an application-facing object API. Do not forward arbitrary HTTP paths, headers, methods, destinations or raw credentials.

Example invocation envelope:

```json
{
  "protocol": "sym/1",
  "requestId": "33333333-3333-4333-8333-333333333333",
  "traceId": "44444444-4444-4444-8444-444444444444",
  "from": "aaaaaaaa-aaaa-4aaa-8aaa-aaaaaaaaaaaa",
  "to": "bbbbbbbb-bbbb-4bbb-8bbb-bbbbbbbbbbbb",
  "target": "urn:uuid:22222222-2222-4222-8222-222222222222",
  "operation": "invoke",
  "args": {
    "hook": "receiveDelay",
    "params": {"minutes": 90}
  }
}
```

Operation vocabulary:

| Operation | args | Meaning |
|---|---|---|
| get | {} | Ordinary authorized GET public projection |
| patch | {"patch": DOCUMENT} | Apply the exact SPEC-6 PATCH body to an existing target |
| invoke | {"hook": NAME, "params": JSON} | Ordinary authorized explicit hook invocation |

IDs, protocol, destination, operation and argument shape MUST be validated. Reject unknown operations, unsupported options, malformed payloads and mismatched server identity. Validate UUID-based request and trace IDs. Request ID identifies one exchange; trace ID correlates the chain. For a fresh operation generate them server-side; nested governed calls inherit the trace ID and receive a new request ID. Request IDs are correlation metadata, not an idempotency guarantee.

Use a uniform response for accepted protocol messages:

```json
{
  "protocol": "sym/1",
  "requestId": "33333333-3333-4333-8333-333333333333",
  "status": 200,
  "body": {"status": "ok"}
}
```

The SYM HTTP response uses the same status as the contained operation status; body contains the ordinary result or structured error. Authentication and malformed-envelope errors may instead use the ordinary HTTP error body. The caller MUST validate the peer response, including status and matching request ID, before returning only the underlying operation result/status to the client or hook. Do not disclose internal traces or credentials in client errors.

The destination derives the caller identity from its authenticated peer credential mapping, not the envelope's from field. Envelope from/to are checked claims, not authentication. Caller delegation metadata may be added in future protocol versions.

## 7. Trust and governance

SYM-01 MUST use configured authentication for every peer call, including reads. Use a dedicated high-entropy secret per direction, bound at the receiver to exactly one peer ID and one restricted local principal; for example, Authorization: Bearer <peer-secret>. Never reuse an unrestricted administrator credential, a client's session cookie or a development master key. Peer credentials MUST NOT also authorize unrestricted ordinary HTTP API calls.

For the test, configure explicit source caller-to-peer-operation policy and destination principal permissions, scoped to approved target IDs/operations/hook names. Sender must enforce authenticated caller permission to use the mapping; receiver must independently authenticate the peer, validate envelope, check peer scope and apply its existing object ACL and operation-specific rules. For GET require appropriate read permission; PATCH and explicit invocation require appropriate write/execute permission. Invoke checks MUST occur before running code. A known peer is not automatically authorized on every object.

Phase 1 uses peer service-principal delegation, not end-to-end delegation of human or entity credentials. This means remote authorization is evaluated as the configured peer principal. For the relocation-equivalence test, configure equivalent rights for the respective local and remote principals. Do not claim that distinct per-user rights propagate transparently yet. Do not use an unverified X-Actor header or arbitrary claimed actor as proof of identity. Scheduled or lifecycle initiators need an explicitly configured restricted execution principal if they are permitted to dispatch remotely.

Only configured endpoints are allowed. Validate endpoints at startup, prohibit redirects, cap request/response sizes, enforce bounded connect/read/overall deadlines, and do not accept network destinations directly from entity content. Use HTTPS with certificate validation outside loopback-only test deployments. Store API keys and private data outside logs and results. The test on one machine may use HTTP bound to loopback. Existing Python/JS hook isolation limitations remain; use trusted fixtures only.

Future stages accommodated by the dispatcher:
- Mutual peer authentication, certificates, key rotation and trust policy.
- Signed requests, signed entity state and signed hook provenance.
- Verifiable caller delegation and authority transfer.
- Replay controls, durable idempotency, audit and policy checks.

Do not implement speculative cryptography in SYM-01. The stage boundaries should permit these mechanisms without modifying application references.

## 8. Failure and execution semantics

The transport is synchronous request/response. Success indicates the target reported success, not a distributed transaction. No automatic retries of remote operations in the experiment; a timed-out mutation or hook may have executed before the response was lost.

| Condition | Required result |
|---|---|
| Unknown exact target; no route | Existing 404 semantics |
| Known destination, target absent there | Remote 404; retain route; no local fallback |
| Local/remote authority conflict | 409 with routing-conflict code |
| Invalid/missing peer credential | 401 at peer |
| Authenticated but unauthorized | 403 at enforcing server |
| Unsupported operation / malformed envelope | 400 (or 405 for unsupported operation), no side effect |
| Known route but peer missing/unavailable | 503 with routing/unavailable code |
| Peer timeout | 504 with timeout code; effect status unknown for mutation/invoke |
| Malformed/unmatched peer response | 502 with protocol-error code; effect status unknown for mutation/invoke |
| Ordinary application error at peer | Preserve operation status and safe body |

Use an additive machine-readable error code (e.g. SYM_TIMEOUT, SYM_UNAVAILABLE, SYM_PROTOCOL_ERROR, SYM_ROUTE_CONFLICT, SYM_UNSUPPORTED) for SYM-layer errors, retaining existing msg convention. Distinguish a known transport failure before send from a possibly executed operation only when the transport can establish that distinction; otherwise report unknown outcome. Never fall back to another authority on failure. The peer must reject inbound forwarding. Nested hook-originated operations MUST have a bounded execution depth and deadline; prevent reentrant cross-server cycles from hanging or recursing indefinitely. Carry and validate bounded internal chain metadata if needed, or reject nested remote calls in this profile. Document which profile is implemented; the first experiment needs only one cross-server hop from the originating hook.

Keep structured diagnostic logs with trace ID, request ID, source/target server IDs, target ID, operation, routing decision, result status and duration. Do not log request payloads, private content or credentials. Trace output is evidence of the path, not proof of exactly-once execution. No cross-server rollback.

## 9. Two-server experiment

### 9.1 Fixture

Use two disposable instances, separate data paths, distinct IDs, separate secrets and ports (e.g. 5010 and 5020). Use UUID URNs for the three test objects.

- Shipment S: hosted on Alpha. Contains a plain string relationship `packaging` to P.
- Packaging P: hosted on Alpha in local trial, Beta in remote trial.
- Handling request H: optionally pre-provisioned on P's host; alternatively let P's state record a handling request.

Illustrative application data (retain existing Morpheus envelope/metadata and put approved hook definitions under the established private convention):

```json
{
  "@id": "urn:uuid:11111111-1111-4111-8111-111111111111",
  "@type": "Shipment",
  "@context": "urn:example:sym:1",
  "packaging": "urn:uuid:22222222-2222-4222-8222-222222222222"
}
```

P has thresholdMinutes=60, lastDelayMinutes=0, handlingRequested=false.
P's receiveDelay hook evaluates the delay and persists lastDelayMinutes and whether handling is requested. In each trial run:
1. The client reads P using P's ID through Alpha.
2. The client PATCHes an agreed public field on P through Alpha; verify private hooks, identity and unrelated data survive and version rules match.
3. The client invokes S's flightDelay hook with a delay below threshold (e.g. 30 min). S calls its governed helper to invoke P.receiveDelay.
4. Verify P's state shows lastDelayMinutes=30, handlingRequested=false.
5. Invoke again with delay 90; verify P shows lastDelayMinutes=90 and handlingRequested=true.
6. Verify through direct reads on the authoritative host and via Alpha. Verify P executes on that host only.

Shipment's hook should contain the equivalent of `entity.invoke(obj.packaging, "receiveDelay", params)` in the selected runtime. The application and hook definitions and their entity IDs MUST be identical across trials.

### 9.2 Local versus remote placement

Prepare two independent clean fixture runs, not a live migration. In trial L, S and P are local to Alpha. In trial R, S resides on Alpha, P on Beta, and the route for P is provisioned in Alpha. P must not exist in Alpha's store in trial R. Keep states, access rights and initial versions equivalent. If using a single environment, stop and reset both disposable stores between runs. This simulates the change of placement without claiming implementation of mobility.

The client base URL remains Alpha in both trials. Compare normalized operation responses and final object state (ignore generated timestamps and diagnostic metadata). Confirm logs show local resolution in L and SYM exchange in R. Beta must be able to handle an equivalent direct authorized request. Stop all application UIs and run the shipment hook via the server API to confirm that the process does not depend on them.

## 10. Acceptance tests

All tests MUST use disposable environments, never an existing production object space. Add automated tests wherever feasible and report reproducible commands.

| ID | Test | Required observation |
|---|---|---|
| T01 | SYM disabled | Existing local suite passes; no SYM dependency |
| T02 | Restart Alpha | Same server ID and routing records retained |
| T03 | Local GET/PATCH/invoke | Ordinary local contract preserved |
| T04 | Remote GET | Same public representation, no remote private fields |
| T05 | Remote PATCH | Update only at authority; identity and private/unrelated fields preserved as required; matching local semantics |
| T06 | Remote invoke | Hook executes once at correct host on a successful single call; result and state verified |
| T07 | Local and remote shipment trials | Same unchanged client/hook/relationship; both thresholds and handling request outcomes match |
| T08 | Unknown ID, missing remote object | Correct 404; no local shadow object or route auto-learn |
| T09 | Peer stopped / timeout | Bounded 503/504; no automatic retry; ambiguous mutation reported honestly |
| T10 | Invalid credential / wrong peer or recipient ID | Rejected before execution |
| T11 | Restricted target and operation | Sender and receiver independently reject unauthorized read/write/invoke; no state change |
| T12 | Arbitrary caller actor / endpoint supplied | Cannot spoof authority or induce network access |
| T13 | Duplicate local and remote route; remote PUT | Conflict / unsupported result; no dual hosting |
| T14 | Invalid op / malformed response / nested forwarding | Safe error; no unbounded recursion, no silent fallback |
| T15 | Trace | Correlate source and destination exchanges without payload or secret leakage |

A passing success-path test does not establish delivery guarantees, authority transfer, per-user delegation or production security.

## 11. Implementation sequence and deliverables

1. Read the actual baseline and report differences from §2; record baseline test results before changes. Identify PATCH dependency and resolve with Henk if the local contract is absent or ambiguous.
2. Introduce persistent server identity, validated peer configuration and routing metadata, disabled by default.
3. Refactor targeted operations into a common dispatcher while maintaining current local contracts. Run regression tests before adding networking.
4. Implement the authenticated SYM endpoint and outbound transport; add peer authorization, bounded resources, trace/error handling.
5. Implement GET, then PATCH, then explicit remote hook invocation using the existing local handlers. Add the governed hook helper and preserve raw storage helper semantics.
6. Build a repeatable two-server fixture or runner, execute the acceptance matrix, and record decisions and test results.
7. Update experimental design documentation, deployment instructions, and tests. Do not silently amend the stable SPEC or represent the experimental profile as stable. Apply the repository's existing change-register procedure for any base contract changes.

Deliver a code branch or reviewable patch, tests, sample configurations without secrets, a repeatable experiment script, documented hook API, and a concise report listing baseline, implementation decisions, all deviations, test outcomes, and remaining questions. Keep this document with the experimental work; Hermes should map internal function names to the existing codebase, not restructure unrelated components.

Stop and ask for clarification if implementation requires a new entity representation, a new PATCH contract, weakened access controls, or a breaking change to an existing operation.

## 12. Next questions (not part of SYM-01)

- SYM-02 candidate: authenticated locator exchange and resolution lifecycle, including stale authority and recovery.
- Safe authority transfer and entity mobility: identity/history/private state preserved, old authority relinquishes writes, no split authority.
- Trust: certificate verification, verifiable delegation, signed operations, signed objects/hooks and key rotation.
- Distributed execution: timeout ambiguity, durable idempotency, notifications, retries, ordering, partial completion and reconciliation.

The first milestone is not a globally federated world. It is demonstrating that placement is a server concern rather than an application or entity concern, while retaining the ability of each server to govern the entities entrusted to it.
