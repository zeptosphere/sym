# Resolving a reference

Use an operator-managed map for the first experiment. These labels identify peers in local configuration. Network endpoints and credentials remain outside object data.

| ID | Local run | Distributed run |
| --- | --- | --- |
| `urn:example:order:123` | A | A |
| `urn:example:product:456` | A | B |

1. Check the exact ID against the authority map. Refuse an ambiguous mapping.
2. If local, dispatch through the ordinary object service.
3. If remote, look up the configured peer and send one bounded request. Never use an arbitrary URL supplied by an object.
4. The destination verifies that it owns the ID. It may decline a stale route. No forwarding chain is allowed in this trial.
5. Distinguish an unknown authority from a known but unreachable peer in operator evidence. Apply the disclosure policy to the caller’s result.

Later work can compare an agreed resolver with peer discovery. Before accepting cached changes, define who may announce them, how freshness is proved, how conflicting announcements are handled and when stale entries expire.
