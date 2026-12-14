# BiteFlow — Developer Learning Roadmap

**Purpose:** Explain the engineering knowledge a developer can gain by designing, building, testing, deploying and operating BiteFlow.

**Status:** Learning roadmap, not a claim that every item is already implemented.

## 1. Skills and concepts

| Area | What you learn | Evidence in BiteFlow |
|---|---|---|
| Product engineering | Problem framing, personas, requirements, MVP scope, acceptance criteria and prioritization | Customer, restaurant, delivery-partner and admin journeys |
| SDLC | Initiation, requirements, design, build, verification, release, operations and change management | Project documents, phase gates and release checklist |
| TypeScript | Types, interfaces, generics, async/await, error handling and modules | Next.js UI and NestJS backend |
| Frontend | React, Next.js App Router, Server/Client Components, routing, forms, validation, state, accessibility and responsive design | One role-based responsive web application |
| Backend | NestJS modules, dependency injection, controllers, services, DTOs, guards, pipes and exception filters | Auth, restaurants, menus, orders, delivery and admin modules |
| API design | REST, HTTP semantics, pagination, validation, OpenAPI, versioning and idempotency | Frontend-to-backend contracts |
| Architecture | Modular monolith, separation of concerns, domain boundaries, layering and dependency direction | Cohesive modules in one backend deployment |
| Database | Relational modeling, normalization, constraints, indexes, transactions, migrations and query plans | Users, restaurants, menus, orders, items and assignments |
| Geospatial | Coordinates, PostGIS, spatial reference systems, distance and radius queries | Restaurant serviceability |
| Concurrency | Race conditions, atomic updates, locking, retries and idempotency | Duplicate checkout prevention and delivery assignment |
| Real-time | WebSockets, Socket.IO, rooms, authorization, reconnect and state reconciliation | Live order and delivery updates |
| Security | OTP, sessions, RBAC, ownership checks, validation, rate limits, secure cookies and secrets | Four-role access control |
| Background work | Queues, delayed jobs, retries, idempotent workers and scheduling | Later: notification retries and expiring offers |
| Testing | Unit, integration, API, end-to-end, negative and concurrency testing | Jest, Supertest, frontend tests and Playwright |
| DevOps | Linux, Docker, Compose, Nginx, DNS, TLS, CI/CD, migrations and rollback | VPS deployment pipeline |
| Observability | Structured logs, metrics, health checks, alerts and audit trails | Diagnose failed orders and deployments |
| Engineering process | Git, branches, pull requests, code review, ADRs and documentation | Traceable technical decisions |
| Operations | Backups, restore tests, incident response, capacity and maintenance | Operate the product after release |

## 2. Architecture and technology map

~~~text
Browser
  └── Next.js + React + TypeScript
        ├── Customer
        ├── Restaurant
        ├── Delivery Partner
        └── Admin
              │ REST / Socket.IO
              ▼
        NestJS modular monolith
        ├── Auth and Users
        ├── Restaurants and Menus
        ├── Cart and Orders
        ├── Delivery and Assignment
        ├── Notifications
        └── Admin and Operations
              │ Prisma / SQL
              ▼
        PostgreSQL + PostGIS

Later when justified: Redis + BullMQ, maps provider,
Cloudinary, Docker + Nginx + VPS + GitHub Actions.
~~~

## 3. Practical milestones

| Milestone | Build | What you should be able to explain |
|---|---|---|
| 1. Foundation | Repo, TypeScript apps, linting, local environment | Structure, configuration and developer workflow |
| 2. Identity | OTP, sessions, roles and permissions | Authentication vs authorization; negative access tests |
| 3. Marketplace | Onboarding, approval, menus and availability | Module boundaries and relational modeling |
| 4. Discovery | Addresses, serviceability, browsing and cart | PostGIS, state management and query performance |
| 5. Ordering | Checkout, COD and restaurant decisions | Transactions, state machine and idempotency |
| 6. Delivery | Sequential offers, expiry, fallback and tracking | Concurrency, real-time events and recovery |
| 7. Operations | Admin workflows, notifications and audit | Privileged access and traceability |
| 8. Quality | Automated tests and security checks | Test strategy and failure cases |
| 9. Release | CI/CD, VPS, TLS, logs, backups and rollback | Commit-to-production lifecycle |
| 10. Improvement | Monitoring and performance review | Evidence-based technical prioritization |

## 4. Interview claims must be evidence-based

Only say "I implemented PostGIS serviceability", "I used transactions and idempotency for checkout", "I secured Socket.IO rooms", or "I built CI/CD" after the relevant code, tests and operational evidence exist.

For each topic, keep a design note/ADR, source code, tests, an example request/event/query, a failure case and operational evidence where applicable.

**Outcome:** BiteFlow can demonstrate end-to-end product engineering rather than only CRUD screens. The strength of that claim depends on what is actually built, tested and operated.