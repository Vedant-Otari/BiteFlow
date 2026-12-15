# Project Tracker

**Author:** Vedant Otari  
**Version:** 0.8  
**Last updated:** 15 December 2026  
**Status:** Draft

This is the short status and planning note. Keep important choices visible so behavior is not invented during coding.

## Current stage

**Requirements, gate open.** The owner has confirmed the MVP scope and key values (D1–D21). Q1's COD collection, allocation, and weekly restaurant payout cadence are decided. The gate closes when the remaining blocking questions (Q2–Q7) are answered and the owner accepts the [Acceptance Examples](acceptance-examples.md). No application code exists yet.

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
| D20 | COD partner collects the full customer amount, retains the fixed ₹20 delivery fee as delivery compensation, and remits the remaining cash to BiteFlow. BiteFlow records the 10% restaurant commission and ₹10 platform fee as ₹40 revenue, and records the remaining ₹270 as payable to the restaurant for a ₹300 food subtotal. Restaurant payouts are settled weekly after reconciliation. |

| D21 | BiteFlow settles accumulated restaurant payables weekly, after reconciliation. |\n\nSee [MVP Features](mvp-features.md), [Deferred Features](deferred-features.md), and [Technology Stack](technology-stack.md) for the scoped features and design-phase stack record. Record new answers as D21 onward.

## Open questions

These are questions only, not proposed answers. "Manual" or "out of scope for the MVP" are valid answers.

**Blocking the requirements gate:**

| # | Question | Why it matters |
|---|---|---|
| Q1 | How often does BiteFlow pay restaurants the accumulated COD amount owed to them (D20)? | Defines settlement operations, payable aging, and admin reporting. |
| Q2 | Tracking: status-only updates, or live partner location on a map? | Live location needs browser geolocation while the partner's page is open, maps cost, and more privacy care. |
| Q3 | How does a restaurant or partner notice a new order or offer when the dashboard is not open? (Options to compare: sound alert on an open dashboard, browser push, SMS.) | With in-app notifications only, the 5-minute and 2-minute windows (D9, D11) could auto-cancel many orders. |
| Q4 | Which partners are eligible for an offer, and after how many expired or declined offers (or minutes) does manual assignment start? Who is alerted? | Defines the dispatch loop and admin workload. |
| Q5 | Cart rules: one restaurant per cart? Minimum order value? What happens if an item becomes unavailable after ordering? | Checkout validation and restaurant flows. |
| Q6 | Are menu prices tax-inclusive, or are tax lines out of scope for this learning MVP? | Bill calculation and display. Not a compliance decision. |
| Q7 | Is customer cancellation before acceptance immediate, or a request that operations reviews? (MVP Features says "request"; the overview says "may cancel".) | Changes the order state machine. |

**Needed during design:**

| # | Question | Why it matters |
|---|---|---|
| Q8 | Road distance (D13) needs a routing API per restaurant-address pair; straight-line PostGIS distance is free. Keep road distance, use it only on a straight-line shortlist, or accept straight-line for the MVP? | Provider cost, latency, and design. |
| Q9 | After a deletion request (D17), which order and financial records are kept (anonymized) and for how long? | Data design. A real launch needs privacy review, for example under India's DPDP Act, 2023. |
| Q10 | What evidence does an administrator check before recovering an account (D16)? How many wrong OTP attempts are allowed per code? | Admin-assisted recovery is a common social-engineering target. |
| Q11 | One login per restaurant or several staff users? One admin role or a separate operations role? | Authorization model. |
| Q12 | Non-functional basics: supported devices and browsers, language(s), accessibility target, time zone, and test-scale assumptions. | Design and test scope. |
| Q13 | Are restaurant radii enough, or does nationwide intent (D6) need cities or service zones? | Data model and admin tools. |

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
| Requirements | Agree MVP behavior and key rules | Owner answers Q1–Q7 and accepts the acceptance examples |
| Design | Choose architecture, data, APIs, security, and integrations | Design is clear enough to build |
| UI/UX | Sketch the main screens and user journeys | Main flows are reviewed |
| Build and check | Implement small end-to-end slices | Each slice meets acceptance examples |
| Release | Deploy and check the release | Owner confirms readiness |
| Ongoing | Fix issues and improve the product | Prioritize and repeat the cycle |

Design and screen work can overlap. Build and checking happen together. Owner review is the phase gate; the evidence can stay lightweight for a solo project. Record each gate decision here with a date.

## Next steps

1. Answer Q2–Q7; record answers as new D# rows.
2. Review and correct the [Acceptance Examples](acceptance-examples.md), then close the requirements gate here with a date.
3. Design, kept short: order state machine, data model, authorization matrix, and brief decision notes for the stack. Answer Q8–Q13 here.
4. Set up the repository and CI, then build a walking skeleton: a customer places a COD order, the restaurant accepts, an admin assigns a partner manually, and the partner delivers.
5. Add automated offers, timeouts, notifications, and the remaining journeys one slice at a time. Plan monitoring, support, and backups before release.
