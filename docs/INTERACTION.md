# A common calling interface

The following pseudocode illustrates a proposed host interface. It is not a runnable SPEC-5 hook. The host supplies the authenticated context, deadline and request identifier.

```python
product_id = order["product"]["@id"]
product = load(product_id)
answer = invoke(product_id, "checkAvailability", {"quantity": 10})
```

| Call | Successful result | Boundary |
| --- | --- | --- |
| `load` | A readable representation at the time of the request | No private policy, executable code or live reference to storage |
| `invoke` | The method’s permitted result | The authoritative server executes the method under its own rules |

The two calls can observe different revisions. A method that needs current stock must read it at the authority. Checking availability never reserves units.

## Failure is part of the interface

An unknown route, an inaccessible target and an unavailable peer each require an explicit outcome. A disclosure rule can hide the distinction between absent and forbidden. A timeout after dispatch can leave execution uncertain. Never present these outcomes as zero stock or a successful reservation.

Do not automatically replay an invocation after a lost reply. A request identifier helps correlate logs. It alone provides no duplicate protection. Before introducing mutations, define an operation identity, a durable outcome lookup and a reconciliation procedure.
