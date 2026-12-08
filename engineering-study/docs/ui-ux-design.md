# Ui Ux Design · E-Commerce Platform

## Primary surfaces

The mobile checkout summary shows the item variant, coupon breakdown, delivery fee and total before confirmation. Fulfilment staff use a separate status timeline. The demo workflow uses COD.

![Checkout design concept](../assets/wireframes/workflow.png)

| State | Required interaction |
| --- | --- |
| Empty | Explain what the operator must create or select first. |
| Loading | Keep headings and labels visible and indicate the pending operation. |
| Validation error | Preserve the draft and attach a message to the relevant field. |
| Conflict | Show the current state and an explicit reload or review action. |
| Completion | Show the durable reference and the next authorized action. |

Use compact tables on wide screens, labeled cards on narrow screens, visible focus and headings in a navigable order. Provide a search or filter where operators may have many records. Require confirmation for irreversible business actions with a preview of their effects.
