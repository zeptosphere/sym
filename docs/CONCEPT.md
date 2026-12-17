# One order, two object spaces

A customer keeps an order in space A. A supplier keeps a product in space B. The order stores a reference to the product. The supplier can answer a question about availability while keeping stock levels and allocation rules private.

The first useful test is to run the same order behaviour twice. Place the product beside the order for the first run. Place it in the supplier’s space for the second. Keep the order, reference and caller code identical. Compare the public facts and the supplier’s answer.

A successful lookup gives the customer no right to change the product. A positive availability answer gives no reservation. A failed connection tells the customer nothing about stock.

The longer-term question is whether relationships can survive a change of authority. That requires an independent test of transfer, revocation and stale references. [Experiment 01](EXPERIMENTS.md) assumes two fixed authorities.
