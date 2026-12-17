# BiteFlow — Senior Engineer Interview Preparation

**Purpose:** A living HLD, LLD, system architecture and trade-off Q&A document. Expand it as development phases progress.

**Status:** Design proposal prepared for owner review. D39-D43 record the owner's approved routing, cache, test-scale, location-freshness, and OTP-attempt values. The full Design baseline is not yet approved and no application is implemented.

## 1. High-level design

### Q1. What problem does BiteFlow solve, and who uses it?
**Expected answer:** BiteFlow is a multi-restaurant food-delivery marketplace for India. It connects customers with approved restaurants and platform-managed delivery partners. Admins manage onboarding and operations. MVP journeys include discovery, menu management, COD checkout, restaurant order handling, delivery assignment/tracking and in-app notifications.

### Q2. Why modular monolith instead of microservices?
**Expected answer:** This is a solo-developer project with a bounded initial scope. A modular monolith gives domain separation while keeping one backend deployment, one primary database and straightforward development, testing and operations. Orders, restaurants and delivery have transactional relationships. Microservices would introduce network failures, distributed consistency, tracing and deployment coordination without demonstrated need. Extract a module only when independent scaling, deployment, ownership or availability requirements justify the cost.

### Q3. Describe the high-level architecture.
**Expected answer:** One Next.js App Router application serves responsive interfaces for all four roles. It communicates with a separate NestJS backend through REST and Socket.IO. NestJS is a modular monolith. Prisma provides database access to PostgreSQL; PostGIS supports spatial queries. External maps and messaging integrations sit behind backend adapters. Redis/BullMQ are later additions if background-job needs justify them.

### Q4. Why responsive web first instead of native mobile apps?
**Expected answer:** One responsive web application reduces initial development and maintenance effort across customer, restaurant, delivery and admin workflows. Customers can use a mobile browser, while restaurant/admin workflows can also use larger screens. It validates the marketplace end-to-end before maintaining native clients. This is sequencing, not a claim that native apps are unsuitable. Reassess if push notifications, background location, offline behavior or app-store distribution become essential.

### Q5. How are real-time order updates handled?
**Expected answer:** The backend validates and persists a state transition before emitting a Socket.IO event to authorized recipients. Room membership is checked by the backend. PostgreSQL remains the source of truth; reconnecting clients fetch current state over REST if an event was missed.

### Q6. What are the main reliability risks?
**Expected answer:** Duplicate checkout, invalid order transitions, concurrent delivery acceptance, missed notifications, stale clients, provider outages and failed deployments. Controls include transactions, constraints, idempotency, atomic assignment updates, status history, retryable jobs when needed, REST reconciliation, health checks, backups and rollback.

## 2. Low-level design

### Q7. How would you model the order lifecycle?
**Expected answer:** Use an explicit finite set of states and allowed transitions, not arbitrary status strings from clients. A simplified flow:

~~~text
PENDING_RESTAURANT
  ├── ACCEPTED -> PREPARING -> READY -> DELIVERY_ASSIGNMENT
  │                                      └-> PICKED_UP -> DELIVERED
  ├── REJECTED
  └── TIMED_OUT

CANCELLED is governed by explicit policy and authorization.
~~~

Persist each transition with actor, timestamp and reason. Enforce transitions in domain logic and protect concurrent updates at the database boundary. Model delivery-offer attempts separately where useful.

### Q8. How do you prevent duplicate order creation on double-click/retry?
**Expected answer:** Accept an idempotency key scoped to the authenticated customer and checkout operation. Persist it under a unique constraint with the outcome. Create the order and related records in a transaction. Repeated requests with the same key return the original outcome. Reject reuse of the same key with a different payload.

### Q9. How do you prevent two partners accepting one delivery?
**Expected answer:** Do not rely on frontend checks. Use a conditional atomic update or transaction, plus a uniqueness constraint on the active assignment. The update succeeds only if the delivery remains unassigned and the offer is valid. One concurrent request wins; others receive an already-assigned/expired result. Test with concurrent requests.

### Q10. How do you enforce role and ownership?
**Expected answer:** Authenticate, then authorize both the action and the resource in NestJS. RBAC determines which operation a role may attempt; ownership checks determine which restaurant/order/account is accessible. A restaurant user can only change its own menu or orders. Frontend route guards are not a security boundary.

### Q11. How does restaurant serviceability work?
**Expected answer:** Use PostGIS for the straight-line shortlist and self-hosted OSRM with OSM road data for estimated road distance (D39), then apply the configurable restaurant radius (5 km default). Cache stable address-pair results for 24 hours and invalidate on endpoint, route-profile, or data-version changes (D40). Do not cache changing partner GPS pairs. Put routing behind an adapter and test boundary and unavailable-route cases. Geocoding/map rendering are separate provider choices.

### Q12. What belongs in a NestJS module?
**Expected answer:** A cohesive business capability: controllers for transport concerns, services/use cases for business rules, DTOs for validated input and persistence code. Expose narrow public interfaces; avoid reaching into another module's private internals. Shared utilities should not become a dumping ground for domain logic.

## 3. Data and API design

### Q13. Why PostgreSQL instead of MongoDB?
**Expected answer:** The domain is strongly relational: users, roles, restaurants, menus, orders, items, assignments, fees and status history. Referential integrity, constraints, joins and ACID transactions help checkout and assignment. PostGIS adds geospatial querying. MongoDB is not inherently wrong, but has no compelling advantage for this domain.

### Q14. How do you keep REST and WebSocket state consistent?
**Expected answer:** Commit state to the database before emitting events. Include identifiers and version/timestamp in events. Clients tolerate duplicate/out-of-order events and reconcile through REST. If event delivery must survive a process crash, use a transactional outbox and retrying publisher; database commit and socket emission are not atomic.

### Q15. What API practices would you apply?
**Expected answer:** Resource-oriented routes, correct HTTP methods/status codes, DTO validation, consistent errors, pagination, allowlisted filters/sorts, OpenAPI, authentication/authorization, rate limits and idempotency for retryable commands. Do not expose database models as public contracts.

## 4. Security and operations

### Q16. How would you protect OTP authentication?
**Expected answer:** Generate cryptographically secure random codes; store keyed hashes rather than plaintext; enforce the 10-minute validity, up to three sends per email in 15 minutes, and five incorrect attempts per issued email OTP (D43); consume codes atomically; rate-limit and avoid account enumeration. Never log OTPs.

### Q17. How would you deploy and roll back?
**Expected answer:** CI runs checks and builds versioned images. The VPS runs frontend, backend and reverse proxy. Database ports stay private. Apply backward-compatible migrations, health-check the release and retain the previous known-good image. Application rollback does not automatically reverse a database migration; migration recovery must be designed separately. Keep off-host backups and test restore.

### Q18. What would you monitor?
**Expected answer:** API errors/latency, OTP delivery failures, checkout failures, order transition failures, assignment conflicts/timeouts, socket health, queue backlog when queues exist, database capacity/slow queries, container health, deployment status and backup success. Correlate logs with request/order identifiers without logging secrets or unnecessary personal data.

## 5. Trade-offs

### Q19. Why not Redis and BullMQ from day one?
**Expected answer:** First establish correct core workflows. Redis/BullMQ add another service and operational responsibility. Introduce them when delayed/retryable tasks such as offer expiry or provider retries require durable background processing. Keep critical job state recoverable from PostgreSQL.

### Q20. What would make you split the monolith?
**Expected answer:** Evidence such as independent scaling needs, distinct availability requirements, separate team ownership, deployment bottlenecks or a domain with a stable independent contract. Plan data ownership, consistency, failure handling, observability and migration. Microservices are a trade-off, not an automatic maturity upgrade.

## 6. Expand by development phase

- **Database:** indexes, query plans, isolation levels, migrations, retention, backup/restore.
- **Orders:** state machine, idempotency, transactions, cancellation and recovery.
- **Delivery:** dispatch, concurrency, location updates, timeouts and fairness.
- **Real-time:** room authorization, reconnect, event ordering, outbox and scaling.
- **Security:** threat model, session revocation, CSRF, XSS, SSRF, rate limits and secrets.
- **Deployment:** TLS, reverse proxy, rollout, health checks, rollback and observability.
- **Optional AI:** tool authorization, retrieval permissions, prompt injection, evaluation and human approval.

**Interview standard:** For every answer, show the design, implementation, a failure case, the test that covers it and why the approach fits the current scale.
