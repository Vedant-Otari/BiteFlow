# Project Tracker

**Author:** Vedant Otari  
**Version:** 0.5  
**Last updated:** 13 December 2026  
**Status:** Draft

This is the short status and planning note. Keep important choices visible so behavior is not invented during coding.

## Owner decisions recorded — 12 Dec 2026

| Confirmed direction |
|---|
| Multi-restaurant marketplace for India |
| Responsive web app for customers, restaurants, delivery, and admin |
| Platform-managed delivery partners |
| Restaurants apply and need admin approval |
| COD is the only MVP payment method; online payments are deferred |
| Nationwide intent; no single launch city |
| Owner is product decision-maker and solo developer; AI assists |
| Charge 10% restaurant commission, ₹20 delivery fee, and ₹10 platform fee per customer order |
| When an order is ready, offer it to one eligible partner at a time; each offer expires after 2 minutes, with manual assignment fallback |
| Customer cancellation is allowed before restaurant acceptance; later cancellation is operations-only |
| Restaurants use weekly hours and manual pause/close; a 5-minute response timeout cancels an unanswered order and notifies the customer |
| Delivery partners apply in BiteFlow; administrators approve complete profile/contact details |
| Serviceability uses a configurable 5 km default radius and estimated road distance |
| MVP defers ratings, coupons, and advanced search |
| Registration uses either email or phone with a one-time code (10-minute validity; 3 sends per 15 minutes); the other contact can be added later |
| Account recovery is verified and handled by an administrator |
| Users can request account and associated data deletion |
| In-app notifications are included; maps provider is chosen during design |
| Owner plans to operate and maintain the product after release |

Full confirmed decisions and remaining open details are in [Product Requirements](product-requirements.md#confirmed-product-decisions). See [MVP Features](mvp-features.md), [Deferred Features](deferred-features.md), and [Technology Stack](technology-stack.md) for the scoped features and design-phase stack record.

## Risks and dependencies

- Undecided rules can cause rework. Keep values configurable where practical.
- Maps provider affects design, cost, and availability. Online payments are outside the MVP.
- Nationwide operations need test cases for different cities and addresses.
- Role checks and order/payment consistency matter because the app handles account and transaction data.
- A real launch needs separate legal, privacy, tax, food-safety, and payment review.

## Roadmap and review gates

| Stage | Purpose | Exit check |
|---|---|---|
| Initiate | Agree the problem, users, goal, and boundaries | Owner reviews the overview |
| Requirements | Agree MVP behavior and key rules | Owner confirms priorities and policies |
| Design | Choose architecture, data, APIs, security, and integrations | Design is clear enough to build |
| UI/UX | Sketch the main screens and user journeys | Main flows are reviewed |
| Build and check | Implement small end-to-end slices | Each slice meets acceptance examples |
| Release | Deploy and check the release | Owner confirms readiness |
| Ongoing | Fix issues and improve the product | Prioritize and repeat the cycle |

Design and screen work can overlap. Build and checking happen together. Owner review is the phase gate; the evidence can stay lightweight for a solo project.

## Next steps

1. Resolve the retention question during data design and before any real launch.
2. During design, choose the technology, hosting, deployment, and map provider; see [Technology Stack](technology-stack.md).
3. Plan monitoring, support, and maintenance before release, then build and check one complete journey at a time.
