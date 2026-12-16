# BiteFlow Milestone & Feature Delivery Plan

**Author:** Vedant Otari  
**Version:** 0.2  
**Last updated:** 16 December 2026  
**Status:** Draft — pending owner review

> This is an initial delivery proposal based on the approved Requirements baseline. It is not an implementation commitment. Review and revise the milestones, scope, and sequence before treating this plan as approved.

## Changes in v0.2

- Reworked the roadmap into M0–M8 and made M2 the first thin, end-to-end vertical slice.
- Moved persistent in-app notification storage/module into M1; browser push and sound alerts remain in M7.
- Centralized persisted deadline processing for the five-minute restaurant response window in M5 and reused the mechanism for two-minute delivery offers in M7.
- Clarified REST polling/refetch as the interim update mechanism before Socket.IO is introduced in M7.
- Added protection against duplicate and concurrent manual delivery assignment.
- Added acceptance-example traceability for A1–A28, seed-data expectations, and open review notes.
- Added design questions for serviceability cost/latency, partner location freshness, and COD delivery confirmation.
- Clarified that the delivery plan controls implementation sequencing and that admin reporting is not confirmed MVP scope.

## 1. Purpose

This document proposes how BiteFlow's approved MVP requirements can be delivered in manageable milestones.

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

## 3. Proposed milestone overview

The following sequence is provisional until the owner reviews this draft. M0 is a design milestone; M1–M8 are implementation and release milestones.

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

**Proposed deliverables:**

- Order state machine, including allowed transitions, rejected transitions, cancellation boundaries, and timeout behavior.
- Core ERD and ownership/relationship model for users, roles, restaurants, menus, orders, delivery assignments, and notifications.
- Authentication and session design, including OTP attempt handling and browser session security.
- Role/resource authorization matrix.
- REST API conventions, error format, pagination conventions where needed, and Socket.IO event/room authorization conventions.
- Architecture and module boundaries for the modular monolith.
- Decisions for routing provider and serviceability strategy, including cost, latency, straight-line prefiltering, and caching considerations.
- Design decision for the source and freshness of delivery-partner location used to determine the nearest eligible partner.
- Design decision for what evidence confirms COD cash collection at delivery completion. Do not infer or add a separate confirmation behavior before this decision is made.
- Non-functional requirements and an initial test strategy.
- Concise architecture decision records for material choices.

**Design questions to resolve:** Q8–Q16 in [Project Tracker](../project-tracker.md).

**Wireframes:** Create the relevant stakeholder screens just in time, at the start of each milestone, and review them before implementing that milestone. M0 should establish the main journey and navigation concepts, not require detailed wireframes for every screen.

**Exit criteria:**

- Cross-cutting design questions have documented decisions or explicit MVP deferrals.
- Core data ownership, role permissions, and order transitions are clear enough to implement.
- The first end-to-end workflow is specified.
- The owner has reviewed the design decisions baseline.

### M1 — Platform foundation

**Objective:** Establish a runnable development foundation and shared capabilities required by all stakeholder journeys.

**Proposed scope:**

- Repository and application structure for the Next.js frontend and NestJS backend.
- Local development environment and PostgreSQL/PostGIS setup.
- Database migrations, environment configuration, and repeatable seed scripts.
- CI checks for formatting/linting, type checking, tests, and builds.
- Shared application shell and role-specific route/layout boundaries.
- OTP sign-in and session handling based on the approved design.
- Implement email OTP first. Keep phone OTP behind a configuration/feature flag until the SMS provider and applicable India DLT sender/template prerequisites are completed.
- Backend role and resource authorization foundations.
- Persistent in-app notification table/model and notification module/API foundation. Later milestones use this capability; browser push is not part of M1.
- Common validation, error handling, structured logging, and health checks.

**Primary stakeholders:** All.

**Exit criteria:**

- Frontend and backend run locally using documented steps.
- Database migrations can be applied to a clean development database.
- Seed scripts create repeatable test accounts and records for each relevant role.
- CI runs successfully on the project workflow.
- Email OTP sign-in works; phone OTP remains safely disabled until its provider/DLT prerequisites are met.
- Protected routes and APIs enforce role/resource access; negative authorization tests pass.
- In-app notifications can be persisted and retrieved through the backend.

**Risk/dependency:** The approved authentication requirement allows either email or phone. Email OTP is the first implementation path. Do not claim the phone path is production-ready until its SMS/DLT prerequisites are met. If those prerequisites cannot be met for the intended release, obtain an explicit owner decision rather than silently narrowing the approved requirement.

### M2 — First end-to-end workflow

**Objective:** Prove the core marketplace value with the smallest complete customer-to-doorstep journey.

**Proposed scope:**

- Use seeded, approved customer, restaurant, and delivery-partner accounts.
- Use a minimal seeded restaurant/menu dataset and a controlled serviceable test address.
- Customer browses the minimal restaurant/menu experience and places a COD order.
- Persist the order and its agreed subtotal/fee/total breakdown.
- Restaurant receives and accepts the order through a minimal dashboard.
- Admin views the order and manually assigns an approved delivery partner.
- Protect manual assignment against duplicate requests, double-clicks, and concurrent assignment attempts by multiple admins.
- Delivery partner views the assignment, confirms pickup, and marks the delivery complete.
- Customer can retrieve the order's status milestones.
- Use REST polling/refetch for status refresh; PostgreSQL remains the source of truth.
- Persist relevant in-app notifications using the M1 notification foundation.

**Primary stakeholders:** All.

**Purpose of the thin slice:** Demonstrate one successful order without waiting for all onboarding, menu-management, exception, or automated-dispatch features. Use the slice to validate module boundaries and integration contracts.

**Exit criteria:**

- A seeded customer can place a COD order and the order is persisted once.
- A seeded restaurant can accept the order.
- Admin can assign one partner; duplicate/concurrent assignment attempts cannot assign multiple partners.
- The assigned partner can confirm pickup and delivery.
- Customer can retrieve the final Delivered status through REST.
- The core journey is demonstrated end to end and its automated tests pass.

### M3 — Marketplace onboarding and account operations

**Objective:** Replace seeded-only participation with the approved MVP onboarding and account-management capabilities.

**Proposed scope:**

- Restaurant application, profile management, and admin approve/reject workflow.
- Restaurant weekly opening hours and manual pause/close controls.
- Restaurant menu/category/item management, prices, and item availability.
- Restaurant preparation estimate.
- Delivery-partner application with complete profile/contact details and admin approve/reject workflow.
- Delivery-partner profile and online/available status controls, according to the approved design.
- Customer profile/account controls needed to submit an account and associated-data deletion request.
- Record account deletion requests. Retention, anonymization, and processing rules remain subject to Q9; do not invent a retention period.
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

**Proposed scope:**

- Customer profile and delivery-address management.
- Restaurant discovery based on approval, operating status, selected address, and serviceability.
- Restaurant details and menu browsing.
- Serviceability using the approved configurable radius and estimated road-distance approach.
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

**Proposed scope:**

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

**Proposed scope:**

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

**Proposed scope:**

- Determine eligible partners using the approved service area, approval, online/available status, and location-freshness rules.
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

**Proposed scope:**

- End-to-end regression across all four stakeholder journeys.
- Full acceptance-example coverage and defect resolution.
- Security and authorization review.
- Input validation, rate limits, secrets/configuration review, and dependency checks.
- Performance checks against the agreed test-scale assumptions.
- Production deployment configuration and CI/CD.
- Database backup and restore verification.
- Health checks, basic logging/monitoring, and error reporting.
- Release notes, known limitations, rollback procedure, and operator runbook.
- Verify all MVP capabilities in the release environment; document any owner-approved limitation explicitly.

**Primary stakeholders:** All.

**Exit criteria:**

- All applicable acceptance examples A1–A28 pass in CI and the release verification environment.
- No unresolved release-blocking security or data-integrity defects remain.
- Core customer-to-delivery workflow passes in the release environment.
- Backup/restore and rollback procedures have been checked.
- Phone OTP is enabled only when its provider/DLT prerequisites are satisfied; any deviation from the approved email-or-phone requirement has an explicit owner decision.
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

Every approved acceptance example must map to at least one automated test. A milestone is complete only when the examples assigned to that milestone pass in CI. M8 runs the full A1–A28 regression suite.

| Acceptance example | Delivery milestone(s) | Coverage |
|---|---|---|
| A1–A3 | M1, M8 | OTP issue, expiry, and send limits |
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

**No calendar dates are assigned in this draft.** The milestone sequence and dependencies can be reviewed now, but reliable estimates depend on the M0 design decisions and the owner's available development time.

After M0 is approved:

- Assign each implementation milestone M1–M8 a relative size: **S, M, or L**.
- Give each milestone a timebox, even if it is expressed as a range rather than calendar dates.
- Break milestones into small, independently testable features/tasks.
- Record dependencies and identify tasks that can be done independently.
- Estimate effort based on the selected implementation, integration choices, and the owner's available time.
- Reorder or split milestones if a smaller end-to-end increment provides earlier validation.
- Track actual progress and revise estimates rather than treating early estimates as commitments.

Use one consistent sizing convention after M0 (for example, S = up to one week, M = one to two weeks, L = two to four weeks of focused solo-development effort). These are planning bands, not promises; adjust them if the owner's actual capacity or design complexity differs.

## 8. Open review notes

These items require owner review or confirmation. They do not silently add features to the MVP.

1. **Admin reporting:** `technology-stack.md` section 14 mentions admin reporting with Recharts, but admin reporting is not listed in the approved `mvp-features.md`. It is excluded from this plan and marked post-MVP / pending owner decision in the technology reference.
2. **Phone OTP dependency:** The MVP allows email or phone OTP. Email OTP is the first implementation path; phone OTP depends on the SMS provider and applicable DLT prerequisites. Confirm the release approach if those prerequisites are unavailable.
3. **COD completion semantics:** D20 says the delivery partner collects the full customer amount. Q16 asks whether marking an order Delivered is sufficient evidence of cash collection or whether the design needs a separate confirmation. No new workflow is assumed here.
4. **Serviceability cost and latency:** Q8 selects the routing approach/provider; Q14 addresses shortlist, caching, and cost/latency strategy.
5. **Partner location freshness:** Q15 must define how a partner location is obtained and how stale location data affects eligibility/nearest-first ordering.

## 9. Change control and review

This plan is a draft and must be reviewed against the approved Requirements baseline.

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

**Review status:** Awaiting owner review. This document remains Draft until the owner approves the milestone sequence, scope, and planning assumptions.
