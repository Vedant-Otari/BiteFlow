# BiteFlow Milestone & Feature Delivery Plan

**Author:** Vedant Otari
**Version:** 1.1
**Last updated:** 17 December 2026
**Status:** Published - owner-approved delivery plan

> This owner-approved plan sequences implementation of the approved Requirements baseline. It guides delivery; it does not add product scope or make calendar commitments.

## Change history

- Reworked the roadmap into M0–M8 and made M2 the first thin, end-to-end vertical slice.
- Moved persistent in-app notification storage/module into M1; browser push and sound alerts remain in M7.
- Centralized persisted deadline processing for the five-minute restaurant response window in M5 and reused the mechanism for two-minute delivery offers in M7.
- Clarified REST polling/refetch as the interim update mechanism before Socket.IO is introduced in M7.
- Added protection against duplicate and concurrent manual delivery assignment.
- Added acceptance-example traceability for A1–A28, seed-data expectations, and open review notes.
- Added Design refinements A14 and A29 for the approved D42 location-freshness and D43 OTP-attempt rules.
- Added design questions for serviceability cost/latency, partner location freshness, and COD delivery confirmation.
- Clarified that the delivery plan controls implementation sequencing and that admin reporting is not confirmed MVP scope.

## 1. Purpose

This document defines how BiteFlow's approved MVP requirements are grouped into owner-approved milestones.

BiteFlow has four stakeholder interfaces:

- Customer
- Restaurant
- Delivery partner
- Administrator / operations

The recommended development method is **iterative vertical-slice development**. Build a complete business workflow across the frontend, backend, database, authorization, and tests rather than completing one stakeholder's entire application before starting another.

The platform should be treated as one product with role-specific interfaces sharing a backend and business domain.

## 2. Planning principles

1. **Build shared foundations first.** Establish the application structure, database, authentication, authorization, validation, persistent in-app notification capability, and CI before adding broad feature coverage.
2. **Deliver complete workflows.** Each milestone should leave behind a working, testable increment.
3. **Prove the core journey early.** M2 is a thin but complete customer-to-delivery workflow using controlled test data and manual admin assignment. Later milestones expand and harden each part.
4. **Start with manual operations.** Prove manual assignment before implementing automated delivery dispatch.
5. **Test continuously.** Add unit, API/integration, authorization, and end-to-end tests as the relevant behavior is built.
6. **Keep business rules aligned with the approved baseline.** Requirements changes must be reviewed and reflected in the source-of-truth documents.
7. **Avoid premature infrastructure.** Introduce optional infrastructure such as Redis/BullMQ only when a planned feature needs it.
8. **Keep REST and PostgreSQL authoritative.** Real-time events improve responsiveness but must not become the only source of order or notification state.

## 3. Approved milestone overview

The owner-approved sequence is M0 for Design, followed by M1-M8 for implementation and release. M0 resolves the remaining implementation-level design values before build work begins.

| ID | Milestone | Main outcome | Primary stakeholders |
|---|---|---|---|
| M0 | Design decisions baseline | Resolve cross-cutting architecture, data, auth, order-state, and API conventions; plan just-in-time wireframes | All |
| M1 | Platform foundation | Runnable apps, database, CI, authentication/authorization foundation, seed data, and persistent in-app notification capability | All |
| M2 | First end-to-end workflow | A customer places a COD order, restaurant accepts it, admin manually assigns a partner, and partner completes delivery | All |
| M3 | Marketplace onboarding and account operations | Restaurants and delivery partners apply and are approved; restaurant profile/menu/availability and account requests are supported | Restaurant, Delivery partner, Admin, Customer |
| M4 | Complete customer discovery and checkout | Customers manage addresses, discover serviceable restaurants, manage a valid cart, and place COD orders | Customer, Restaurant |
| M5 | Restaurant order lifecycle and deadline processing | Restaurant order handling, cancellation rules, durable in-app notifications, and reliable five-minute response expiry | Customer, Restaurant, Admin |
| M6 | Delivery operations and assignment controls | Partner delivery workflow and robust admin manual assignment/exception handling | Delivery partner, Admin, Customer |
| M7 | Automated dispatch and real-time communications | Sequential delivery offers, two-minute expiry, Socket.IO updates, browser push, and dashboard sound alerts | All |
| M8 | Stabilization and release | MVP acceptance coverage, security/regression checks, deployment, backups, and operational readiness | All |

M2 deliberately uses seeded/controlled approved accounts and a minimal dataset so that the first complete workflow can be demonstrated before all self-service onboarding and management screens are finished. It is a thin vertical slice, not a substitute for the remaining MVP scope.

## 4. Milestone details

### M0 — Design decisions baseline

**Objective:** Resolve the cross-cutting design decisions required to begin implementation. Avoid designing every screen in detail before its feature is scheduled.

**Deliverables:**

- Order state machine, including allowed transitions, rejected transitions, cancellation boundaries, and timeout behavior.
- Core ERD and ownership/relationship model for users, roles, restaurants, menus, orders, delivery assignments, and notifications.
- Authentication and session design, including OTP attempt handling and browser session security.
- Role/resource authorization matrix.
- REST API conventions, error format, pagination conventions where needed, and Socket.IO event/room authorization conventions.
- Architecture and module boundaries for the modular monolith.
- Implement D29 with D39-D40: straight-line PostGIS shortlist followed by self-hosted OSRM road routing; cache stable address-pair results for 24 hours with the approved invalidation rules.
- Implement D35 with D42: capture partner location on going online, refresh every 30 seconds, and exclude locations stale for more than 120 seconds.
- Implement D36: marking a COD order Delivered confirms full cash collection by the partner.
- Non-functional requirements and an initial test strategy.
- Concise architecture decision records for material choices.

**Approved decisions:** D29-D43 in [Project Tracker](../project-tracker.md). The owner answered Q8, Q12, Q14, Q15, and Q17 on 17 December 2026. The [M0 Design Proposal](../design/m0-design-proposal.md) incorporates those values and awaits review as a complete Design baseline.

**Wireframes:** Create the relevant stakeholder screens just in time, at the start of each milestone, and review them before implementing that milestone. M0 should establish the main journey and navigation concepts, not require detailed wireframes for every screen.

**Exit criteria:**

- Approved cross-cutting decisions are documented; no M0 numeric/provider questions remain open.
- Core data ownership, role permissions, and order transitions are clear enough to implement.
- The first end-to-end workflow is specified.
- The owner has reviewed the design decisions baseline.

### M1 — Platform foundation

**Objective:** Establish a runnable development foundation and shared capabilities required by all stakeholder journeys.

**Scope:**

- Repository and application structure for the Next.js frontend and NestJS backend.
- Local development environment and PostgreSQL/PostGIS setup.
- Database migrations, environment configuration, and repeatable seed scripts.
- CI checks for formatting/linting, type checking, tests, and builds.
- Shared application shell and role-specific route/layout boundaries.
- OTP sign-in and session handling based on the approved design.
- Implement email OTP for the MVP. Phone OTP is deferred beyond MVP (D37); do not include it in MVP acceptance scope.
- Backend role and resource authorization foundations.
- Persistent in-app notification table/model and notification module/API foundation. Later milestones use this capability; browser push is not part of M1.
- Common validation, error handling, structured logging, and health checks.

**Primary stakeholders:** All.

**Exit criteria:**

- Frontend and backend run locally using documented steps.
- Database migrations can be applied to a clean development database.
- Seed scripts create repeatable test accounts and records for each relevant role.
- CI runs successfully on the project workflow.
- Email OTP sign-in works for MVP; phone OTP is not included.
- Protected routes and APIs enforce role/resource access; negative authorization tests pass.
- In-app notifications can be persisted and retrieved through the backend.

**Deferred scope:** Phone OTP is outside the MVP by D37. Reconsider it in a later phase after provider and applicable DLT prerequisites are known.

### M2 — First end-to-end workflow

**Objective:** Prove the core marketplace value with the smallest complete customer-to-doorstep journey.

**Scope:**

- Use seeded, approved customer, restaurant, and delivery-partner accounts.
- Use a minimal seeded restaurant/menu dataset and a controlled serviceable test address.
- Customer browses the minimal restaurant/menu experience and places a COD order.
- Persist the order and its agreed subtotal/fee/total breakdown.
- Restaurant receives and accepts the order through a minimal dashboard.
- Admin views the order and manually assigns an approved delivery partner.
- Protect manual assignment against duplicate requests, double-clicks, and concurrent assignment attempts by multiple admins.
- Delivery partner views the assignment, confirms pickup, then marks the COD delivery complete while confirming full cash collection (D36).
- Customer can retrieve the order's status milestones.
- Use REST polling/refetch for status refresh; PostgreSQL remains the source of truth.
- Persist relevant in-app notifications using the M1 notification foundation.

**Primary stakeholders:** All.

**Purpose of the thin slice:** Demonstrate one successful order without waiting for all onboarding, menu-management, exception, or automated-dispatch features. Use the slice to validate module boundaries and integration contracts.

**Exit criteria:**

- A seeded customer can place a COD order and the order is persisted once.
- A seeded restaurant can accept the order.
- Admin can assign one partner; duplicate/concurrent assignment attempts cannot assign multiple partners.
- The assigned partner can confirm pickup and delivery, including full COD cash collection at completion.
- Customer can retrieve the final Delivered status through REST.
- The core journey is demonstrated end to end and its automated tests pass.

### M3 — Marketplace onboarding and account operations

**Objective:** Replace seeded-only participation with the approved MVP onboarding and account-management capabilities.

**Scope:**

- Restaurant application, profile management, and admin approve/reject workflow.
- Restaurant weekly opening hours and manual pause/close controls.
- Restaurant menu/category/item management, prices, and item availability.
- Restaurant preparation estimate.
- Delivery-partner application with complete profile/contact details and admin approve/reject workflow.
- Delivery-partner profile and online/available status controls, according to the approved design.
- Customer profile/account controls needed to submit an account and associated-data deletion request.
- Record account deletion requests and apply D30: remove or anonymize personal data and retain necessary order/financial records for 6 months after processing the request.
- Admin views for application review and the relevant marketplace records.

**Primary stakeholders:** Restaurant, Delivery partner, Admin, Customer.

**Exit criteria:**

- Pending restaurants are not discoverable; only approved restaurants can become available.
- Restaurants can manage only their own profile, hours, menu, and item availability.
- Pending delivery partners cannot receive offers.
- Admin approval/rejection actions are authorized and audited as designed.
- A customer can submit an account/data deletion request and the request is recorded.
- Relevant acceptance examples pass: A6, A7, A21, A22, and A23.

### M4 — Complete customer discovery and checkout

**Objective:** Expand the thin M2 ordering path into the complete approved customer discovery, cart, and checkout experience.

**Scope:**

- Customer profile and delivery-address management.
- Restaurant discovery based on approval, operating status, selected address, and serviceability.
- Restaurant details and menu browsing.
- Serviceability using the approved configurable radius, straight-line shortlist, and estimated road routing/cache approach (D29, D34).
- Single-restaurant cart and no minimum order value.
- Item availability validation and checkout blocking when a cart item is unavailable.
- Price revalidation at checkout and customer confirmation when the total changes.
- COD checkout with the approved 10% restaurant commission, ₹20 delivery fee, and ₹10 platform fee.
- Tax-inclusive menu price display without a separate tax line, consistent with the approved MVP assumption.
- Order creation with duplicate-request/idempotency protection.
- Customer order history and order detail/status retrieval.

**Primary stakeholders:** Customer, Restaurant.

**Dependencies:** M1–M3 and the routing/serviceability decisions from M0.

**Exit criteria:**

- Customers see only approved, available restaurants serving their selected address.
- Serviceability follows the approved distance/radius rule.
- A cart cannot contain items from multiple restaurants.
- No minimum order value is enforced.
- Unavailable items and changed prices are handled according to the approved rules.
- Displayed COD totals match persisted order amounts.
- Relevant acceptance examples pass: A4, A5, A8, A9, and A24–A27. A8 and A9 are also exercised in the M2 thin slice.

### M5 — Restaurant order lifecycle and deadline processing

**Objective:** Complete restaurant order processing and implement reliable, persisted deadline handling once for reuse by later workflows.

**Scope:**

- Restaurant order inbox and order detail.
- New-order in-app notification using the persistent M1 notification module.
- Accept/reject actions and preparation progress updates.
- Five-minute restaurant response deadline.
- Persist the deadline (for example, an `expires_at` timestamp) in PostgreSQL when the response window begins.
- Use a scheduled NestJS sweep with conditional database updates to expire unanswered orders.
- Check the deadline when a response arrives so a late accept/reject cannot succeed merely because the scheduled sweep has not run yet.
- Cancel unanswered orders and notify the customer according to the approved rule.
- Customer cancellation before restaurant acceptance; operations-only cancellation after acceptance.
- Customer and restaurant order status/timeline retrieval through REST polling/refetch.

**Primary stakeholders:** Customer, Restaurant, Admin.

**Dependencies:** M1–M4.

**Exit criteria:**

- Restaurant users can access and act only on their own orders.
- Valid accept/reject/preparation transitions update the order consistently.
- An unanswered order expires after the approved five-minute response window, including when the scheduler is delayed.
- A late response cannot revive an expired order.
- Customer cancellation is immediate before acceptance and refused after acceptance; operations can handle later cancellation.
- Required in-app notifications are persisted and retrievable.
- Relevant acceptance examples pass: A10–A13.

### M6 — Delivery operations and assignment controls

**Objective:** Complete delivery-partner operations and make manual assignment safe for normal operational use.

**Scope:**

- Admin order operations view and manual assignment workflow.
- Partner view of assigned delivery, pickup/drop-off details, and delivery status.
- Partner acceptance/assignment confirmation as defined in M0.
- Pickup confirmation and delivery completion.
- Customer-facing status-only delivery tracking; live partner map tracking remains deferred.
- Assignment transaction/conditional update and database protection so two admins, retries, or double-clicks cannot assign the same order to multiple partners.
- Assignment audit/history and operational exception handling.
- Manual assignment fallback behavior for orders that cannot be automatically dispatched in M7.
- REST polling/refetch for status changes.

**Primary stakeholders:** Delivery partner, Admin, Customer, Restaurant.

**Dependencies:** M2 and M5; full onboarding and availability behavior from M3.

**Exit criteria:**

- Admin can manually assign an eligible approved partner.
- Concurrent or repeated assignment attempts cannot create conflicting assignments.
- A partner can view only deliveries assigned to them.
- Partner pickup and delivery actions enforce valid state transitions.
- Customer can follow status milestones through Delivered; no live location map is exposed.
- Manual assignment and exception handling are covered by automated tests.

### M7 — Automated dispatch and real-time communications

**Objective:** Automate delivery offers and add real-time/push communication without making transient events the source of truth.

**Scope:**

- Determine eligible partners using the approved service area, approval, online/available status, and D35 location-freshness rules.
- Offer delivery sequentially to the nearest eligible partner, up to five unique partners or the entire eligible pool when fewer than five exist.
- Persist each offer deadline in PostgreSQL (for example, `expires_at`).
- Reuse the deadline-processing pattern introduced in M5: scheduled expiry sweep with conditional updates and deadline checks on late acceptance.
- Each delivery offer expires after two minutes.
- A decline or expiry advances to the next eligible partner without offering to the same partner twice for the order.
- Prevent late, duplicate, or concurrent acceptances from assigning an order incorrectly.
- When the eligible pool is exhausted or the offer limit is reached without acceptance, move the order to manual admin assignment and notify admin.
- Introduce Socket.IO for order and delivery status events, with authorized rooms/membership.
- Add browser push notifications for restaurant and delivery dashboards when permission is granted.
- Add sound alerts while the relevant dashboard is open.
- Keep persistent in-app notifications available if push is unavailable or permission is denied.
- Continue to use REST/DB for initial loading, reconciliation, and recovery after reconnect; Socket.IO is a delivery mechanism, not the authoritative record.

**Primary stakeholders:** All.

**Dependencies:** M0–M6, including the approved partner-location source/freshness decision.

**Exit criteria:**

- Eligible partners receive offers one at a time in the required order.
- Expired/declined offers advance without duplicate partner offers.
- Late or concurrent acceptance cannot claim an expired or already-assigned order.
- Exhausted offers move to manual admin assignment and notify admin.
- Browser push and dashboard sound behavior follow the approved permission rules.
- Clients recover missed updates by fetching current state through REST.
- Relevant acceptance examples pass: A14–A18 and A28. A18 is also exercised in the M2/M6 delivery workflow.

### M8 — Stabilization and release

**Objective:** Verify the MVP as an integrated product and prepare repeatable deployment and basic operations.

**Scope:**

- End-to-end regression across all four stakeholder journeys.
- Full acceptance-example coverage and defect resolution.
- Security and authorization review.
- Input validation, rate limits, secrets/configuration review, and dependency checks.
- Performance checks against D41: 100 concurrent active sessions, 10 order placements per minute for 15 minutes, and app-only p95 below 1 second; report external-provider latency separately.
- Production deployment configuration and CI/CD.
- Database backup and restore verification.
- Health checks, basic logging/monitoring, and error reporting.
- Release notes, known limitations, rollback procedure, and operator runbook.
- Verify all MVP capabilities in the release environment; document any owner-approved limitation explicitly.

**Primary stakeholders:** All.

**Exit criteria:**

- All applicable acceptance examples A1–A29 pass in CI and the release verification environment.
- No unresolved release-blocking security or data-integrity defects remain.
- Core customer-to-delivery workflow passes in the release environment.
- Backup/restore and rollback procedures have been checked.
- Phone OTP is excluded from the MVP; any later addition requires a separate scope decision.
- Owner reviews and approves the release.

## 5. Cross-cutting work

These activities are not isolated to one milestone. Include them in every relevant feature slice:

| Area | Expected practice |
|---|---|
| Authorization | Enforce permissions on the backend for every protected operation and resource. |
| Data integrity | Use database constraints/transactions and protect against duplicate or concurrent actions. |
| Testing | Add unit, API/integration, and relevant end-to-end tests with each slice. |
| Test data | Maintain repeatable seed scripts and realistic test fixtures for every slice; do not depend on manually prepared local data. |
| UX and accessibility | Handle loading, empty, validation, error, and success states; verify responsive layouts. |
| Security | Validate input, protect secrets, rate-limit sensitive operations, and avoid exposing private data. |
| Observability | Log important operational events without logging OTPs, secrets, or unnecessary personal data. |
| Documentation | Update API/design notes and user-facing setup instructions when behavior changes. |
| Deployment readiness | Keep local, test, and production configuration separate; make changes deployable and reversible. |

## 6. Acceptance-example traceability

Every approved acceptance example must map to at least one automated test. A milestone is complete only when the examples assigned to that milestone pass in CI. M8 runs the full A1–A29 regression suite.

| Acceptance example | Delivery milestone(s) | Coverage |
|---|---|---|
| A1–A3 | M1, M8 | OTP issue, expiry, and send limits |
| A29 | M1, M8 | Fifth incorrect verification invalidates the OTP challenge |
| A4–A5 | M4, M8 | Restaurant serviceability by selected address |
| A6–A7 | M3, M4, M8 | Restaurant hours/availability and pending-approval visibility |
| A8–A9 | M2, M4, M8 | COD total, commission/fees, and idempotent order creation |
| A10–A13 | M5, M8 | Restaurant response expiry, rejection, and cancellation rules |
| A14–A17 | M7, M8 | Sequential offers, expiry progression, exhaustion, and late acceptance |
| A18 | M2, M6, M8 | Pickup/delivery completion and customer status-only tracking |
| A19–A20 | M1, M8 | Customer order isolation and restaurant ownership authorization |
| A21–A22 | M3, M7, M8 | Pending partner eligibility and restaurant approval |
| A23 | M3, M8 | Account deletion request recording |
| A24–A27 | M4, M8 | Single-restaurant cart, no minimum, availability, and price revalidation |
| A28 | M7, M8 | Browser push, in-app fallback, and dashboard sound alerts |

The milestone mapping is a delivery/test-planning aid; it does not change the meaning or expected result of any approved acceptance example. If implementation reveals a gap in an example, update the requirements baseline only through an explicit owner-approved change.

## 7. Estimation and scheduling

**No calendar dates are assigned.** The owner approved estimating milestones after M0, when design decisions and available development time are clearer.

After M0 is approved:

- Assign each implementation milestone M1–M8 a relative size: **S, M, or L**.
- Give each milestone a timebox, even if it is expressed as a range rather than calendar dates.
- Break milestones into small, independently testable features/tasks.
- Record dependencies and identify tasks that can be done independently.
- Estimate effort based on the selected implementation, integration choices, and the owner's available time.
- Reorder or split milestones if a smaller end-to-end increment provides earlier validation.
- Track actual progress and revise estimates rather than treating early estimates as commitments.

Use one consistent sizing convention after M0 (for example, S = up to one week, M = one to two weeks, L = two to four weeks of focused solo-development effort). These are planning bands, not promises; adjust them if the owner's actual capacity or design complexity differs.

## 8. Design baseline review

The owner-approved values for Q8, Q12, Q14, Q15, and Q17 are recorded as D39-D43. Review the [M0 Design Proposal](../design/m0-design-proposal.md) for the state machine, data model, session/security approach, authorization matrix, APIs, and module boundaries. The M0 phase gate remains open until the owner approves that complete design baseline.

Geocoding and visible map rendering are not selected by D39; decide them before implementing a milestone that depends on them. Recheck current versions, provider terms/prices, OSM coverage, and licensing/attribution obligations at implementation time.

Admin reporting and product-scope choices have owner decisions recorded in D30-D38. They are not open plan questions.

## 9. Change control and review

This published plan is governed by the approved Requirements baseline. Material scope or sequence changes require owner review and an update to this plan.

When a requirement or product decision changes:

1. Update the source-of-truth requirement/decision document first.
2. Identify affected milestones, dependencies, acceptance examples, and design artifacts.
3. Revise this plan and record the reason for the change.
4. Do not silently add deferred features to the MVP.

The [Milestone & Feature Delivery Plan](milestone-feature-delivery-plan.md) is the source of truth for implementation sequencing. The technology-stack implementation sequence is a technology-oriented reference and must not become a competing schedule.

## 10. Related documents

- [Project Overview](../project-overview.md)
- [Project Tracker](../project-tracker.md)
- [MVP Features](../mvp-features.md)
- [Deferred Features](../deferred-features.md)
- [Acceptance Examples](../acceptance-examples.md)
- [Technology Stack](../technology-stack.md)
- [SDLC Lifecycle Guide](../SDLC%20Lifecycle%20Guide.md)

---

**Publication record:** Owner approved the M0-M8 sequence and scope on 16 December 2026. Estimates and calendar dates remain intentionally unset until after M0.
