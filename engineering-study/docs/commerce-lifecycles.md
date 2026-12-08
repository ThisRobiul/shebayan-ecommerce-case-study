# Payment, fulfilment and refund workflows

Studio Edit demonstrates single-store COD and sample fulfilment. The online gateway and refund paths below are proposed extensions. Inventory transitions are tied to the order state rather than browser redirects.

## Hosted payment confirmation

```mermaid
sequenceDiagram
    actor S as Shopper
    participant O as Order service
    participant G as Payment provider
    participant L as Payment and order store
    S->>O: Confirm server-priced basket
    O->>L: Hold inventory and store expected amount and currency
    O->>G: Create checkout session for pending order
    G-->>S: Hosted checkout
    G->>O: Signed payment notification
    O->>G: Confirm the provider transaction server-side
    O->>L: Deduplicate and atomically record payment
    L-->>O: Return recorded result
    O-->>S: Show confirmed order from authoritative store
```

Reject mismatched currency, amount or order references. Duplicate events return the recorded outcome. If money arrives after the stock hold was released, move the payment into reconciliation for refund or manual resolution.

## Fulfilment

```mermaid
flowchart TD
    A["Confirmed order"] --> B["Allocate picking list"]
    B --> C["Pack authorized quantities"]
    C --> D["Dispatch with reference"]
    D --> E["Record delivery outcome"]
    E --> F{"COD order?"}
    F -->|Yes| G["Record simulated collection"]
    F -->|No| H["Keep payment status independent"]
```

Keep fulfilment transitions behind a scoped staff role. A cancelled order blocks later dispatch. The proposed dispatch integration uses an outbox and stable carrier reference.

## Refund and return

```mermaid
sequenceDiagram
    actor R as Return operator
    participant O as Order service
    participant G as Payment provider
    participant L as Return and inventory store
    R->>O: Request eligible return with line and quantity
    O->>L: Record return decision and eligible refund ceiling
    alt Online payment
        O->>G: Request refund with stable key
        G-->>O: Confirm refund outcome
    else COD
        O->>L: Record approved manual refund outcome
    end
    O->>L: Post refund and approved stock disposition
    O-->>R: Return status and reconciliation reference
```

Stock is restored only for accepted, saleable units. Refund failure leaves fulfilment and return history intact and creates a reconciliation task. Apply the remaining refundable amount cap before each refund attempt.
