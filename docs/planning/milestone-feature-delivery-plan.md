# BiteFlow Milestone & Feature Delivery Plan

**Author:** Vedant Otari  
**Version:** 0.1  
**Last updated:** 15 December 2026  
**Status:** Draft — pending owner review

> This is an initial delivery proposal based on the approved Requirements baseline. It is not an implementation commitment. Review and revise the milestones, scope, and sequence before treating this plan as approved.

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

1. **Build shared foundations first.** Establish the application structure, database, authentication, authorization, validation, and CI before adding broad feature coverage.
2. **Deliver complete workflows.** Each milestone should leave behind a working, testable increment.
3. **Prioritize the core order journey.** Prove that a customer can place an order, a restaurant can process it, operations can arrange delivery, and a delivery partner can complete it.
4. **Start with manual operations where practical.** Use manual admin assignment before implementing automated delivery dispatch.
5. **Test continuously.** Add unit, API/integration, authorization, and end-to-end tests as the relevant behavior is built.
6. **Keep business rules aligned with the approved baseline.** Requirements changes must be reviewed and reflected in the source-of-truth documents.
7. **Avoid premature infrastructure.** Introduce optional infrastructure such as Redis/BullMQ only when a planned feature needs it.

## 3. Proposed milestone overview

The following order is provisional. Detailed task breakdown, technical dependencies, and estimates should be finalized after Design.

| ID | Milestone | Main outcome | Primary stakeholders |
|---|---|---|---|
| M0 | Design baseline | Implementation-ready architecture, data, API, authorization, and UI specifications | All |
| M1 | Platform foundation | Runnable frontend/backend foundation, database, CI, authentication, and role access | All |
| M2 | Marketplace onboarding | Approved restaurants and delivery partners can be onboarded and managed | Restaurant, Delivery partner, Admin |
| M3 | Customer discovery and checkout | A customer can find a serviceable restaurant and place a COD order | Customer, Admin |
| M4 | Restaurant order processing | A restaurant can receive, accept/reject, and prepare an order | Customer, Restaurant, Admin |
| M5 | First end-to-end delivery | Admin can manually assign a partner and the partner can complete delivery | Customer, Restaurant, Delivery partner, Admin |
| M6 | Operational automation | Sequential dispatch, expiry handling, real-time status updates, and notifications work | All |
| M7 | Stabilization and release | MVP passes release checks and is deployed with basic operational safeguards | All |

M0 is a design exit milestone, not a software delivery milestone. Build milestones M1–M7 begin only after the relevant design decisions are reviewed.

## 4. Milestone details

### M0 — Design baseline

**Objective:** Resolve the design decisions needed to implement the approved requirements without guessing important behavior.

**Proposed deliverables:**

- Architecture and module boundaries for the modular monolith.
- Order lifecycle/state machine, including allowed and rejected transitions.
- Database model and ERD.
- Role/resource authorization matrix.
- REST API contracts and Socket.IO event design.
- Main user journeys and wireframes for all four stakeholder interfaces.
- Integration decisions for OTP, maps/routing, email/push notifications, and file storage.
- Non-functional requirements and initial test strategy.
- Design decisions recorded in concise architecture decision records where useful.

**Design questions to resolve:** Q8–Q13 in [Project Tracker](../project-tracker.md).

**Exit criteria:**

- Required design questions have documented decisions or explicit MVP deferrals.
- The core order journey is specified end to end.
- Data ownership, role permissions, and critical state transitions are clear enough to build.
- The owner has reviewed the design baseline.

### M1 — Platform foundation

**Objective:** Establish a deployable development foundation and shared capabilities required by all stakeholder journeys.

**Proposed scope:**

- Repository and application structure for the Next.js frontend and NestJS backend.
- Local development environment and PostgreSQL/PostGIS setup.
- Database migrations and environment configuration.
- CI checks for formatting/linting, type checking, tests, and builds.
- Shared application shell and role-specific route/layout boundaries.
- OTP sign-in flow and session/token handling, based on the approved design.
- Backend role and resource authorization foundations.
- Common validation, error handling, logging, and health checks.

**Primary stakeholders:** All.

**Exit criteria:**

- Frontend and backend run locally using documented steps.
- Database migrations can be applied to a clean development database.
- CI runs successfully on the project workflow.
- A user can authenticate using the selected MVP method.
- Protected routes and APIs enforce role access; negative authorization tests pass.

### M2 — Marketplace onboarding

**Objective:** Make restaurants and delivery partners available to participate in the marketplace through controlled onboarding.

**Proposed scope:**

- Restaurant application and profile management.
- Restaurant admin review, approval, and rejection.
- Restaurant operating hours, pause/close controls, and menu/category/item management.
- Menu price and availability management.
- Delivery-partner application and profile/contact details.
- Delivery-partner admin review, approval, and rejection.
- Partner online/available status, subject to the designed rules.
- Private handling of any verification documents, if required by the approved design.

**Primary stakeholders:** Restaurant, Delivery partner, Admin.

**Relevant requirements:** Restaurant and partner onboarding/approval in [MVP Features](../mvp-features.md); acceptance examples A6, A7, A21, and A22.

**Exit criteria:**

- Pending restaurants are not discoverable by customers.
- Only approved restaurants can become available for ordering.
- Pending delivery partners cannot receive delivery offers.
- Approved restaurant users can manage only their own restaurant and menu.
- Admin approval actions are authorization-protected and tested.

### M3 — Customer discovery and checkout

**Objective:** Allow a customer to discover an eligible restaurant, create a valid cart, and place a COD order.

**Proposed scope:**

- Customer profile and delivery-address management.
- Restaurant discovery based on approval, operating status, selected address, and serviceability.
- Restaurant details and menu browsing.
- Single-restaurant cart.
- Item availability and price revalidation at checkout.
- Display of the confirmed COD total and applicable fees.
- Order creation with duplicate-request/idempotency protection.
- Initial customer order history/detail view.

**Primary stakeholders:** Customer, with Admin visibility as required.

**Relevant requirements:** Customer discovery, cart, checkout, fees, COD, and serviceability; acceptance examples A4–A9 and A24–A27.

**Dependencies:** M1 foundation and approved restaurant/menu data from M2. The routing approach from Q8 must be resolved in Design.

**Exit criteria:**

- Customers see only approved, available restaurants serving their selected address.
- A cart cannot contain items from multiple restaurants.
- Unavailable items and changed prices are handled according to the approved rules.
- A valid COD order is persisted exactly once, even if checkout is retried.
- The displayed order total matches the persisted order amounts.

### M4 — Restaurant order processing

**Objective:** Allow restaurants to process incoming orders and keep customers informed of the order outcome.

**Proposed scope:**

- Restaurant order inbox and order detail.
- New-order visibility and in-app notification.
- Accept/reject actions.
- Preparation progress and ready-for-pickup status.
- Five-minute restaurant response deadline and automatic expiry/cancellation.
- Customer order status and cancellation behavior before restaurant acceptance.
- Order history/status timeline for relevant roles.

**Primary stakeholders:** Restaurant, Customer, Admin.

**Relevant requirements:** Restaurant order handling and cancellation rules; acceptance examples A10–A13.

**Dependencies:** M1, M2, and M3.

**Exit criteria:**

- A restaurant can access and act only on its own orders.
- Valid accept/reject transitions update the order consistently.
- Unanswered orders expire according to the five-minute rule.
- Customer and restaurant receive the required status/notification updates.
- Customer cancellation is immediate before restaurant acceptance and refused afterward.

### M5 — First end-to-end delivery

**Objective:** Complete the first working customer-to-doorstep order journey using manual delivery assignment.

**Proposed scope:**

- Admin order operations view.
- Admin manual assignment of an approved delivery partner.
- Partner view of assigned delivery and pickup/drop-off details.
- Partner acceptance/assignment confirmation as defined in Design.
- Pickup confirmation and delivery completion.
- Customer-facing status-only delivery tracking.
- Order and delivery status history.
- Basic exception handling for assignment and delivery operations.

**Primary stakeholders:** Customer, Restaurant, Delivery partner, Admin.

**Dependencies:** M1–M4.

**Exit criteria:**

- Admin can assign an eligible approved partner to an order.
- A partner can view only deliveries assigned to them.
- Partner pickup and delivery actions enforce valid state transitions.
- Customer can follow status milestones through Delivered.
- A complete COD order can be demonstrated end to end without automated dispatch.

**Milestone significance:** This is the first complete vertical slice of BiteFlow. It proves the core marketplace workflow before dispatch automation is added.

### M6 — Operational automation

**Objective:** Reduce manual operations and make order coordination timely and observable.

**Proposed scope:**

- Sequential delivery-partner offers, nearest eligible partner first.
- Up to five unique eligible partners, or the full eligible pool if fewer than five exist.
- Two-minute offer expiry and rejection/expiry progression.
- Late acceptance protection and duplicate/concurrent assignment protection.
- Manual admin assignment fallback and admin notification.
- Persistent in-app notifications.
- Browser push notifications for restaurant and delivery dashboards, subject to permission.
- Sound alerts while the relevant dashboard is open.
- Real-time order and delivery status updates.
- Persistent deadline processing for the five-minute restaurant response and two-minute delivery offer windows.

**Primary stakeholders:** All.

**Relevant requirements:** Dispatch and notification rules; acceptance examples A14–A18 and A28.

**Dependencies:** M5's manually operated workflow must already work. Deadline persistence and concurrency behavior must be designed and tested.

**Exit criteria:**

- Eligible partners receive offers one at a time in the specified order.
- An expired or declined offer advances to the next eligible partner without re-offering to the same partner for that order.
- Late or concurrent acceptance cannot incorrectly assign an expired or already-assigned order.
- Exhausted partner offers move the order to manual admin assignment and notify admin.
- In-app notifications remain the durable notification record; real-time delivery is not the only source of truth.
- Status updates recover correctly after a client reconnects or misses a real-time event.

### M7 — Stabilization and release

**Objective:** Verify the MVP as an integrated product and prepare a repeatable deployment and basic operating process.

**Proposed scope:**

- End-to-end regression across all four stakeholder journeys.
- Acceptance-example coverage and defect resolution.
- Security and authorization review.
- Input validation, rate limits, secrets/configuration review, and dependency checks.
- Performance checks against the agreed test-scale assumptions.
- Production deployment configuration and CI/CD.
- Database backup and restore verification.
- Health checks, basic logging/monitoring, and error reporting.
- Release notes, known limitations, rollback procedure, and operator runbook.

**Primary stakeholders:** All.

**Exit criteria:**

- Critical MVP acceptance examples pass.
- No unresolved release-blocking security or data-integrity defects remain.
- Core customer-to-delivery workflow passes in the release environment.
- Backup/restore and rollback procedures have been checked.
- Owner reviews and approves the release.

## 5. Cross-cutting work

These activities are not isolated to one milestone. Include them in every relevant feature slice:

| Area | Expected practice |
|---|---|
| Authorization | Enforce permissions on the backend for every protected operation and resource. |
| Data integrity | Use database constraints/transactions and protect against duplicate or concurrent actions. |
| Testing | Add unit, API/integration, and relevant end-to-end tests with each slice. |
| UX and accessibility | Handle loading, empty, validation, error, and success states; verify responsive layouts. |
| Security | Validate input, protect secrets, rate-limit sensitive operations, and avoid exposing private data. |
| Observability | Log important operational events without logging OTPs, secrets, or unnecessary personal data. |
| Documentation | Update API/design notes and user-facing setup instructions when behavior changes. |
| Deployment readiness | Keep local, test, and production configuration separate; make changes deployable and reversible. |

## 6. Recommended implementation method

Use a **vertical-slice, incremental approach**, not a strict stakeholder-by-stakeholder sequence and not a broad feature-by-feature sequence across all roles.

Recommended first complete workflow:

1. Customer places a COD order.
2. Restaurant receives and accepts the order.
3. Admin manually assigns an approved delivery partner.
4. Delivery partner confirms pickup and marks the order delivered.
5. Customer sees the order's status milestones throughout the journey.

Build the frontend, backend, database behavior, permissions, and tests needed for each step. Once this manually operated path works, expand it with automated dispatch, deadlines, push notifications, and additional operational handling.

## 7. Estimation and scheduling

**No calendar dates or effort estimates are assigned in this draft.**

The project is currently entering Design. Reliable estimates depend on decisions about routing, data retention, account recovery, roles, non-functional requirements, and nationwide service zones (Q8–Q13), plus the resulting architecture and API design.

After Design review:

- Break each milestone into small, independently testable features/tasks.
- Record dependencies and identify tasks that can be done independently.
- Estimate effort based on the selected implementation and the owner's available time.
- Reorder or split milestones if a smaller end-to-end increment provides earlier validation.
- Track actual progress and revise estimates rather than treating early estimates as commitments.

## 8. Change control and review

This plan is a draft and must be reviewed against the approved requirements baseline.

When a requirement or product decision changes:

1. Update the source-of-truth requirement/decision document first.
2. Identify affected milestones, dependencies, acceptance examples, and design artifacts.
3. Revise this plan and record the reason for the change.
4. Do not silently add deferred features to the MVP.

## 9. Related documents

- [Project Overview](../project-overview.md)
- [Project Tracker](../project-tracker.md)
- [MVP Features](../mvp-features.md)
- [Deferred Features](../deferred-features.md)
- [Acceptance Examples](../acceptance-examples.md)
- [Technology Stack](../technology-stack.md)
- [SDLC Lifecycle Guide](../SDLC%20Lifecycle%20Guide.md)

---

**Review status:** Awaiting owner review. This document remains Draft until the owner approves the milestone sequence and scope.
