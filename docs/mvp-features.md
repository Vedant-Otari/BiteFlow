# MVP Features

**Author:** Vedant Otari  
**Version:** 1.1  
**Last updated:** 15 December 2026  
**Status:** Published

This document lists the features planned for BiteFlow's first usable release. The product owner has confirmed this scope and the blocking MVP rules. Design-stage decisions remain tracked in [Project Tracker](project-tracker.md).

## Customer

- Register and sign in with either email or phone using a one-time code. Codes expire after 10 minutes; up to 3 can be sent per email or phone in 15 minutes. Add the other contact method later. Account recovery is handled by an administrator after verification.
- Manage profile and delivery addresses.
- Request account and associated data deletion.
- Browse approved, available restaurants that serve the selected address.
- View restaurant details and menus; add items to a cart and check out.
- Pay by Cash on Delivery (COD).
- View order status milestones only; live partner map tracking is deferred.
- Receive in-app notifications and browser push notifications where permission is granted.
- Cancel immediately before the restaurant accepts the order; the restaurant and customer are notified.

## Restaurant

- Apply to join BiteFlow and wait for administrator approval.
- Manage restaurant profile, menu, prices, and item availability.
- Set weekly opening hours and manually pause or close ordering.
- Provide a preparation estimate shown to the customer.
- Receive orders through the dashboard and browser push notifications where permission is granted; play a sound alert while the dashboard is open.
- Accept or reject orders within 5 minutes. An unanswered order is cancelled and the customer is notified. Update preparation progress.

## Delivery partner

- Apply to join; an administrator reviews and approves the application.
- Set availability; receive dashboard and browser push notifications for delivery offers where permission is granted, with sound alerts while the dashboard is open.
- Receive offers sequentially after the order is ready, nearest eligible partner first by estimated road distance, and accept or decline within 2 minutes. Up to 5 unique eligible partners are tried before manual admin assignment; if fewer than 5 are eligible, the entire eligible pool is tried.
- View pickup and drop-off details, confirm pickup, and mark a delivery complete.

## Administrator and operations

- Review and approve or reject restaurant and delivery-partner applications.
- Approve delivery-partner applications with complete profile and contact details.
- Manage marketplace accounts and monitor orders and delivery progress.
- Receive an admin notification and manually assign a delivery partner when the eligible partner pool is exhausted or 5 offers expire or are declined.
- Handle exceptions and cancellations after restaurant acceptance.

## Shared behavior

- Restrict each user to actions and records allowed for their role.
- Determine restaurant serviceability using estimated road distance and a configurable radius with a 5 km default per restaurant.
- Keep one restaurant per cart; enforce no minimum order value.
- Block checkout if a cart item becomes unavailable until the customer removes or replaces it. Revalidate prices at checkout and show any revised total before order placement.
- Treat menu prices as tax-inclusive in the MVP; do not show a separate tax calculation or line. This is a learning-project scope assumption, not a tax-compliance determination.
- Charge 10% restaurant commission on the order subtotal, a fixed ₹20 delivery fee, and a ₹10 platform fee per customer order.
- Keep order state updates consistent and record key status changes.

**Not included in the MVP:** online payments, ratings and reviews, coupons, advanced search and filters, and native mobile apps. See [Deferred Features](deferred-features.md).
