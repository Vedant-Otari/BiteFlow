# Project Tracker

**Author:** Vedant Otari  
**Version:** 1.0  
**Last updated:** 15 December 2026  
**Status:** Published — Initiation and Requirements baselined

This is the short status and planning note. Keep important choices visible so behavior is not invented during coding.

## Current stage

**Initiation and Requirements complete.** Initiation was approved through the project overview baseline (D22). Requirements decisions Q1–Q7 and acceptance examples A1–A28 were approved by the owner on 15 December 2026. The Requirements baseline is published. The project is ready to enter Design; no application code exists yet.

**Work started before the gate:** the technology stack and the engineering reference docs (security, interview prep, mind map, learning roadmap, AI guide) were drafted before requirements were agreed. The benefit is earlier learning and design thinking. The cost is that they repeat business rules and may need rework once the open questions are answered. Treat them as proposals until the design stage.

## Owner decisions recorded

| # | Confirmed direction |
|---|---|
| D1 | Multi-restaurant marketplace for India |
| D2 | Responsive web app for customers, restaurants, delivery, and admin |
| D3 | Platform-managed delivery partners |
| D4 | Restaurants apply and need admin approval |
| D5 | COD is the only MVP payment method; online payments are deferred |
| D6 | Nationwide intent; no single launch city |
| D7 | Owner is product decision-maker and solo developer; AI assists |
| D8 | Charge 10% restaurant commission, ₹20 delivery fee, and ₹10 platform fee per customer order |
| D9 | When an order is ready, offer it to one eligible partner at a time; each offer expires after 2 minutes, with manual assignment fallback |
| D10 | Customer cancellation is allowed before restaurant acceptance; later cancellation is operations-only |
| D11 | Restaurants use weekly hours and manual pause/close; a 5-minute response timeout cancels an unanswered order and notifies the customer |
| D12 | Delivery partners apply in BiteFlow; administrators approve complete profile/contact details |
| D13 | Serviceability uses a configurable 5 km default radius and estimated road distance |
| D14 | MVP defers ratings, coupons, and advanced search |
| D15 | Registration uses either email or phone with a one-time code (10-minute validity; 3 sends per 15 minutes); the other contact can be added later |
| D16 | Account recovery is verified and handled by an administrator |
| D17 | Users can request account and associated data deletion |
| D18 | In-app notifications are included; maps provider is chosen during design |
| D19 | Owner plans to operate and maintain the product after release |
| D20 | COD partner collects the full customer amount, retains the fixed ₹20 delivery fee as delivery compensation, and remits the remaining cash to BiteFlow. BiteFlow records the 10% restaurant commission and ₹10 platform fee as ₹40 revenue, and records the remaining ₹270 as payable to the restaurant for a ₹300 food subtotal. |
| D21 | BiteFlow settles accumulated restaurant payables weekly, after reconciliation. |
| D22 | Owner approved the current project overview as the Initiation baseline. |
| D23 | Customer delivery tracking is status-only; live partner map tracking is deferred. |
| D24 | Restaurants and delivery partners receive browser push notifications, with sound alerts while their dashboards are open. |
| D25 | Dispatch offers go sequentially to up to 5 unique approved, online, available partners serving the order area, nearest first by estimated road distance. Each offer expires after 2 minutes. If fewer than 5 eligible partners exist, all are tried. If none accepts after the eligible pool is exhausted or 5 offers expire/are declined, the order enters manual admin assignment and the admin is notified. |
| D26 | A cart contains items from one restaurant only; there is no minimum order value. If an item is unavailable, checkout is blocked until the customer removes or replaces it. Prices are revalidated at checkout and any changed total is shown before order placement. |
| D27 | Menu prices are treated as tax-inclusive for the MVP; no separate tax calculation or line is shown. This is a product-scope assumption, not a tax-compliance determination. |
| D28 | Customer cancellation before restaurant acceptance is immediate; the restaurant and customer are notified. After acceptance, only operations may cancel. |

See [MVP Features](mvp-features.md), [Deferred Features](deferred-features.md), and [Technology Stack](technology-stack.md) for the scoped features and design-phase stack record. Record new answers as D29 onward.

## Open questions

These are questions only, not proposed answers. "Manual" or "out of scope for the MVP" are valid answers.

**Blocking the requirements gate:**

| # | Question | Why it matters |
|---|---|---|
| — | No blocking Requirements questions remain. | The owner has answered Q1–Q7; only acceptance-example approval remains. |

**Needed during design:**

| # | Question | Why it matters |
|---|---|---|
| Q8 | Road distance (D13) needs a routing API per restaurant-address pair; straight-line PostGIS distance is free. Keep road distance, use it only on a straight-line shortlist, or accept straight-line for the MVP? | Provider cost, latency, and design. |
| Q9 | After a deletion request (D17), which order and financial records are kept (anonymized) and for how long? | Data design. A real launch needs privacy review, for example under India's DPDP Act, 2023. |
| Q10 | What evidence does an administrator check before recovering an account (D16)? How many wrong OTP attempts are allowed per code? | Admin-assisted recovery is a common social-engineering target. |
| Q11 | One login per restaurant or several staff users? One admin role or a separate operations role? | Authorization model. |
| Q12 | Non-functional basics: supported devices and browsers, language(s), accessibility target, time zone, and test-scale assumptions. | Design and test scope. |
| Q13 | Are restaurant radii enough, or does nationwide intent (D6) need cities or service zones? | Data model and admin tools. |
| Q14 | If road distance is retained (Q8), should serviceability first shortlist candidates with PostGIS straight-line distance, then call the routing provider, and what caching/expiry policy is acceptable? | Routing cost, latency, and result freshness. |
| Q15 | What is the source and freshness policy for a delivery partner's location when they go online: one browser geolocation capture, periodic updates while online, or another approach? How should stale/unavailable location affect nearest-first eligibility? | D25 requires nearest eligible partners; dispatch needs a reliable location and freshness rule. |
| Q16 | Does a partner marking an order Delivered also confirm that the full COD amount was collected, or should cash collection be represented separately? | D5 and D20 describe COD and cash handling, but the completion evidence is not yet specified. Do not assume a new workflow before this is decided. |

## Risks and dependencies

- Undecided rules can cause rework. Keep values configurable where practical.
- Maps provider affects design, cost, and availability. Online payments are outside the MVP.
- Nationwide operations need test cases for different cities and addresses.
- Role checks and order/payment consistency matter because the app handles account and transaction data.
- SMS in India needs DLT registration of the sender ID and templates through the provider, usually by a registered business. Phone OTP may be blocked for a learning project; email OTP works without it.
- The MVP is large for one developer: four role interfaces, real-time updates, geospatial checks, and dispatch. Build the thinnest complete order journey first.
- Business rules are repeated across several docs. Treat this tracker and MVP Features as the source of truth and update the others when a value changes.
- A real launch needs separate legal, privacy, tax, food-safety, and payment review.

## Roadmap and review gates

| Stage | Purpose | Exit check |
|---|---|---|
| Initiate | Agree the problem, users, goal, and boundaries | Owner reviews the overview |
| Requirements | Agree MVP behavior and key rules | **Complete — owner approved Q1–Q7 decisions and acceptance examples A1–A28 on 15 December 2026.** |
| Design | Choose architecture, data, APIs, security, and integrations | Design is clear enough to build |
| UI/UX | Sketch the main screens and user journeys | Main flows are reviewed |
| Build and check | Implement small end-to-end slices | Each slice meets acceptance examples |
| Release | Deploy and check the release | Owner confirms readiness |
| Ongoing | Fix issues and improve the product | Prioritize and repeat the cycle |

**Phase-gate record:** Initiation — approved (15 December 2026, D22). Requirements — approved and baselined (15 December 2026; Q1–Q7 answered; acceptance examples A1–A28 approved).\n\nDesign and screen work can overlap. Build and checking happen together. Owner review is the phase gate; the evidence can stay lightweight for a solo project. Record each gate decision here with a date.

## Next steps

1. Begin Design: resolve Q8–Q13 as design decisions and produce the order state machine, data model/ERD, authorization matrix, API contracts, and concise architecture decision records.
2. Finalize UI/UX wireframes for the customer, restaurant, delivery-partner, and admin journeys.
3. Set up the development environment and CI, then build a walking skeleton: customer places a COD order, restaurant accepts, admin assigns a partner, and partner delivers.
4. Add automated dispatch, timeouts, push notifications, and remaining journeys incrementally. Plan monitoring, support, and backups before release.
