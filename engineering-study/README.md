# E-Commerce Platform

**Demo · sample data** · Shebayan technology

The checkout quote can become stale while a shopper is paying or another shopper buys the last variant. **Reserve stock and verify payment independently.**

[Live sample-data demo](https://shop.shebayantechnology.com/) · [Portfolio hub](https://thisrobiul.github.io/shebayantechnology-software-portfolio/)

![E-Commerce Platform cover showing checkout and order timeline.](assets/cover.png)

## Product and scope

For single-store retailers and fulfilment staff. The live Studio Edit storefront and linked public README were inspected. The README documents a single-store Python/SQLite COD demo. Online payments, reservations across online payment modes and courier integrations are proposed.

চেকআউট, কুপন, মজুত ও অর্ডার পরিচালনার ডেমো এবং অনলাইন পেমেন্টের প্রস্তাবিত নকশা এখানে আছে।



## Engineering decisions

- **Architecture:** Storefront API → Checkout and fulfilment → Order and reservation store. SQLite implements the scoped demo; hosted payment adapter and expiry worker are design extensions.
- **Consistency:** For a future gateway verify server-to-server callbacks, amount and currency. Bind reservation ownership and expiry to the basket. Post payments independently from shipping. Do not collect raw card details in a hosted redirect flow.
- **Trade-off:** Reserving for a fixed TTL improves checkout fairness but can temporarily hide stock. Use a release worker and mark cancellation and refund as distinct states.

![Reference architecture for E-Commerce Platform](assets/diagrams/architecture.png)

## Follow the workflow

1. Shopper selects a variant.
2. Server rechecks coupon and stock.
3. Commit order and reserve or decrement stock per channel.
4. Fulfil, cancel or reconcile by state.

Intended outcome: A shopper in the COD demo sees a receipt and staff can locate the matching order using the same demo browser session.

## Features and operating roles

- Search and filters
- Variant catalog
- Checkout and coupon validation
- Shipping states
- Return and refund

Shopper manages their own bag and orders. Store operator packs and updates fulfilment. Admin manages the catalogue and coupon policy.

## Data, API and security

The core model covers `customer_order` and related records. The reference write route is `POST /v1/orders` with a scoped shopper. Recalculate quotes on the server and bind the request key to the customer and basket. The public demo simulates COD. A proposed gateway rollout checks the signed event and expected amount and currency, deduplicates by gateway event ID, and books payment once. A late payment for an expired reservation requires reconciliation or refund.

## UI, test strategy and deployment

[Workflow preview](docs/ui-ux-design.md) · [Proposed acceptance matrix](docs/testing.md) · [Deployment boundary](docs/deployment.md)

## Roadmap and limitations

The live Studio Edit storefront and linked public README were inspected. The README documents a single-store Python/SQLite COD demo. Online payments, reservations across online payment modes and courier integrations are proposed. Review prerequisites and next scope in the [roadmap](docs/roadmap.md).

## Technical documentation

[Payment, fulfilment and refund workflows](docs/commerce-lifecycles.md)

[Overview](docs/overview.md) · [Problem Statement](docs/problem-statement.md) · [Requirements](docs/requirements.md) · [System Architecture](docs/system-architecture.md) · [Database Design](docs/database-design.md) · [Api Design](docs/api-design.md) · [Ui Ux Design](docs/ui-ux-design.md) · [User Roles](docs/user-roles.md) · [Workflows](docs/workflows.md) · [Security](docs/security.md) · [Testing](docs/testing.md) · [Deployment](docs/deployment.md) · [Technical Decisions](docs/technical-decisions.md) · [Roadmap](docs/roadmap.md) · [Limitations](docs/limitations.md)

## Portfolio and examples

[Examples](examples/sample-workflow.md) · [Reference OpenAPI](examples/openapi.json) · [Interview walkthrough](portfolio/interview-explanation.md) · [Architecture presentation](portfolio/project-presentation.md) · [LinkedIn post](portfolio/linkedin-post.md)

[Shebayan technology](https://shebayantechnology.com/) · [Robiul Islam](https://github.com/ThisRobiul)
