# Problem Statement · E-Commerce Platform

## Workflow constraint

The checkout quote can become stale while a shopper is paying or another shopper buys the last variant.

The key handoff is **shopper → fulfilment operator**. The system must preserve enough context after each transition for the next operator to validate what happened.

## Where failure matters

Stale quote, duplicate payment, reservation expiry, order leakage can affect authoritative records or operator trust. In a role play, ask users to perform a recovery scenario before approving the interaction design.

## Acceptance outcome

A shopper in the COD demo sees a receipt and staff can locate the matching order using the same demo browser session.
