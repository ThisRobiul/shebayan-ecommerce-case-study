# Workflows · E-Commerce Platform

## Primary flow

1. Shopper selects a variant.
2. Server rechecks coupon and stock.
3. Commit order and reserve or decrement stock per channel.
4. Fulfil, cancel or reconcile by state.

### Business process

```mermaid
flowchart TD
    S0["Shopper selects a variant"] --> S1
    S1["Server rechecks coupon and stock"] --> S2
    S2["Commit order and reserve or decrement stock per channel"] --> S3
    S3["Fulfil, cancel or reconcile by state"]
```

### Request and retry

```mermaid
sequenceDiagram
    actor U as Shopper
    participant A as Checkout and fulfilment
    participant S as Order and reservation store
    U->>A: POST /v1/orders
    A->>S: Check scope, key and current state
    alt First valid write
        S-->>A: Commit and return PENDING
    else Same key and payload
        S-->>A: Return recorded result
    else Version or payload conflict
        S-->>A: Reject update
    end
    A-->>U: Record, replay or conflict
```

### Domain lifecycle

```mermaid
stateDiagram-v2
    [*] --> Cart
    Cart --> Pending
    Pending --> Confirmed
    Confirmed --> Packed
    Packed --> Shipped
    Shipped --> Delivered
    Pending --> Cancelled
    Pending --> Expired
```

Studio Edit’s COD checkout uses local inventory updates. For future gateway payment, link a verified payment event to the expected order and settle it independently of shipping.
