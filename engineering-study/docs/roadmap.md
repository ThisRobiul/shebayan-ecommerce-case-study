# Roadmap · E-Commerce Platform

## Milestones

| Phase | Work | Exit condition |
| --- | --- | --- |
| Discovery | Confirm roles, exception boundaries and the current handoff | Walk through shopper selects a variant → server rechecks coupon and stock → commit order and reserve or decrement stock per channel → fulfil, cancel or reconcile by state with representative operators |
| Design | Prototype checkout and order timeline | Review on small and large screens with keyboard-only navigation |
| MVP | Search and filters; Variant catalog; Checkout and coupon validation | Primary acceptance criteria pass with synthetic records |
| Release readiness | Replay, concurrent writes, permissions and backup restore | Confirm the source-of-truth record after each exception |
| Expansion | Shipping states; Return and refund | Approve scope and integration ownership before implementation |
| Maintenance | Monitor errors and verify recovery routinely | Document incident and change ownership |

The live Studio Edit storefront and linked public README were inspected. The README documents a single-store Python/SQLite COD demo. Online payments, reservations across online payment modes and courier integrations are proposed.
