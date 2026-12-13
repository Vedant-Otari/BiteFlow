# MVP Features

**Author:** Vedant Otari  
**Version:** 0.2  
**Last updated:** 13 December 2026  
**Status:** Draft

This document lists the features planned for BiteFlow's first usable release. The product owner has confirmed this scope; the detailed rules and values remain subject to the open items in [Product Requirements](product-requirements.md).

## Customer

- Register and sign in with either email or phone using a one-time code. Codes expire after 10 minutes; up to 3 can be sent per email or phone in 15 minutes. Add the other contact method later. Account recovery is handled by an administrator after verification.
- Manage profile and delivery addresses.
- Request account and associated data deletion; retention exceptions and timeframes need further review.
- Browse approved, available restaurants that serve the selected address.
- View restaurant details and menus; add items to a cart and check out.
- Pay by Cash on Delivery (COD).
- View order status and receive in-app notifications.
- Request cancellation before the restaurant accepts the order.
- Request account and associated data deletion; retention exceptions and timeframes need further review.

## Restaurant

- Apply to join BiteFlow and wait for administrator approval.
- Manage restaurant profile, menu, prices, and item availability.
- Set weekly opening hours and manually pause or close ordering.
- Provide a preparation estimate shown to the customer.
- Receive orders and accept or reject them within 5 minutes. An unanswered order is cancelled and the customer is notified. Update preparation progress.

## Delivery partner

- Apply to join; an administrator reviews and approves the application.
- Set availability, receive delivery offers one at a time after the order is ready, and accept or decline within 2 minutes.
- View pickup and drop-off details, confirm pickup, and mark a delivery complete.

## Administrator and operations

- Review and approve or reject restaurant and delivery-partner applications.
- Approve delivery-partner applications with complete profile and contact details.
- Manage marketplace accounts and monitor orders and delivery progress.
- Assign a delivery partner manually when automatic offers do not work.
- Handle exceptions and cancellations after restaurant acceptance.

## Shared behavior

- Restrict each user to actions and records allowed for their role.
- Determine restaurant serviceability using estimated road distance and a configurable radius with a 5 km default per restaurant.
- Charge 10% restaurant commission on the order subtotal, a fixed ₹20 delivery fee, and a ₹10 platform fee per customer order.
- Keep order state updates consistent and record key status changes.

**Not included in the MVP:** online payments, ratings and reviews, coupons, advanced search and filters, and native mobile apps. See [Deferred Features](deferred-features.md).
