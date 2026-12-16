# BiteFlow Project Overview

**Author:** Vedant Otari  
**Version:** 0.7<br>
**Last updated:** 16 December 2026<br>
**Status:** Approved baseline

BiteFlow is a learning project for a multi-restaurant food delivery marketplace in India. It is a responsive web app for customers, restaurants, delivery partners, and administrators. The owner is the product decision-maker and solo developer; AI can assist with drafting and building.

## Goal and scope

Customers find a restaurant that serves their address, order and pay, and follow delivery. Restaurants manage menus and orders. Delivery partners handle assignments. Administrators manage marketplace activity.

The MVP includes accounts and role access, restaurant applications and approval, menus and availability, discovery, cart and checkout with COD, restaurant order handling, delivery assignment and tracking, in-app notifications, and basic administration. Restaurant commission is 10%; customer fees are ₹20 delivery and ₹10 platform per order. Online payments, ratings, coupons, and advanced search are deferred.

- Responsive web app; native apps are outside the first release.
- Nationwide intent, with no single launch city. Restaurant serviceability uses a configurable 5 km default radius and estimated road distance.
- BiteFlow manages delivery partners and assignments.
- Restaurants apply and need administrator approval before going live.
- Online payment is deferred beyond the MVP. A payment provider may be chosen later.
- Users register and sign in with email OTP for the MVP. Phone OTP and account recovery are deferred beyond the MVP (D31, D37).
- Restaurants use weekly hours, can pause or close manually, provide a preparation estimate, and have a configurable order response window.
- Delivery partners apply through BiteFlow and need administrator approval.
- Menu prices are treated as tax-inclusive for MVP display, with no separate tax line; this is not a tax-compliance determination.
- Serviceability uses a straight-line shortlist followed by estimated road routing, with a configurable radius (5 km default). Restaurant-specific radius is the MVP service-area model (D29, D34).
- Account deletion removes or anonymizes personal data; necessary order and financial records are retained for 6 months after processing the request (D30).
- Customers can cancel immediately before restaurant acceptance; the customer and restaurant are notified. After acceptance, only operations may cancel. The refund direction for a later online-payment release is noted in [Deferred Features](deferred-features.md).
- This project does not establish legal, tax, privacy, food-safety, or payment compliance for a real launch.

## Where the project is

Initiation and Requirements are complete and owner-approved as of 15 December 2026. The project overview, MVP scope, and acceptance examples form the published baseline. Design-stage questions remain in the Project Tracker. A technology stack is proposed, and no application code exists yet. The owner plans to operate and maintain the product after release. See [Project Tracker](project-tracker.md) for next steps and [SDLC Lifecycle Guide](SDLC%20Lifecycle%20Guide.md) for the project flow.

## Client project learning

Even a solo project benefits from lightweight controls: agree what to build, record important decisions, review requirements before relying on them, and check the result against the agreed scope. The owner fills the sponsor, product owner, and developer roles.
