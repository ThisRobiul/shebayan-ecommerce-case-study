# System Architecture · E-Commerce Platform

## Component boundary


```mermaid
flowchart LR
    A["Storefront API"] --> B["Checkout and fulfilment"]
    B --> C["Order and reservation store"]
    B --> D["Gateway event inbox"]
```

| Component | Ownership |
| --- | --- |
| Storefront API | Collects role-scoped inputs and presents the result. |
| Checkout and fulfilment | Authorizes the operation, validates state and coordinates the write. |
| Order and reservation store | Owns transactions and canonical records for this case study. |
| Gateway event inbox | Receives scoped work or reads committed records, with independent retries when necessary. |

**Technology decision:** SQLite implements the scoped demo; hosted payment adapter and expiry worker are design extensions.

**Write path:** Recalculate quotes on the server and bind the request key to the customer and basket. The public demo simulates COD. A proposed gateway rollout checks the signed event and expected amount and currency, deduplicates by gateway event ID, and books payment once. A late payment for an expired reservation requires reconciliation or refund.

**Scale:** Keep the authoritative domain store in one transaction boundary. Optimize read-heavy reporting with a scoped projection and add background capacity for external work when measured load warrants it.
