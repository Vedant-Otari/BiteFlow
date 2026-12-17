# BiteFlow — Project Mind Map

**Purpose:** Visual orientation document showing what BiteFlow is, who uses it, how capabilities connect, the planned architecture and core data flows.

**Status:** Target product/architecture view, not proof of running infrastructure.

## 1. Project at a glance

BiteFlow is a multi-restaurant food-delivery marketplace for India. Customers order from approved restaurants; restaurants prepare orders; platform-managed delivery partners deliver them; admins manage onboarding and operations.

~~~mermaid
mindmap
  root((BiteFlow))
    Customer
      Email OTP (MVP)
      Profile and addresses
      Discover restaurants
      Browse menu and cart
      COD checkout
      Track order
      In-app notifications
    Restaurant
      Apply and await approval
      Profile and menu
      Weekly hours and pause
      Accept or reject orders
      Prepare and mark ready
    Delivery Partner
      Apply and await approval
      Set availability
      Sequential delivery offers
      Accept or decline
      Pickup and deliver
    Admin and Operations
      Approve restaurants
      Approve delivery partners
      Manage accounts
      Monitor orders
      Manual assignment
      Handle exceptions
    Platform
      Authentication and authorization
      Serviceability
      Order lifecycle
      Delivery assignment
      Fees and commission
      Notifications
    Engineering
      Next.js frontend
      NestJS modular monolith
      PostgreSQL and PostGIS
      Prisma
      REST and Socket.IO
      OSRM with OSM road data
      Docker and CI/CD
~~~

## 2. Actors and capabilities

~~~mermaid
flowchart TB
    Customer[Customer]
    Restaurant[Restaurant]
    Partner[Delivery Partner]
    Admin[Admin / Operations]
    Platform((BiteFlow Platform))
    Customer -->|Browse, cart, COD order, track| Platform
    Platform -->|Discovery, status, notifications| Customer
    Restaurant -->|Application, menu, availability, decisions| Platform
    Platform -->|Approval, orders, status| Restaurant
    Partner -->|Application, availability, accept/decline, delivery updates| Platform
    Platform -->|Approval, offers, pickup/drop details| Partner
    Admin -->|Approvals, monitoring, manual assignment| Platform
    Platform -->|Operational views and audit information| Admin
~~~

## 3. Planned application architecture

~~~mermaid
flowchart TB
    Browser[Mobile or desktop browser]
    subgraph Web["Next.js App Router — one responsive web app"]
      C[Customer]
      R[Restaurant]
      D[Delivery]
      A[Admin]
    end
    subgraph API["NestJS backend — modular monolith"]
      AUTH[Auth and Users]
      REST[Restaurants and Menus]
      CART[Cart and Checkout]
      ORD[Orders and Lifecycle]
      DEL[Delivery and Assignment]
      NOTIF[Notifications]
      OPS[Admin and Operations]
      RT[Socket.IO Gateway]
    end
    DB[(PostgreSQL + PostGIS)]
    ORM[Prisma]
    MAPS[Geocoding / map display provider - undecided]
    ROUTE[Self-hosted OSRM / OSM]
    MSG[Email / SMS provider]
    MEDIA[Cloudinary / media storage]
    Browser --> Web
    C -->|REST| API
    R -->|REST| API
    D -->|REST| API
    A -->|REST| API
    Web <-->|Socket.IO| RT
    AUTH --> ORM
    REST --> ORM
    CART --> ORM
    ORD --> ORM
    DEL --> ORM
    NOTIF --> ORM
    OPS --> ORM
    ORM --> DB
    REST --> MAPS
    REST --> ROUTE
    AUTH --> MSG
    REST --> MEDIA
~~~

The four role interfaces are route/layout areas of one frontend, not four frontend deployments. NestJS owns business rules and persistence. Redis/BullMQ are omitted from the core design because they are deferred until background-job needs justify them.

## 4. Core order and delivery flow

~~~mermaid
sequenceDiagram
    actor Customer
    participant Web as Next.js
    participant API as NestJS
    participant DB as PostgreSQL
    participant Restaurant
    participant Partner as Delivery Partner
    Customer->>Web: Browse and add menu items
    Web->>API: Serviceability and checkout
    API->>DB: Validate cart and create COD order
    DB-->>API: Persisted order
    API-->>Web: Order confirmation
    API-->>Restaurant: Notify incoming order
    Restaurant->>API: Accept or reject within 5 minutes
    API->>DB: Validate and persist transition
    API-->>Customer: Order status update
    Restaurant->>API: Mark order ready
    API->>DB: Persist ready state
    API->>Partner: Offer to one eligible partner
    Partner->>API: Accept or decline within 2 minutes
    API->>DB: Atomically claim assignment if still available
    API-->>Customer: Delivery assignment/status
    Partner->>API: Confirm pickup and completion
    API->>DB: Persist delivery progress
    API-->>Customer: Final delivery status
~~~

This is a simplified target flow. The actual notification and Socket.IO fan-out is to be implemented. PostgreSQL remains the source of truth.

## 5. Conceptual domain relationships

~~~mermaid
erDiagram
    USER ||--o{ ADDRESS : has
    USER ||--o{ RESTAURANT_MEMBERSHIP : belongs_to
    RESTAURANT ||--o{ RESTAURANT_MEMBERSHIP : has
    RESTAURANT ||--o{ MENU_CATEGORY : organizes
    MENU_CATEGORY ||--o{ MENU_ITEM : contains
    USER ||--o{ ORDER : places
    RESTAURANT ||--o{ ORDER : receives
    ORDER ||--|{ ORDER_ITEM : contains
    MENU_ITEM ||--o{ ORDER_ITEM : referenced_by
    ORDER ||--o{ ORDER_STATUS_HISTORY : records
    ORDER ||--o{ DELIVERY_OFFER : offered_through
    USER ||--o| DELIVERY_PROFILE : may_have
    DELIVERY_PROFILE ||--o{ DELIVERY_OFFER : receives
    ORDER ||--o| DELIVERY_ASSIGNMENT : fulfilled_by
    DELIVERY_PROFILE ||--o{ DELIVERY_ASSIGNMENT : performs
    USER ||--o{ NOTIFICATION : receives
    ORDER ||--o{ NOTIFICATION : relates_to
~~~

This is a conceptual domain view, not a finalized Prisma schema. Exact cardinalities, join entities, enums and constraints must be decided during database design.

## 6. Important business rules

- Restaurant and delivery-partner applications require admin approval.
- MVP registration uses email OTP. Phone OTP and account recovery are deferred.
- Serviceability uses a straight-line shortlist followed by self-hosted OSRM road routing and a configurable radius (5 km default). Cache stable address-pair results for 24 hours with endpoint/profile/data-version invalidation (D39, D40).
- Restaurants have weekly hours, manual pause/close and a preparation estimate.
- An unanswered restaurant order expires after 5 minutes and is cancelled/notified.
- Customers can cancel before restaurant acceptance; after acceptance, cancellation is operations-only.
- Delivery offers are sequential: one eligible partner at a time, 2-minute response window; manual assignment is the fallback. While online, partner location refreshes every 30 seconds; locations older than 120 seconds are excluded (D42).
- D41 performance target: 100 concurrent active sessions, 10 order placements per minute for 15 minutes, and app-only p95 under 1 second.
- MVP payment method is COD only; the partner confirms cash collection when marking Delivered.
- Current fees: 10% restaurant commission, ₹20 delivery fee and ₹10 platform fee per customer order.
- In-app notifications are in scope; online payments, ratings, coupons, advanced search and native mobile apps are deferred.

## 7. Deployment view

~~~mermaid
flowchart TB
    User[Customer / Restaurant / Partner / Admin browser]
    Edge[DNS / optional Cloudflare proxy]
    Nginx[Nginx reverse proxy on Ubuntu VPS]
    Next[Next.js container]
    Nest[NestJS API and Socket.IO container]
    PG[(PostgreSQL + PostGIS)]
    Redis[(Redis + BullMQ — later)]
    External[Maps, email/SMS and image providers]
    CI[GitHub Actions CI/CD]
    Registry[Container image registry]
    User --> Edge --> Nginx
    Nginx -->|Web routes| Next
    Nginx -->|API and Socket.IO| Nest
    Nest --> PG
    Nest -.->|when introduced| Redis
    Nest --> External
    CI --> Registry
    Registry -->|versioned deployment| Next
    Registry -->|versioned deployment| Nest
~~~

## 8. MVP versus later

| MVP | Deferred / later |
|---|---|
| Responsive web application | Native mobile apps |
| Four role experiences | Separate native apps per role |
| Phone OTP and account recovery | Deferred beyond MVP |
| Restaurant and partner approval | Advanced onboarding automation |
| Menu and availability | Ratings, reviews and coupons |
| Serviceability, cart and COD | Online payments and refunds |
| Restaurant order workflow | Advanced dispatch optimization |
| Sequential delivery offers and manual fallback | Advanced delivery optimization |
| In-app notifications | Additional notification channels |
| Modular monolith | Microservices only if evidence justifies extraction |
| PostgreSQL/PostGIS | Redis/BullMQ when background work needs it |

## 9. How to use this document

Section 1 is the one-minute overview; sections 2–3 show actors and application boundaries; sections 4–5 show data flow and domain concepts; sections 6–8 show business rules, deployment and scope boundaries.

Update diagrams when an approved business or architecture decision changes. Once implementation begins, keep implementation-specific diagrams distinct from target-state diagrams.
