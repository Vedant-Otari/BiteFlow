# MVP Features

**Author:** Vedant Otari  
**Version:** 0.1  
**Last updated:** 12 December 2026  
**Status:** Draft

This document lists the features planned for BiteFlow's first usable release. The product owner has confirmed this scope; the detailed rules and values remain subject to the open items in [Product Requirements](product-requirements.md).

## Customer

- Register and sign in with either email or phone using a one-time code; add the other contact method later.
- Manage profile and delivery addresses.
- Request account and associated data deletion; retention exceptions and timeframes need further review.
- Browse approved, available restaurants that serve the selected address.
- View restaurant details and menus; add items to a cart and check out.
- Pay by Cash on Delivery (COD).
- View order status and receive in-app notifications.
- Request cancellation before the restaurant accepts the order.

## Restaurant

- Apply to join BiteFlow and wait for administrator approval.
- Manage restaurant profile, menu, prices, and item availability.
- Set weekly opening hours and manually pause or close ordering.
- Provide a preparation estimate.
- Receive orders and accept or reject them within a configurable response window; update preparation progress.

## Delivery partner

- Apply to join; an administrator reviews and approves the application.
- Set availability, receive delivery offers one at a time, and accept or decline.
- View pickup and drop-off details, confirm pickup, and mark a delivery complete.

## Administrator and operations

- Review and approve or reject restaurant and delivery-partner applications.
- Manage marketplace accounts and monitor orders and delivery progress.
- Assign a delivery partner manually when automatic offers do not work.
- Handle exceptions and cancellations after restaurant acceptance.

## Shared behavior

- Restrict each user to actions and records allowed for their role.
- Determine restaurant serviceability using a configurable distance radius.
- Charge restaurant commission and customer fees; exact amounts are not set yet.
- Keep order state updates consistent and record key status changes.

**Not included in the MVP:** online payments, ratings and reviews, coupons, advanced search and filters, and native mobile apps. See [Deferred Features](deferred-features.md).
