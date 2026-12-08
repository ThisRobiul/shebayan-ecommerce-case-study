# Technical Decisions · E-Commerce Platform

## Decision record

**Workflow:** Reserve stock and verify payment independently.

Recalculate quotes on the server and bind the request key to the customer and basket. The public demo simulates COD. A proposed gateway rollout checks the signed event and expected amount and currency, deduplicates by gateway event ID, and books payment once. A late payment for an expired reservation requires reconciliation or refund.

**Trade-off:** Reserving for a fixed TTL improves checkout fairness but can temporarily hide stock. Use a release worker and mark cancellation and refund as distinct states.

**Technology:** SQLite implements the scoped demo; hosted payment adapter and expiry worker are design extensions.

**Revisit trigger:** Reconsider the design when acceptance shows that it cannot stock allocation survives retries and cleanly releases on cancellation, or when measured throughput or regulatory requirements justify a different model.
