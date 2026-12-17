# Who is asking?

A supplier may trust a customer’s server to deliver a request while refusing the customer’s order permission to perform it. The receiving server makes that decision.

For the trial, enrol two known peers and configure a test identity mapping at B. Use an authenticated channel. Bind the originating peer, acting principal, calling object, target, operation, parameters, expiry and request identifier to the verified request. A caller-supplied actor string alone proves nothing. Reject expired, replayed or unmapped requests before executing behaviour.

| Trial principal | Read product name | Check availability | Read stock or change policy |
| --- | --- | --- | --- |
| Buyer | Allow | Allow | Deny |
| Catalogue reader | Allow | Deny | Deny |
| Unknown peer | Deny | Deny | Deny |

Use separate fixture credentials. Never forward a local administrator key. Keep private policy and stock out of returned data, errors and shared logs. Record correlation IDs, decisions, timings and execution counts at each end. Verify that a refused request has no execution record.

The trial uses a read-only method with a restricted execution context. Code isolation, onward delegation, key rotation and revocation across unrelated organisations require further design.
