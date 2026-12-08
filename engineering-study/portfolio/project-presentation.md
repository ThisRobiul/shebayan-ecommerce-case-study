# Architecture presentation

1. Introduce single-store retailers and fulfilment staff and the workflow issue. The checkout quote can become stale while a shopper is paying or another shopper buys the last variant.
2. Show the workflow: Shopper selects a variant → Server rechecks coupon and stock → Commit order and reserve or decrement stock per channel → Fulfil, cancel or reconcile by state.
3. Walk through [the component boundary](../docs/system-architecture.md) and [the data model](../docs/database-design.md).
4. Discuss the main trade-off. Reserving for a fixed TTL improves checkout fairness but can temporarily hide stock. Use a release worker and mark cancellation and refund as distinct states.
5. Demonstrate a failure scenario: Customer checkout replays after timeout.
6. Close with the current status and [roadmap](../docs/roadmap.md).
