# Experiment 01 · Can an order keep the same reference?

**Planned · No execution results yet**

## Fixture

Use two isolated servers, A and B, each with a separate store. Configure the [authority map](RESOLUTION.md) and [trial principals](TRUST.md). Use the [order fixture](IDENTITY.md) and the [same caller code](INTERACTION.md) in both runs.

Give the product the public name “Brass hinge” and a private stock of 12. Its read-only method accepts a positive integer and returns only whether the requested quantity is available. Count executions on the host. Return no stock count.

## Procedure

1. Run with both objects on A. Record the buyer’s projected read and answers for quantities 10 and 13.
2. Reset to an isolated second fixture. Put only the order on A and the product on B. Update the authority map. Compare the order and caller source byte for byte with the first run.
3. Repeat each successful and refused operation with the same effective principals. Inspect both execution logs. Compare business results independently of timing and correlation IDs.
4. Inject each failure below separately, resetting the fixture between trials.

| Case | Intervention | Required observation |
| --- | --- | --- |
| E01 | Load as buyer | Same ID and name, no private stock or policy. |
| E02 | Ask for 10 then 13 | True then false. One execution per request at the authority, no reservation. |
| E03 | Invoke as catalogue reader | Read still succeeds. Invocation refused with zero method executions. |
| E04 | Remove the route on A | Resolution fails. No peer request is sent. |
| E05 | Stop B with the route intact | Bounded failure. No answer about stock. |
| E06 | Drop the reply after B executes | Caller sees an uncertain outcome. B records one execution and A makes no automatic retry. |
| E07 | Resend an expired request or use an unknown peer | Refusal before execution. No protected data in the response. |
| E08 | Disable Sym and repeat the local run | Local operations still work independently. |

## Record the result

For each case record build IDs, map revision, principal, deadline, request ID, visible result, execution count by server, elapsed time and verdict. Retain sanitised evidence of failures. Any required change to the order or its behaviour fails the transparency test.

Passing this trial would establish fixed-peer read and invocation behaviour for these fixtures. It would leave discovery, transfer, subscriptions, remote writes and recovery open.
