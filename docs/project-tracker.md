# Project Tracker

**Author:** Vedant Otari  
**Version:** 0.3  
**Last updated:** 12 December 2026  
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
| Restaurant commission and customer fees will be charged; rates are open |
| Delivery offers go to one eligible partner at a time, with manual assignment fallback |
| Customer cancellation is allowed before restaurant acceptance; later cancellation is operations-only |
| Restaurants use weekly hours, manual pause/close, prep estimates, and a configurable response window |
| Delivery partners apply in BiteFlow and need administrator approval |
| Serviceability uses a configurable radius around each restaurant |
| MVP defers ratings, coupons, and advanced search |
| Registration uses either email or phone with a one-time code; the other contact can be added later |
| Users can request account and associated data deletion |
| In-app notifications are included; maps provider is chosen during design |
| Owner plans to operate and maintain the product after release |

Full decision wording and unresolved details are in [Product Requirements](product-requirements.md#open-decisions). See [MVP Features](mvp-features.md), [Deferred Features](deferred-features.md), and [Technology Stack](technology-stack.md) for the scoped features and design-phase stack record.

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

1. Decide remaining values such as fee rates, assignment and restaurant response timeouts, delivery radius, and partner eligibility.
2. Review account deletion and retention needs before designing data storage; choose technology, hosting, and a maps provider during design and record the stack in [Technology Stack](technology-stack.md).
3. Sketch key screens and technical design, then build and check one complete journey at a time.
