# M0 Architecture Decision Records

**Status:** Proposed baseline for owner review.
**Related:** [M0 Design Proposal](m0-design-proposal.md), [Project Tracker](../project-tracker.md).

The accepted records below repeat owner decisions D39-D43 for design traceability. The proposed records are technical recommendations only; the owner approves or requests revisions to them as part of the M0 Design baseline.

## Accepted owner decisions

### ADR-001 — Routing engine: self-hosted OSRM with OSM data

**Status:** Accepted by owner as D39.

Use OSRM backed by OpenStreetMap road data for MVP estimated road-distance and matrix queries. BiteFlow operates the routing service. This does not select a geocoding or map-display provider. Before implementation, review attribution/licensing obligations and verify coverage for representative Indian addresses.

### ADR-002 — Stable route cache: 24 hours

**Status:** Accepted by owner as D40.

Cache stable restaurant/customer address-pair serviceability results for 24 hours. Invalidate on endpoint-coordinate, route-profile, or road-data-version changes. Do not persist results for changing delivery-partner GPS coordinates.

### ADR-003 — Performance test scale

**Status:** Accepted by owner as D41.

Test 100 concurrent active sessions and 10 order placements per minute for 15 minutes. Target p95 below 1 second for application endpoints, measuring external-provider latency separately. Use a representative fixture of 100 restaurants, 5,000 menu items, 500 available partners, and 100,000 historical orders.

### ADR-004 — Delivery-partner location freshness

**Status:** Accepted by owner as D42.

While online, refresh partner location every 30 seconds. Treat it as stale after 120 seconds without a successful update and exclude the partner from new offers until refreshed.

### ADR-005 — Email OTP verification attempts

**Status:** Accepted by owner as D43.

Allow five incorrect verifications per issued email OTP. Invalidate the code after the fifth failure. Existing 10-minute expiry and three-sends-per-15-minutes rules remain in effect.

## Proposed technical decisions for the Design baseline

### ADR-006 — Separate order and delivery state machines

**Status:** Proposed.

Keep restaurant/order progress separate from delivery offers and assignment state. This allows sequential offer retries without changing the restaurant-facing order state. Persist each transition with actor, time, and reason; enforce transitions with conditional updates and database constraints.

### ADR-007 — PostgreSQL is authoritative; critical changes are atomic

**Status:** Proposed.

PostgreSQL is the source of truth for orders, offers, assignments, status history, notifications, and ledger entries. Use transactions, idempotency keys, and conditional updates for checkout, deadlines, and assignment claims. Use a transactional outbox for post-commit event delivery where needed.

### ADR-008 — Keep the Next.js/NestJS modular-monolith boundary

**Status:** Proposed, consistent with the technology-stack baseline.

Next.js owns presentation. NestJS owns business rules, authorization, provider adapters, persistence, REST, and Socket.IO. Keep domain modules in one backend and defer Redis or service extraction until measured need justifies the operational cost.

### ADR-009 — Email OTP plus revocable server-managed browser sessions

**Status:** Proposed for owner review.

Store keyed OTP hashes and challenge metadata, consume codes atomically, and store only hashes of opaque session secrets. Deliver the session in Secure, HttpOnly, SameSite cookies; protect cookie-authenticated writes with CSRF/origin checks. Keep phone OTP and account recovery out of MVP. Exact session idle/max lifetime can be environment-configured and documented before implementation.

### ADR-010 — Snapshot order money and use append-only financial history

**Status:** Proposed, consistent with D8, D20, D21, D27, and D36.

Represent INR values as integer paise. Snapshot item prices, fees, commission, and restaurant payable when an order is created. Record COD collection, partner remittance, revenue, restaurant payable, and settlement as append-only ledger entries; correct mistakes with reversing entries rather than editing history.

### ADR-011 — Route provider adapter and separate live-location routing

**Status:** Proposed, implementing D39-D40.

Expose a small routing interface that returns distance and optional duration. Use the 24-hour cache only for stable serviceability address pairs. Compute dispatch distances from the current eligible-partner coordinate set and do not persist those dynamic results. Keep geocoding and visible map tiles behind separate, not-yet-selected providers.
