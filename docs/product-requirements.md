# Product Requirements

**Author:** Vedant Otari  
**Version:** 0.5  
**Last updated:** 13 December 2026  
**Status:** Draft; owner review required.

This brief records product decisions and unresolved details. See [MVP Features](mvp-features.md) for the first-release feature list and [Deferred Features](deferred-features.md) for items kept out of that release. Unsettled business behavior stays configurable or out of scope until the owner decides it.

## Main user journeys

1. A customer registers, adds an address, browses restaurants serving it, chooses menu items, checks out, and follows the order.
2. A restaurant applies, gets approved, manages its menu and availability, and accepts or rejects orders.
3. A delivery partner is onboarded, sets availability, receives an assignment, confirms pickup, and marks delivery complete.
4. An administrator manages accounts and restaurants, monitors orders, and handles exceptions.

## MVP direction

The MVP covers role access, customer addresses, restaurant approval and menus, discovery, cart and checkout with COD, order processing, delivery assignment and status updates, in-app notifications, and basic administration. Online payments, ratings, coupons, and advanced search are deferred. Build features in small end-to-end slices.

## Confirmed product decisions

These choices were made by the owner on 12 December 2026. The `D` references are short labels for discussion, not document IDs.

| Ref | Decision |
|---|---|---|
| D1 | Charge 10% restaurant commission on the order subtotal, a fixed ₹20 delivery fee, and a ₹10 platform fee per customer order. |
| D2 | When an order is marked ready, offer it to eligible delivery partners one at a time. Each partner has 2 minutes to accept; then offer it to the next eligible partner. Operations can assign manually as fallback. An eligible partner is approved, active, available, within the restaurant's radius, and has no other active delivery. |
| D3 | Customers may cancel before restaurant acceptance; afterward only operations can cancel. Fully refund prepaid orders if rejected, timed out, or cancelled before acceptance; handle other cases individually if online payments are added. |
| D4 | Use weekly restaurant hours and manual pause/close. Show the restaurant's preparation estimate to the customer. The restaurant has 5 minutes to accept or reject; if it does not respond, cancel the order and notify the customer. |
| D5 | Partners apply in BiteFlow. An administrator approves an application when its profile and contact details are complete. |
| D6 | Use a configurable distance radius, defaulting to 5 km per restaurant. Measure estimated road distance using a maps provider. |
| D7 | Confirm the MVP listed in this document; defer ratings, coupons, and advanced search. |
| D8 | Register with either email or phone and verify with a one-time code. Codes expire after 10 minutes; allow up to 3 codes per email or phone in 15 minutes. The other contact method can be added later. If a user loses access, an administrator verifies the request and updates the account. |
| D9 | MVP uses COD only; online payments are deferred. |
| D10 | Provide a way for users to request account and associated data deletion. |
| D11 | Defer technology, hosting, and deployment selection to the design phase. |
| D12 | Use in-app notifications; choose a map provider during design. |
| D13 | Include post-release operations and maintenance; the owner operates the product. |

## Unanswered decision

This is the question that was still unanswered when the owner asked to stop the decision review.

| Related decision | Detail still open | When to resolve |
|---|---|---|
| D10 | Retention period and which order/audit records must remain after an account-deletion request | During data design and before any real launch |

The retention period has not been selected. Any real launch needs a separate review of records that must be retained.

## Deferred to a later phase

These are intentional deferrals, not unanswered MVP decisions.

| Item | Planned timing |
|---|---|
| Technology, hosting, and deployment selection (D11) | System design; track options in [Technology Stack](technology-stack.md). |
| Maps provider (D12) | System design. |
| Monitoring, support, and maintenance routine (D13) | Plan before release; the owner will operate the product. |
| Online payment provider and workflow (D9) | After the COD-only MVP, if online payments are brought into scope. |

## Quality and acceptance

- Users can access only the records and actions allowed for their role.
- Order and payment updates remain consistent when requests fail or repeat.
- The interface works on common desktop and mobile screen sizes.
- State and city support nationwide operations; serviceability rules control which restaurants customers can order from.
- For each feature, write acceptance examples before building. Check the normal path, a failure or boundary case, and role access. The owner reviews the working feature.
