# Testing · E-Commerce Platform

## Proposed acceptance matrix

| Layer | Scenario | Expected outcome |
| --- | --- | --- |
| Unit | Apply domain rule at valid, minimum and invalid values | A shopper in the COD demo sees a receipt and staff can locate the matching order using the same demo browser session. |
| Integration | Customer checkout replays after timeout | Denied. No protected state changes. |
| API | gateway_event_id unique per gateway; order request key unique per shopper; currency and total must match settled amount | Customer reads another buyer's order |
| UI | Navigate the primary flow at 390px with keyboard and visible feedback | Controls remain reachable and outcomes are announced. |
| E2E | Shopper selects a variant → Server rechecks coupon and stock → Commit order and reserve or decrement stock per channel → Fulfil, cancel or reconcile by state | Repeated COD order returns one receipt |
| Concurrency | Consume the final variant concurrently | The domain constraint remains true and the rejected operation leaves no partial state. |
| Recovery | Stop the worker after commit and replay after restart | Effects are retried without duplicate records. |
| UAT | Operator reviews final record and history | Business owner signs off against acceptance statement. |

### Domain checks

- Apply a stale price.
- Consume the final variant concurrently.
- Replay gateway events in the proposed design.
- Cancel a pending order and reverse allocation.

### Evidence

The live Studio Edit storefront and linked public README were inspected. The README documents a single-store Python/SQLite COD demo. Online payments, reservations across online payment modes and courier integrations are proposed. The portfolio audit covers documentation and the portfolio website. The matrix above is a plan for product acceptance.
