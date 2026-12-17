# Identity and authority

An identifier answers “which product?” Authority answers “who may speak for it now?” An endpoint answers “where can I reach that authority?” A hostname change can affect only the last answer.

```json
{
  "@id": "urn:example:order:123",
  "product": {"@id": "urn:example:product:456"}
}
```

The example values are fixture identifiers. The order stores neither a host nor a credential. Both servers agree on these IDs before the experiment. Keep local slugs and display names out of the peer lookup.

For the first trial, assign one authority per ID by configuration. Reject conflicting assignments before starting. An unreachable authority still owns its object.

## Later transfer experiment

Move the product from B to C while A retains its original reference. Require evidence that C may accept responsibility and B has stopped accepting writes. Test a stale client and an interrupted handover. Record what happens if B disappears before completing the handover. Recovery authority, proof format and dispute handling remain open. No peer can take over solely because B timed out.
