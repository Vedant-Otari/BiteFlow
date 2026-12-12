# Product Requirements

**Author:** Vedant Otari  
**Version:** 0.3  
**Last updated:** 12 December 2026  
**Status:** Draft; owner review required.

This brief records product decisions and unresolved details. See [MVP Features](mvp-features.md) for the first-release feature list and [Deferred Features](deferred-features.md) for items kept out of that release. Unsettled business behavior stays configurable or out of scope until the owner decides it.

## Main user journeys

1. A customer registers, adds an address, browses restaurants serving it, chooses menu items, checks out, and follows the order.
2. A restaurant applies, gets approved, manages its menu and availability, and accepts or rejects orders.
3. A delivery partner is onboarded, sets availability, receives an assignment, confirms pickup, and marks delivery complete.
4. An administrator manages accounts and restaurants, monitors orders, and handles exceptions.

## MVP direction

The MVP covers role access, customer addresses, restaurant approval and menus, discovery, cart and checkout with COD, order processing, delivery assignment and status updates, in-app notifications, and basic administration. Online payments, ratings, coupons, and advanced search are deferred. Build features in small end-to-end slices.

## Open decisions

Simple `D` references help identify a question in discussion. They do not mean a decision has been approved.

| Ref | Owner's decision | Remaining detail |
|---|---|---|
| D1 | Charge restaurant commission and customer fees. | Rates and fee types are open. |
| D2 | Offer each order to eligible delivery partners one at a time; operations can assign manually as fallback. | Offer timeout, eligibility details, and partner capacity are open. |
| D3 | Customers may cancel before restaurant acceptance; afterward only operations can cancel. Fully refund prepaid orders if rejected, timed out, or cancelled before acceptance; handle other cases individually. | Applies if online payments are added. Exception handling detail is open. |
| D4 | Use weekly restaurant hours, manual pause/close, preparation estimates, and a configurable order response window. | Timeout value and estimate rules are open. |
| D5 | Partners apply in BiteFlow and administrators approve them. | Eligibility and verification criteria are open. |
| D6 | Use a configurable distance radius around each restaurant. | Radius value and distance calculation method are open. |
| D7 | Confirm the MVP described above; defer ratings, coupons, and advanced search. | No further scope decision identified. |
| D8 | Register with either email or phone, verify with a one-time code, and allow the other contact method to be added later in the profile. | Profile verification and recovery details are open. |
| D9 | MVP uses COD only; defer online payments. | Provider and online payment/refund workflow are deferred. |
| D10 | Provide a way for users to request account and associated data deletion. | Retention periods and records that must be retained need review before a real launch. |
| D11 | Defer technology, hosting, and deployment choices. | Decide during design. |
| D12 | Use in-app notifications; choose a map provider during design. | Map provider is open. |
| D13 | Include post-release operations and maintenance; the owner operates the product. | Monitoring, support, and maintenance routine can be planned before release. |

The owner selected these directions in this conversation on 12 December 2026. The remaining details above are still open and must not be guessed during implementation.

## Quality and acceptance

- Users can access only the records and actions allowed for their role.
- Order and payment updates remain consistent when requests fail or repeat.
- The interface works on common desktop and mobile screen sizes.
- State and city support nationwide operations; serviceability rules control which restaurants customers can order from.
- For each feature, write acceptance examples before building. Check the normal path, a failure or boundary case, and role access. The owner reviews the working feature.
