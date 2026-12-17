# M0 Design Proposal

**Status:** M0 decision values approved; broader design proposal awaits owner review.
**Prepared:** 17 December 2026
**Baseline:** Requirements and acceptance examples A1–A28 are owner-approved. See [Project Tracker](../project-tracker.md) and [M0 plan](../planning/milestone-feature-delivery-plan.md).

This document records the owner's answers to Q8, Q12, Q14, Q15, and Q17 as D39–D43, and presents the remaining cross-cutting design for review. These five values are approved; the proposed state machine, data model, authorization, API, session, and module design are not yet an approved Design baseline.

## 1. Owner decisions requested

### Q8 and Q14 — routing deployment and cache expiry

**Owner-approved (D39, D40):** use self-hosted OSRM with OpenStreetMap road data for MVP estimated road-distance routing. Cache stable restaurant/customer address-pair results for **24 hours**. Invalidate when endpoint coordinates, route profile, or road-data version changes. Do not persist results for changing delivery-partner GPS coordinates; calculate a fresh matrix for each dispatch candidate batch. OSRM documents route and distance-matrix endpoints ([OSRM API](https://project-osrm.org/docs/v26.5.0/http)). BiteFlow is responsible for operating the routing service, updating data, and checking coverage in representative Indian locations. This choice does not select a geocoding or map-display provider.

Other paths and constraints:

| Path | Fit | Trade-off |
|---|---|---|
| **Self-host OSRM + OSM (recommended if D29 cache remains)** | Route/table services can return road distance, and BiteFlow controls its result cache. | BiteFlow owns server sizing, data imports/updates, availability, and checking OSM coverage in representative Indian locations. OSRM's standard driving profile estimates route distance/time; it is not a managed live-traffic service. |
| **Managed Mappls** | Mappls documents passenger-car routing and route/distance/ETA products suited to India ([routing products](https://about.mappls.com/api/routes-and-navigation/)). | Get a commercial quote and written confirmation for the intended per-address cache and reuse pattern first. Its public terms prohibit making cached copies to avoid fees and require Mappls attribution when its content is displayed ([terms](https://about.mappls.com/api/terms-%26-conditions)). I did not find a public route price on the product page. |
| **Google Routes API** | India pricing is published; the listed Routes/Route Matrix Essentials tier includes 70,000 monthly events, then lists USD $1.50 per 1,000 events through 5 million ([India pricing](https://developers.google.com/maps/billing-and-pricing/pricing-india)). | Google's Routes policy explicitly restricts storing directions and distance-matrix results, with limited exceptions that do not generally include those results ([storage policy](https://developers.google.com/maps/documentation/routes/policies)). That conflicts with D29's route-result cache unless D29 is revised or a custom license is obtained. |

The owner selected the self-hosted OSRM/OSM path and 24-hour TTL. The managed alternatives above were not selected. Provider prices and terms can change; recheck them before implementation if a managed provider is reconsidered.

### Q12 — test-scale target

**Owner-approved (D41):** use this repeatable staging/load-test target:

- 100 concurrent active sessions.
- 10 new order placements per minute for a 15-minute peak window.
- Seed data: 100 active restaurants, 5,000 menu items, 500 online/available delivery partners, and 100,000 historical orders.
- For application endpoints that do not call external providers, target p95 response time under 1 second during the scenario. Report provider latency separately; this is a learning-project test target, not a launch SLA.

This is large enough to exercise role access, checkout concurrency, order queues, and dispatch candidate filtering without representing nationwide production demand. Use the listed seed dataset as the load-test fixture; external-provider latency is measured separately.

### Q15 — partner location freshness

**Owner-approved (D42):** capture location when the partner goes online and request a refresh every **30 seconds** while online. Mark the location stale after **120 seconds** without a successful update and exclude the partner from new dispatch offers until refreshed. Keep only the latest point and its capture time for MVP; do not build a location-history/live-map feature (D23). A backgrounded or suspended mobile browser may stop location updates, in which case the partner becomes ineligible by the stale threshold. This does not expose a live customer map.

### Q17 — invalid OTP attempts

**Owner-approved (D43):** allow at most **5 incorrect verifications per issued email OTP**. On the fifth failure, invalidate that code; require a new code, still subject to the approved maximum of 3 sends per email in 15 minutes. The approved 10-minute expiry and send limits remain unchanged. Account-wide lockout policy is not added by D43; apply rate limits by email/account and appropriate network signals as separate security controls.

## 2. Routing and location design proposal

- Preserve the approved serviceability sequence: PostGIS straight-line shortlist, then self-hosted OSRM road-distance calculation only for shortlisted restaurant/address pairs (D29, D39).
- Apply a configurable per-restaurant service radius, 5 km default (D13, D34). Do not make a city/service-zone table part of MVP scope.
- Cache only the stable serviceability pair result for the approved 24-hour TTL (D40). Invalidate it immediately if either endpoint's coordinates, route profile, or road-data version changes. Store the route result and calculation metadata, not user-entered address text.
- Do not reuse this cache for delivery-partner coordinates: those points change, so dispatch obtains fresh road distances for the eligible candidate batch and ranks nearest first (D25, D35).
- Keep routing behind a small `RoutingProvider` interface returning only the fields the domain needs (distance, optional duration, provider/dataset version). This allows a routing-engine change without changing order or serviceability rules.
- OSRM/OSM routing is selected for D39. Review OSM data attribution/licensing requirements and validate road coverage before implementation; this document is not a legal determination.
- On provider failure, do not silently treat an unverified straight-line result as a road route. Return a retryable serviceability error or a clearly designed fallback after owner review.

## 3. Order and delivery lifecycle proposal

Keep the food order lifecycle separate from delivery assignment/offers. That avoids mixing restaurant progress with dispatch retries.

```mermaid
stateDiagram-v2
    [*] --> Placed
    Placed --> Accepted: restaurant accepts before deadline
    Placed --> Rejected: restaurant rejects
    Placed --> Canceled: customer cancels before acceptance
    Placed --> Canceled: 5-minute response deadline expires
    Accepted --> Preparing
    Preparing --> Ready
    Ready --> PickedUp: assigned partner confirms pickup
    PickedUp --> Delivered: partner confirms full COD collection
    Accepted --> Canceled: operations cancels
    Preparing --> Canceled: operations cancels
    Ready --> Canceled: operations cancels
    Delivered --> [*]
    Rejected --> [*]
    Canceled --> [*]
```

Transition rules:

- Persist `restaurant_response_deadline_at = placed_at + 5 minutes`. Both the expiry worker and restaurant action use conditional updates/transactions; accept/reject succeeds only while the order is still `Placed` and before the deadline. This prevents a delayed scheduler from reviving an expired order (D11, A10–A13).
- Customer cancellation is allowed only while `Placed`; it immediately records `Canceled` and notifies customer and restaurant (D28). Later cancellation is an operations action with an audit reason (D10).
- Rejected, Canceled, and Delivered are terminal. Never allow client-supplied status values to bypass domain transitions.
- Keep delivery offers in their own state: `Pending`, `Accepted`, `Declined`, `Expired`, or `Superseded`. Allow only one active offer per order; persist its two-minute deadline and advance sequentially to a unique next eligible partner. Enforce a unique `(order_id, partner_id)` offer pair. After five tries or exhausting a smaller eligible pool, set assignment to `ManualRequired` and notify admin (D25, A14–A17).
- A partner can accept only a live offer while the order is `Ready` and unassigned. Use a transaction/conditional update so simultaneous acceptance or admin assignment cannot claim an order twice.
- Completing delivery atomically sets `Delivered`, records the partner's confirmation that the full COD amount was collected (D36), and creates the corresponding financial ledger entries. Do not infer that delivery completion means restaurant settlement is complete.
- Write order status history and durable in-app notification records with the business transaction where applicable. Publish Socket.IO/push events after commit; persistent database state remains authoritative.

## 4. Core domain model proposal

Use PostgreSQL constraints and transactions for invariants; Prisma for normal access and parameterized SQL for PostGIS queries. Store INR monetary values as integer paise, avoiding floating-point calculations.

| Entity | Purpose and key relationships |
|---|---|
| `User` | Identity and account lifecycle. Authentication email is verified by OTP. User role alone does not grant resource ownership. |
| `OtpChallenge`, `Session` | Hashed OTP challenge metadata, expiry, attempt count, consumption, and revocable session records. Never store OTP plaintext or session secrets. |
| `Restaurant`, `RestaurantMembership` | Restaurant approval/profile plus multiple staff accounts and their scoped membership (D32). |
| `RestaurantHours`, `MenuCategory`, `MenuItem` | Weekly availability, menu hierarchy, price, and availability state. |
| `DeliveryPartnerProfile`, `PartnerLocation` | Approval and partner state. Keep latest coordinates, `captured_at`, and online state; replace prior point rather than keeping a GPS trail in MVP. |
| `Address` | Customer-owned address and coordinates; coordinate edits invalidate affected serviceability-cache entries. |
| `Cart`, `CartItem` | One restaurant per cart; checkout revalidates current availability and price (D26). |
| `Order`, `OrderItem` | Immutable checkout snapshot: item name/quantity/unit price, subtotal, delivery/platform fees, customer total, commission, and restaurant payable. Keep one restaurant per order. |
| `OrderStatusHistory` | Append-only actor, previous/new state, timestamp, reason, and correlation/request ID for important transitions. |
| `DeliveryOffer`, `DeliveryAssignment` | Offer history and single assignment. Enforce one active offer/assignment per order and unique partner attempts. |
| `FinancialLedgerEntry`, `SettlementBatch` | Append-only COD collection, partner remittance, commission/platform revenue, restaurant payable, and weekly reconciliation/settlement records (D20, D21, D36). Do not edit historical entries to correct a balance; record a reversing/correcting entry. |
| `Notification`, `OutboxEvent` | Durable in-app notification and reliable post-commit event publication. Push delivery status is separate from notification existence. |
| `DeletionRequest` | Request status and processing timestamps; apply the approved anonymization/deletion and six-month necessary-record retention direction (D17, D30). |
| `ServiceabilityRouteCache` | Optional only if selected provider's terms permit it, or for self-hosted routing. Key by stable endpoint references/profile; store result fields/version/expiry, not user-entered address text. |

Important database invariants: unique email identity normalization; one restaurant per order/cart; positive quantities and nonnegative money; `total = subtotal + customer fees`; restaurant commission and payable use the order's stored snapshot; one active delivery assignment per order; immutable completed financial entries; and foreign-key ownership checks in domain services.

## 5. Authentication and authorization proposal

- Email OTP only for MVP. Store a keyed hash of each code, `expires_at`, attempt count, send timestamp, and consumed timestamp. Compare and consume atomically. Respond generically where possible to limit account enumeration.
- Use server-managed browser sessions in `Secure`, `HttpOnly`, appropriately `SameSite` cookies, with CSRF/origin protection for writes. Store only a hash of refresh/session tokens for revocation. Finalize exact access/refresh lifetime in the security implementation plan; it is not a current tracker question.
- Roles are Customer, Restaurant Staff (scoped through `RestaurantMembership`), Delivery Partner, and combined Admin/Operations. Backend guards and resource checks are authoritative; frontend route hiding is UX only.

| Resource/action | Customer | Restaurant staff | Delivery partner | Admin/Operations |
|---|---|---|---|---|
| Browse approved restaurants/menus | Read public/available results | Read public results | No special access | Read all and moderate |
| Profile and addresses | Own only | Own user; restaurant profile only for membership | Own profile/location/availability | Manage accounts as authorized; actions audited |
| Menu and restaurant operations | Read available menu | Own restaurant only | No access | Review/operate as authorized |
| Orders | Own orders; cancel only before restaurant acceptance | Own restaurant orders; valid restaurant transitions | Orders assigned to self or live offers to self | View operational orders; manual assign/cancel with reason |
| Delivery offer/assignment | Read own order milestones only | Read own order progress | Read/respond to own live offers; update own assigned delivery | Assign and handle exceptions; actions audited |
| Applications and approvals | Submit own deletion request | Own application/profile | Own application/profile | Review/approve/reject with audit record |
| Notifications | Own notifications | Own account/restaurant-authorized notifications | Own notifications | Admin operational alerts |

Every endpoint and Socket.IO room must independently check identity, role, resource ownership/membership, and the relevant state transition. Never trust resource IDs supplied by the client.

## 6. API and module-boundary proposal

Keep the proposed Next.js frontend and NestJS modular monolith boundary. NestJS owns business rules, authorization, transactions, PostgreSQL/PostGIS, and Socket.IO. Next.js owns screens and presentation; do not duplicate domain logic in route handlers.

Use versioned REST `/api/v1` with OpenAPI. Suggested resource groups:

- `/auth/otp`, `/auth/session`, `/auth/logout`
- `/restaurants`, `/restaurants/{id}/menu`, `/addresses`, `/cart`
- `/orders`, `/orders/{id}`, `/orders/{id}/cancel`, `/orders/{id}/status-history`
- `POST /api/v1/restaurant/orders/{id}/accept`
- `POST /api/v1/restaurant/orders/{id}/reject`
- `POST /api/v1/restaurant/orders/{id}/start-preparation`
- `POST /api/v1/restaurant/orders/{id}/ready`
- `/delivery/availability`, `/delivery/location`, `/delivery/offers/{id}/accept`, `/decline`, `/delivery/assignments/{id}/pickup`, `/deliver`
- `/admin/applications`, `/admin/orders/{id}/assign`, `/admin/orders/{id}/cancel`

Use explicit request DTOs/response schemas. Proposed error envelope: `{ "error": { "code": "ORDER_NOT_ACTIONABLE", "message": "...", "requestId": "..." } }`, with field validation details only where safe. Use cursor pagination for order/application lists (proposed default 25, maximum 100), idempotency keys for checkout, and conditional transitions for assignments and deadlines.

Socket.IO uses authorized rooms such as `user:{id}`, `restaurant:{id}`, `delivery:{partnerId}`, and `order:{id}`; authorize every join. Proposed events are `order.status_changed`, `delivery.offer.created`, `delivery.offer.updated`, `admin.manual_assignment_required`, and `notification.created`. Events contain IDs and an aggregate version/status summary, not sensitive recipient data. After connect/reconnect, clients fetch authorized details via REST; PostgreSQL remains authoritative.

Suggested modules: `auth`, `users`, `restaurants`, `menus`, `addresses`, `cart`, `orders`, `delivery`, `serviceability`, `notifications`, `ledger/settlements`, `admin`, and `database`. Keep financial ledger rules with order/settlement domain services; avoid separate microservices and Redis until measured need justifies them.

## 7. Non-functional requirements and test strategy

D41 is the approved learning-project load target: 100 concurrent active sessions, 10 order placements per minute for 15 minutes, a representative seed fixture of 100 restaurants, 5,000 menu items, 500 available partners, and 100,000 historical orders, with app-only p95 under 1 second. Measure routing/email provider latency separately. This is a repeatable staging target, not a production SLA.

For each feature slice, map approved acceptance examples to automated tests. Use unit tests for calculations and state transitions; PostgreSQL integration tests for constraints, ownership, deadlines, cache invalidation, and transactions; API tests for authentication/authorization; and a small end-to-end test for the customer-to-delivery journey. Include concurrency cases for idempotent checkout, offer expiry/late acceptance, and assignment claims. Add a load-test scenario for D41 before M8. Keep tests on synthetic data and provider adapters/fakes.

## 8. UX journey outline for M0

M0 should validate navigation and the core journey, not wire every screen:

1. **Customer:** choose/manage delivery address → browse serviceable restaurants → restaurant/menu → single-restaurant cart → review changed price/fees → place COD order → see status timeline.
2. **Restaurant staff:** sign in → select authorized restaurant → new order inbox → accept/reject → preparation → mark ready.
3. **Delivery partner:** sign in → go online and grant location permission → receive/accept sequential offer → pickup → delivered + confirm COD collection.
4. **Admin/Operations:** sign in → application review and order queue → manually assign partner or handle exhausted offers/cancellation.

Use the approved accessibility/responsive baseline D33. Prepare detailed wireframes just before each milestone, as the owner-approved plan specifies. For M0, a simple flow/navigation sketch is sufficient; record any design assumptions for owner review.

## 9. Proposed architecture decisions

Review proposed technical decisions and status in [M0 Architecture Decision Records](m0-architecture-decisions.md). D39-D43 are approved owner choices; the remaining ADRs await approval with the complete Design baseline.

## 10. Current sources checked for Q8/Q14

Provider documentation, product features, terms, and prices change. These sources were checked on 17 December 2026; recheck before implementation:

- [OSRM HTTP API](https://project-osrm.org/docs/v26.5.0/http) — route and table services, including distance matrices.
- [Mappls Routes & Navigation](https://about.mappls.com/api/routes-and-navigation/) and [Mappls API terms](https://about.mappls.com/api/terms-%26-conditions) — India-focused routing options, attribution, cache/fee restrictions, and map-provider pairing.
- [Google Routes API policies](https://developers.google.com/maps/documentation/routes/policies) — storage/cache restrictions and coordinate exception.
- [Google India pricing](https://developers.google.com/maps/billing-and-pricing/pricing-india) — published India SKU pricing and usage caps.
