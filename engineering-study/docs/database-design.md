# Database Design · E-Commerce Platform

## Reference relational model


```mermaid
erDiagram
    CUSTOMER_ORDER ||--o{ ORDER_LINE : relates_to
    CUSTOMER_ORDER ||--o{ STOCK_RESERVATION : relates_to
    CUSTOMER_ORDER ||--o{ PAYMENT_EVENT : relates_to
    CUSTOMER_ORDER {
        uuid id PK
        string customer_id
        string status
        int total_paisa
    }
    ORDER_LINE {
        uuid id PK
        string order_id
        string variant_id
        int quantity
        int quoted_paisa
    }
    STOCK_RESERVATION {
        uuid id PK
        string order_id
        string variant_id
        int quantity
        string expires_at
    }
    PAYMENT_EVENT {
        uuid id PK
        string order_id
        string gateway_event_id
        int amount_paisa
    }
```

| Table | Primary key | Domain fields |
| --- | --- | --- |
| `customer_order` | `id` | customer_id, status, total_paisa |
| `order_line` | `id` | order_id, variant_id, quantity, quoted_paisa |
| `stock_reservation` | `id` | order_id, variant_id, quantity, expires_at |
| `payment_event` | `id` | order_id, gateway_event_id, amount_paisa |

**Constraints and indexes:** gateway_event_id unique per gateway; order request key unique per shopper; currency and total must match settled amount. For a future gateway verify server-to-server callbacks, amount and currency. Bind reservation ownership and expiry to the basket. Post payments independently from shipping. Do not collect raw card details in a hosted redirect flow.

Use a stable primary key for each row and foreign keys for the modeled parent relationships. Materialize foreign key columns from the child reference fields where the business association is direct. Canonical rule, period, device and deployment metadata may be independently owned in a full model. Prevent cross-tenant foreign references with scope-aware keys or equivalent constraints. Use staged additive migrations, backfill fixtures, validate constraints and deploy readers before removing any legacy fields.
