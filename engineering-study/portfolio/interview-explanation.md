# Interview walkthrough

Open with the user handoff: shopper → fulfilment operator. Explain the consequence of failure using this scenario: The checkout quote can become stale while a shopper is paying or another shopper buys the last variant.

Describe how the service and datastore protect the primary write. Recalculate quotes on the server and bind the request key to the customer and basket. The public demo simulates COD. A proposed gateway rollout checks the signed event and expected amount and currency, deduplicates by gateway event ID, and books payment once. A late payment for an expired reservation requires reconciliation or refund.

Explain the trade-off. Reserving for a fixed TTL improves checkout fairness but can temporarily hide stock. Use a release worker and mark cancellation and refund as distinct states.

Close with the acceptance criteria and the evidence boundary. A shopper in the COD demo sees a receipt and staff can locate the matching order using the same demo browser session. The live Studio Edit storefront and linked public README were inspected. The README documents a single-store Python/SQLite COD demo. Online payments, reservations across online payment modes and courier integrations are proposed.
