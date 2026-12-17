# Technology Stack

**Project:** BiteFlow — Food Delivery Order Tracking & Management Platform
**Author:** Vedant Otari
**Version:** 1.3
**Last updated:** 17 December 2026
**Status:** Proposed baseline — Next.js selected for the frontend; review the remaining choices before implementation.

This document records the recommended languages, frameworks, libraries, data stores, integrations, testing tools, and deployment technologies for BiteFlow.

The stack is selected for a solo-developer project that should demonstrate practical, production-oriented software engineering without introducing unnecessary infrastructure complexity.

## 1. Architecture decisions

| Area | Selected technology / approach | Reason |
|---|---|---|
| Frontend framework | Next.js (App Router) | React-based full-stack web framework with server rendering, routing, and a strong ecosystem. |
| Frontend language | TypeScript | Static typing across the application. |
| Backend framework | NestJS + TypeScript | Structured modules, dependency injection, guards, and maintainable business logic. |
| Application architecture | Modular monolith | Keeps deployment and development manageable while separating business domains into modules. |
| API style | REST API documented with OpenAPI/Swagger | Clear contract between the Next.js frontend and NestJS backend. |
| Real-time communication | Socket.IO | Order and delivery status updates. |
| Primary database | PostgreSQL | Relational data and transactional consistency. |
| Geospatial extension | PostGIS | Restaurant serviceability and distance queries. |
| Routing engine | Self-hosted OSRM using OpenStreetMap road data (D39) | Estimated road distance and matrix queries; stable serviceability results use a 24-hour cache (D40). |
| ORM | Prisma | Schema management, type-safe database access, and migrations. |
| Authentication | Email OTP with browser sessions for MVP; phone OTP deferred | Five attempts per issued email OTP (D43); phone OTP needs a later scope decision and provider readiness. |
| Deployment | Docker Compose on an Ubuntu VPS | Reproducible deployment with manageable infrastructure. |
| CI/CD | GitHub Actions | Automated checks, image builds, and deployment. |

### System boundary

Use **Next.js as the web application** and **NestJS as the domain/API backend**.

- Next.js owns pages, layouts, navigation, rendering, and frontend presentation.
- NestJS owns business rules, authentication workflows, authorization, order processing, delivery assignment, and database access.
- The browser communicates with NestJS REST endpoints for application data.
- Socket.IO connects the browser to the NestJS real-time gateway.
- Next.js Route Handlers may be used for a small frontend-specific Backend-for-Frontend (BFF) need, but should not duplicate NestJS business logic.

Do not create a second business API inside Next.js when the same responsibility already belongs to NestJS.

## 2. Frontend — Next.js

### Core technologies

| Technology | Purpose |
|---|---|
| Next.js (App Router) | Web application framework, routing, layouts, server rendering, and production build. |
| React | UI component model used by Next.js. |
| TypeScript | Type safety. |
| Tailwind CSS | Utility-first styling and responsive layouts. |
| shadcn/ui | Accessible, reusable UI components built on Radix UI. |
| React Hook Form | Form state and submission handling. |
| Zod | Runtime schema validation. |
| TanStack Query | Client-side server-state fetching, caching, and synchronization. |
| Zustand | Small client-side state such as cart and UI preferences. |
| Socket.IO Client | Real-time order and delivery updates. |
| Recharts | Optional future data visualization; admin reporting is excluded from MVP scope (D38). |
| Lucide React | Icons. |
| date-fns | Date formatting and manipulation. |

Use the Next.js App Router. Prefer Server Components for pages and data that do not require browser interaction. Use Client Components only where interaction or browser APIs are needed.

Use Next.js server-side `fetch` where appropriate for server-rendered data. Use TanStack Query for interactive client-side data that needs caching, refetching, or optimistic updates. Avoid adding Axios unless a concrete requirement makes it useful; the built-in Fetch API is sufficient for the initial implementation.

### Frontend routes

Use one Next.js application with role-specific route groups and layouts:

| Route | Interface |
|---|---|
| `/` | Customer experience |
| `/restaurant` | Restaurant dashboard |
| `/delivery` | Delivery partner dashboard |
| `/admin` | Admin dashboard |

Protect routes for user experience, but enforce every permission again in NestJS. A hidden button or protected frontend route is not an authorization boundary.

### Suggested frontend structure

```text
frontend/
├── public/
├── src/
│   ├── app/
│   │   ├── (customer)/
│   │   ├── restaurant/
│   │   ├── delivery/
│   │   ├── admin/
│   │   ├── api/                 # Only frontend-specific BFF handlers, if needed
│   │   ├── layout.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── common/
│   │   └── ui/
│   ├── features/
│   │   ├── auth/
│   │   ├── customer/
│   │   ├── restaurant/
│   │   ├── delivery/
│   │   ├── admin/
│   │   ├── orders/
│   │   └── notifications/
│   ├── hooks/
│   ├── lib/
│   ├── services/
│   ├── stores/
│   ├── types/
│   └── utils/
├── package.json
└── ...
```

The exact route-group names can change during UI design. Keep shared components and domain-specific features separate.

## 3. Backend — NestJS

Use NestJS with TypeScript for the backend API. NestJS is preferred over a minimal Express application because its module system, dependency injection, guards, pipes, and testing conventions provide a consistent structure as the project grows.

### Backend dependencies

| Dependency | Purpose |
|---|---|
| `@nestjs/core`, `@nestjs/common` | NestJS framework. |
| `@nestjs/platform-express` | HTTP platform adapter. |
| `@nestjs/config` | Environment configuration. |
| `@nestjs/jwt` | JWT signing and verification. |
| `@nestjs/passport`, `passport`, `passport-jwt` | Authentication strategy integration. |
| `@nestjs/swagger` | OpenAPI/Swagger API documentation. |
| `class-validator` | DTO validation. |
| `class-transformer` | DTO transformation. |
| `@nestjs/websockets` | WebSocket gateway support. |
| `@nestjs/platform-socket.io` | Socket.IO adapter. |
| `@nestjs/throttler` | API rate limiting. |
| `helmet` | HTTP security headers. |
| `nestjs-pino` | Structured application logging. |
| `prisma`, `@prisma/client` | ORM and database client. |
| `bcrypt` or `argon2` | Password hashing if password authentication is introduced. |

Use NestJS Guards for authentication and role/permission checks, Pipes for request validation, and Exception Filters for consistent API errors.

### Backend modules

```text
backend/
├── src/
│   ├── auth/
│   ├── users/
│   ├── addresses/
│   ├── restaurants/
│   ├── menus/
│   ├── cart/
│   ├── orders/
│   ├── delivery/
│   ├── notifications/
│   ├── payments/
│   ├── commissions/
│   ├── admin/
│   ├── common/
│   ├── database/
│   ├── app.module.ts
│   └── main.ts
├── prisma/
├── test/
└── package.json
```

Each module should own its use cases and business rules. Keep controllers focused on HTTP concerns. Put business logic in services and database operations behind clear data-access boundaries where useful.

## 4. Database and data access

### PostgreSQL + PostGIS + Prisma

| Technology | Purpose |
|---|---|
| PostgreSQL | Primary relational database. |
| PostGIS | Geospatial queries for restaurant serviceability. |
| Prisma | Type-safe database access, schema, and migrations. |
| DBeaver or pgAdmin | Database inspection and administration. |

PostgreSQL stores users, roles, restaurants, menus, addresses, carts, orders, order items, delivery assignments, notifications, and commission records.

PostGIS supports location-based operations. For example, BiteFlow can determine whether a customer's coordinates fall within a restaurant's configured delivery radius.

Use Prisma for normal CRUD and relational operations. Use parameterized raw SQL for PostGIS-specific operations where Prisma's generated API is insufficient. Enable and manage the PostGIS extension through database migrations and verify compatibility with the selected PostgreSQL and Prisma versions.

Use database transactions for operations that must succeed or fail together, especially checkout and order creation. Design idempotency and concurrency protection for duplicate checkout requests and delivery assignment claims.

## 5. Authentication and authorization

The agreed MVP authentication direction is registration and sign-in using email OTP only. Phone OTP is deferred (D37); account recovery is out of MVP scope (D31). Do not design either as an MVP flow.

### Suggested components

| Component | Purpose |
|---|---|
| NestJS Auth module | Email OTP issue, verification, and session creation. Recovery workflows are deferred with account recovery. |
| JWT | Short-lived access token, if using bearer-token authentication. |
| Refresh-token session | Renewing an authenticated session. |
| Resend | Email delivery provider to evaluate. |
| MSG91 | SMS delivery provider to evaluate for India. |
| PostgreSQL | Persist OTP/session metadata where appropriate. |
| Redis | Optional later addition for distributed throttling and short-lived data. |

SMS in India requires DLT registration of the sender ID and message templates through the provider, usually by a registered business. This is relevant only if phone OTP is reconsidered in a later phase. For local development, use email OTP or a development-only fake sender that is never enabled in production.

Security requirements:

- Store OTP hashes rather than plaintext OTP values.
- Enforce OTP expiry, attempt limits, and resend cooldowns.
- Invalidate an email OTP after 5 incorrect verification attempts (D43); keep the approved expiry and send limits.
- Rate-limit authentication endpoints.
- Do not accept a role from an untrusted client as proof of authorization.
- Check role, ownership, and resource-level permissions in NestJS.
- Protect refresh sessions and revoke them on logout or relevant account-security events.
- For browser sessions, prefer Secure, HttpOnly, appropriately SameSite cookies where compatible with the chosen authentication design.

The exact token transport and cookie/CSRF design must be finalized during detailed security design. Do not store long-lived sensitive tokens in browser local storage.

## 6. Real-time updates and notifications

Use Socket.IO with NestJS WebSocket gateways for real-time order and delivery updates.

Example rooms:

```text
user:{userId}
restaurant:{restaurantId}
order:{orderId}
delivery:{partnerId}
```

The backend must authorize room membership. Never let a client subscribe to arbitrary order or user rooms without checking access.

When an order changes:

1. Validate the requested state transition.
2. Persist the new order state.
3. Record the status history.
4. Create the in-app notification record.
5. Emit an event to the authorized recipients.

Persisted database state is the source of truth. WebSocket events are notifications of changes, not the authoritative order record. Clients should be able to recover by fetching the current state through the REST API.

Use PostgreSQL for persistent in-app notifications in the MVP. A separate notification service is not required initially.

## 7. Maps and location services

Self-hosted OSRM using OpenStreetMap road data is selected for MVP road-distance routing (D39). Cache stable address-pair serviceability results for 24 hours and invalidate them when endpoints, route profile, or data version changes (D40). Do not persist route results for changing partner GPS coordinates. BiteFlow must operate the routing service and review OSM attribution/licensing and coverage before implementation. This decision covers routing only; geocoding and visible map rendering remain separate choices. See the [M0 Design Proposal](design/m0-design-proposal.md).

Potential services:

- Geocoding: convert a customer-entered address into coordinates.
- Maps JavaScript API: display maps and locations.
- OSRM route/table services: obtain estimated road distance and candidate distance matrices.
- PostGIS: apply BiteFlow's own restaurant serviceability-radius rules.

Keep routing behind a backend service interface so the engine can be replaced without changing product rules. Review current pricing and terms before enabling any future paid geocoding/map APIs. Do not substitute a hosted routing API or change D29 caching behavior without an owner decision.

The serviceability rule should be based on the agreed product rule and stored coordinates, not on a frontend-only distance calculation.

## 8. Background jobs, caching, and scheduling

**Introduce this after the core ordering flow works.**

| Technology | Purpose |
|---|---|
| Redis | Cache and shared in-memory data store. |
| BullMQ | Background and delayed job processing. |
| `@nestjs/schedule` | Scheduled tasks. |

Potential jobs include email/SMS delivery, notification retries, restaurant response timeouts, delivery-offer expiry, and cleanup tasks.

Persist important deadlines and job-relevant state in PostgreSQL. Queue jobs should be retryable and idempotent. Do not rely only on in-memory timers for business-critical timeouts.

Redis and BullMQ are not required for the first implementation slice.

**MVP timeouts without Redis:** the 5-minute restaurant response window and 2-minute delivery offers are core MVP rules, so they are needed before Redis/BullMQ. Store each deadline (for example `expires_at`) in PostgreSQL. Run a short-interval `@nestjs/schedule` job that expires overdue orders and offers with a conditional update. Also check the deadline when a late response arrives, so a slow sweep never accepts an expired offer.

## 9. File and image storage

Use Cloudinary initially for public restaurant and menu imagery, subject to its current plan limits and pricing.

Potential assets:

- Restaurant logos and cover images.
- Menu item images.
- Other public marketplace imagery.

Restaurant and delivery-partner verification documents are private data. Store them in private storage with access-controlled retrieval; do not expose them through public image URLs.

## 10. Testing and code quality

| Tool | Purpose |
|---|---|
| Jest | NestJS unit testing. |
| Supertest | Backend HTTP/API integration testing. |
| Vitest | Frontend unit testing where configured for the Next.js setup. |
| React Testing Library | UI component testing. |
| Playwright | End-to-end browser testing. |
| ESLint | Static code checks. |
| Prettier | Formatting. |
| Husky | Git hooks. |
| lint-staged | Run checks on staged files. |

Important test scenarios include:

- A customer cannot access restaurant or admin operations.
- A restaurant cannot modify another restaurant's menu.
- A customer cannot read another customer's order.
- An expired OTP cannot authenticate a user.
- Invalid order-state transitions are rejected.
- Duplicate checkout requests do not create duplicate orders.
- Concurrent delivery claims cannot assign the same delivery to multiple partners.
- A user cannot join another user's Socket.IO room without authorization.

Test the normal path, failure/boundary cases, and role/resource authorization for each important workflow.

## 11. Deployment and DevOps

### Hosting approach

Deploy the Next.js application and NestJS API as separate Docker services on an Ubuntu LTS VPS. Use Docker Compose for the initial deployment.

| Technology | Purpose |
|---|---|
| Ubuntu LTS VPS | Application host. |
| Docker | Build and run application containers. |
| Docker Compose | Manage the application services. |
| Nginx | Reverse proxy and TLS termination, if TLS is terminated on the VPS. |
| Cloudflare | DNS, optional proxy/CDN, and edge protection. |
| Let's Encrypt | TLS certificates when managing certificates on the VPS. |
| GitHub Actions | CI/CD automation. |
| GitHub Container Registry (GHCR) | Optional Docker image registry. |

A starting VPS configuration to evaluate is 2 vCPU and 4 GB RAM. This is a development/portfolio starting point, not a guaranteed production capacity estimate. Monitor actual memory, CPU, storage, and traffic before sizing production infrastructure.

### Deployment topology

```text
Browser
   |
   v
Cloudflare DNS / optional proxy
   |
   v
VPS — Ubuntu
   |
   v
Nginx reverse proxy
   |
   +---- /              -> Next.js container
   |
   +---- /api/*         -> NestJS HTTP API container
   |
   +---- /socket.io/*   -> NestJS Socket.IO gateway
                              |
                              v
                         PostgreSQL
                         + PostGIS
                              |
                         Redis (later)

External integrations:
- Cloudinary
- Email/SMS provider
- Maps provider
```

Keep PostgreSQL and Redis off the public internet. Persist database data using Docker volumes or managed storage, and maintain backups outside the VPS. Do not treat a Docker volume on the same VPS as a backup.

If Cloudflare proxying and origin TLS are both used, configure the origin certificate and Cloudflare SSL mode correctly. Avoid exposing internal service ports publicly.

### CI/CD workflow

1. Push a feature branch and open a pull request.
2. GitHub Actions runs linting, type checks, tests, and production builds.
3. Merge to the deployment branch after checks pass.
4. Build and publish versioned Docker images.
5. Deploy the selected image versions to the VPS.
6. Apply reviewed database migrations.
7. Restart/update services and run health checks.
8. Retain a known-good image/release for rollback.

Use separate environment configuration for local, test, and production. Keep secrets in GitHub Actions secrets and the VPS secret/environment configuration, never in Git.

## 12. Monitoring, logging, and security operations

| Tool / practice | Purpose |
|---|---|
| Sentry | Frontend and backend exception monitoring. |
| Pino | Structured backend logs. |
| UptimeRobot | External uptime checks. |
| Docker health checks | Container health reporting. |
| PostgreSQL backups | Recovery from data loss. |
| Dependabot | Dependency update and vulnerability alerts. |

Baseline security practices:

- HTTPS for all public application traffic.
- Secrets outside source control.
- Strict CORS and trusted-origin configuration.
- Rate limiting on authentication and sensitive endpoints.
- DTO validation and safe database queries.
- Backend authorization on every protected operation.
- Audit records for important administrative and order actions.
- Regular dependency updates.
- Tested database restore procedure.
- Appropriate retention and deletion handling for user data.

A real public launch also requires separate legal, privacy, tax, food-safety, and other applicable compliance reviews. This technology document does not establish regulatory compliance.

## 13. Dependency installation checklist

These are initial package groups, not a complete lockfile or a guarantee that every package is needed on day one. Use the package manager and compatible versions selected when bootstrapping the applications.

### Frontend

Start the application with the Next.js App Router and TypeScript. The `create-next-app` setup wizard can configure TypeScript, Tailwind CSS, ESLint, and the App Router.

```bash
npx create-next-app@latest frontend
```

Add the application libraries as their features are implemented:

```bash
cd frontend

npm install @tanstack/react-query zustand
npm install react-hook-form zod @hookform/resolvers
npm install socket.io-client
npm install recharts lucide-react date-fns
```

Add and configure shadcn/ui using its official Next.js installation instructions. Do not separately install React or React DOM without checking the versions generated by `create-next-app`.

### Backend

Bootstrap NestJS using its CLI, then add the required dependencies:

```bash
npm install @nestjs/config
npm install @nestjs/jwt @nestjs/passport passport passport-jwt
npm install @nestjs/swagger
npm install @nestjs/websockets @nestjs/platform-socket.io
npm install class-validator class-transformer
npm install @nestjs/throttler helmet
npm install nestjs-pino
npm install prisma @prisma/client
```

Add a password-hashing package only if password authentication is implemented. Add Redis/BullMQ dependencies only when background queue processing is introduced.

### Infrastructure

```text
Docker
Docker Compose
Nginx
PostgreSQL with PostGIS
Ubuntu LTS
Cloudflare
GitHub Actions
```

## 14. Implementation sequence

| Phase | Deliverable | Main technologies |
|---|---|---|
| 1 | Repository, both apps, local PostgreSQL/PostGIS, and CI running lint, type checks, and tests | Next.js, NestJS, TypeScript, Docker Compose, GitHub Actions |
| 2 | Database schema and migrations | PostgreSQL, PostGIS, Prisma |
| 3 | Authentication and role authorization, with negative access tests | NestJS, OTP provider, JWT/session design |
| 4 | Restaurant onboarding and menu management | Next.js, NestJS, PostgreSQL |
| 5 | Customer discovery, serviceability, and cart | Next.js, TanStack Query, PostGIS |
| 6 | Checkout and order lifecycle, including the restaurant response timeout | NestJS, PostgreSQL transactions, `@nestjs/schedule` |
| 7 | Manual delivery assignment, then sequential offers with expiry and live updates | NestJS, Socket.IO |
| 8 | Persistent notifications; Redis/BullMQ only if needed | PostgreSQL |
| 9 | Admin reporting - excluded from MVP | Reconsider only through a later scope decision. |
| 10 | End-to-end tests and the release security checklist | Playwright |
| 11 | Production deployment, backups, and monitoring | Docker, Nginx, VPS, Sentry |

The [Milestone & Feature Delivery Plan](planning/milestone-feature-delivery-plan.md) is the source of truth for implementation sequencing; this table is a technology-oriented reference, not a competing schedule. Build small end-to-end slices. Each phase adds its own unit and API tests, and CI runs from phase 1. Do not install or configure every optional dependency before the feature that needs it.

## 15. Technologies deliberately excluded from the initial architecture

| Technology / approach | Decision | Reason |
|---|---|---|
| Microservices | Excluded initially | A modular monolith is simpler to build, test, and deploy for this project. |
| Kubernetes | Excluded initially | Adds orchestration overhead without a current scaling requirement. |
| Kafka | Excluded initially | Distributed event streaming is not needed for the MVP. |
| MongoDB | Not selected | The core domain is relational and benefits from PostgreSQL transactions and constraints. |
| Separate frontend applications per role | Not selected | One Next.js application with role-specific layouts is sufficient. |
| A second business API in Next.js | Avoid | NestJS remains the single owner of domain/business logic. |
| Firebase | Not required | The selected backend can own authentication and in-app notifications. |
| Online payment gateway | Deferred | The confirmed MVP uses Cash on Delivery only. |
| Redis and BullMQ | Deferred | Introduce when reliable delayed/retryable background jobs are implemented. |
| Native mobile applications | Deferred | The first release is a responsive web application. |

## 16. Decision and review notes

The use of Next.js instead of a standalone React/Vite frontend is the selected frontend direction. Next.js still uses React, but provides the application framework, routing, rendering, and server-side capabilities.

The overall stack in this document is a proposed baseline. Before implementation, review provider pricing, service limits, package compatibility, authentication/session details, backup strategy, and deployment configuration. Record any material change here rather than allowing the implementation and documentation to drift apart.
