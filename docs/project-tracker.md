# Project Tracker

**Author:** Vedant Otari
**Version:** 1.0
**Last updated:** 17 December 2026
**Status:** Published — Requirements baselined; M0 Design proposal awaiting owner review

This is the short status and planning note. Keep important choices visible so behavior is not invented during coding.

## Current stage

**Initiation and Requirements are complete; M0 design decisions are recorded and the design proposal awaits owner review.** Initiation was approved through the project overview baseline (D22). Requirements decisions Q1–Q7 and acceptance examples A1–A28 were approved by the owner on 15 December 2026. The Requirements baseline is published. The owner answered Q8, Q12, Q14, Q15, and Q17 on 17 December 2026 (D39–D43). Review the [M0 Design Proposal](design/m0-design-proposal.md) before approving the Design baseline. No application code exists.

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
| D15 | MVP sign-in uses email OTP; codes are valid for 10 minutes, with up to 3 sends per email in 15 minutes. Phone OTP is deferred by D37. |
| D16 | Account recovery is excluded from MVP by D31; any future recovery method remains undecided. |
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
| D29 | Serviceability uses a straight-line PostGIS shortlist followed by estimated road routing; implementation is specified by D39-D40. |
| D30 | For account/data deletion, remove or anonymize personal data when the request is processed and retain necessary order/financial records for 6 months after processing. |
| D31 | Account recovery is out of MVP scope and may be reconsidered in a later phase. |
| D32 | Restaurants may have multiple staff accounts; admin and operations use one combined role. |
| D33 | MVP targets responsive web on current major desktop/mobile browsers, English, WCAG 2.2 AA, and Asia/Kolkata. Test scale is specified by D41. |
| D34 | MVP service areas use each restaurant's configurable radius; city/service-zone entities are not included. |
| D35 | Capture delivery-partner location on going online and refresh periodically while online. Exclude stale locations from nearest-first dispatch; timing is set by D42. |
| D36 | Marking a COD order Delivered also confirms the partner collected the full customer amount. |
| D37 | MVP authentication uses email OTP only. Phone OTP is deferred; reconsider it after provider and India DLT prerequisites are ready. |
| D38 | Admin reporting is excluded from the MVP. Reconsider only through a later scope decision. |
| D39 | Use self-hosted OSRM with OpenStreetMap road data for MVP estimated road-distance routing. This selects the routing engine, not a geocoding or map-display provider. |
| D40 | Cache stable restaurant/customer address-pair route results for 24 hours; invalidate when endpoint coordinates, route profile, or dataset version changes. Do not persist route results for changing delivery-partner coordinates. |
| D41 | Performance-test target: 100 concurrent active sessions; 10 order placements per minute for 15 minutes; p95 under 1 second for app endpoints excluding external-provider latency. Seed 100 restaurants, 5,000 menu items, 500 available partners, and 100,000 historical orders. |
| D42 | While marked online, request delivery-partner location every 30 seconds; mark it stale after 120 seconds without a successful update and exclude the partner from new dispatch offers until refreshed. |
| D43 | Allow at most 5 incorrect verification attempts per issued email OTP; invalidate the code after the fifth failure. |

See [MVP Features](mvp-features.md), [Deferred Features](deferred-features.md), and [Technology Stack](technology-stack.md) for the scoped features and design-phase stack record. Record new decisions as D39 onward.

## Open questions

The following M0 questions were answered by the owner on 17 December 2026. Their decisions are recorded above; they are no longer open.

**Blocking the requirements gate:**

| # | Question | Why it matters |
|---|---|---|
| - | No blocking Requirements questions remain. | Requirements and acceptance examples A1-A28 are owner-approved and baselined. |

**Needed during design:**

| # | Owner answer | Decision |
|---|---|---|
| Q8 | Self-hosted OSRM with OpenStreetMap road data; geocoding/map rendering remain separate choices. | D39 |
| Q12 | 100 concurrent sessions; 10 order placements/minute for 15 minutes; app-only p95 under 1 second; seed 100 restaurants, 5,000 menu items, 500 available partners, and 100,000 historical orders. | D41 |
| Q14 | 24-hour TTL for stable address-pair route results, with invalidation rules. | D40 |
| Q15 | 30-second location refresh; stale after 120 seconds. | D42 |
| Q17 | Five incorrect attempts per issued email OTP; then invalidate the code. | D43 |

Q8, Q12, Q14, Q15, and Q17 are resolved by D39–D43. Q9 is resolved by D30; Q10 by D31; Q11 by D32; Q13 by D34; and Q16 by D36. No M0 numeric/provider questions remain open; owner review of the complete design baseline is still required.

## Risks and dependencies

- Undecided rules can cause rework. Keep values configurable where practical.
- Self-hosted OSRM makes BiteFlow responsible for road-data updates, routing-service availability, OSM attribution/licensing review, and coverage checks for representative Indian addresses. Online payments are outside the MVP.
- Nationwide operations need test cases for different cities and addresses.
- Role checks and order/payment consistency matter because the app handles account and transaction data.
- SMS in India needs DLT registration of the sender ID and templates through the provider, usually by a registered business. Phone OTP is deferred beyond the MVP; the MVP uses email OTP.
- The MVP is large for one developer: four role interfaces, real-time updates, geospatial checks, and dispatch. Build the thinnest complete order journey first.
- Business rules are repeated across several docs. Treat this tracker and MVP Features as the source of truth and update the others when a value changes.
- A real launch needs separate legal, privacy, tax, food-safety, and payment review.

## Roadmap and review gates

| Stage | Purpose | Exit check |
|---|---|---|
| Initiate | Agree the problem, users, goal, and boundaries | Owner reviews the overview |
| Requirements | Agree MVP behavior and key rules | **Complete - owner approved requirements and acceptance examples A1-A28 on 15 December 2026.** |
| Design | Choose architecture, data, APIs, security, and integrations | Design is clear enough to build |
| UI/UX | Sketch the main screens and user journeys | Main flows are reviewed |
| Build and check | Implement small end-to-end slices | Each slice meets acceptance examples |
| Release | Deploy and check the release | Owner confirms readiness |
| Ongoing | Fix issues and improve the product | Prioritize and repeat the cycle |

**Phase-gate record:** Initiation approved (15 December 2026, D22). Requirements approved and baselined (15 December 2026; acceptance examples A1-A28 approved). Design and screen work can overlap. Build and checking happen together. Owner review is the phase gate; evidence can stay lightweight for a solo project. Record each gate decision here with a date.

## Next steps

1. Review [M0 Design Proposal](design/m0-design-proposal.md), including the proposed lifecycle, data, authorization, API, and module boundaries.
2. Record any requested design revisions, then approve the M0 Design baseline.
3. After approval, begin M1 environment setup and CI, then implement the walking skeleton in the owner-approved milestone plan.
