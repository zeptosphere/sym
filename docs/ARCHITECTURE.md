# Where Sym meets an object server

**Proposed boundary** · An application or hook asks the local object service to perform an operation on an ID. The service checks local authority first. A local copy alone does not establish authority. For a remote target, Sym carries the request to the responsible peer.

```mermaid
sequenceDiagram
    participant A as Order A
    participant M as Server A
    participant S as Sym A
    participant T as Sym B
    participant B as Server B
    A->>M: Ask product B about 10 units
    M->>S: Resolve B and forward with caller context
    S->>T: Authenticated request with deadline
    T->>B: Verified context and operation
    B->>B: Check authority and permission
    alt Permitted
        B->>B: Run product method locally
        B-->>T: Permitted answer
    else Refused
        B-->>T: Disclosure-safe refusal
    end
    T-->>S: Correlated outcome
    S-->>M: Result or failure
    M-->>A: Return outcome
```

| Component | Responsibility |
| --- | --- |
| Object server | Identity lookup, policy, validation, execution, persistence and response projection |
| Sym | Peer selection, transport, verification of peer context, correlation and deadlines |
| Calling behaviour | Business interpretation, including what to do when no answer is available |

The receiving server uses its ordinary authorisation path. Sym has no direct storage interface. Only the result permitted by the supplier crosses back. The originating server must also restrict which destinations and methods the calling object can reach.

Keep standalone operation available with Sym disabled. Start with an in-process adapter and two independent stores. Consider a separate process only after measuring the operational cost and identifying a need for separate isolation or deployment.
