# Project Scope – BiteFlow

**Document ID:** BF-PI-002  
**Version:** 0.2  
**Status:** Draft – business discovery baseline  
**Last updated:** 08 December 2026

## 1. Scope statement
BiteFlow is a multi-restaurant food delivery marketplace for the Indian market. The initial release will operate in one city and use a responsive web application. BiteFlow will manage the delivery-partner network and assign deliveries. Restaurants will register/apply and require administrator approval before activation.

## 2. In-scope capabilities

### 2.1 Customer experience
- Registration, login, logout, and profile management
- Manage one or more delivery addresses
- Discover eligible restaurants in the launch area
- Search and filter restaurants (final filters to be confirmed)
- View restaurant details and menus
- Manage cart and checkout
- Choose an available payment method (COD or online, subject to payment integration)
- Place orders and view order history/details
- View order status and delivery progress
- Request cancellation where permitted by defined business rules
- Submit ratings/reviews if included in the approved MVP backlog

### 2.2 Restaurant experience
- Submit restaurant registration/onboarding information
- Wait for administrator approval before activation
- Manage restaurant profile and operating status
- Manage menu categories, items, prices, and item availability
- Receive incoming orders
- Accept or reject orders according to business rules
- Update preparation progress and mark orders ready for pickup
- View current and historical orders

### 2.3 Delivery-partner experience
- Be created or onboarded into the platform
- Manage profile and availability
- Receive delivery assignments from BiteFlow
- Accept or decline assignments according to assignment rules
- Confirm restaurant pickup
- Update delivery progress and completion
- View assigned and completed deliveries

### 2.4 Administrator experience
- Secure administrator access
- Review and approve/reject restaurant applications
- Manage customer, restaurant, and delivery-partner accounts
- Monitor orders and delivery operations
- Assist with operational exceptions
- Manage selected platform configuration
- View basic operational reports

### 2.5 Shared platform capabilities
- Authentication and role-based authorization
- Input validation and consistent error handling
- Order lifecycle and status history
- Payment lifecycle and transaction references
- Notifications for important order events
- Audit trail for sensitive administrative and operational actions
- Logging and basic operational monitoring

## 3. Initial MVP boundary
The MVP should prioritize one complete, reliable order journey over a large collection of disconnected features.

**MVP journey:**
1. Approved restaurant publishes an available menu.
2. Customer selects a delivery address and browses eligible restaurants.
3. Customer adds available items to the cart and checks out.
4. Customer places an order using COD or the supported online payment flow.
5. Restaurant receives and accepts/rejects the order.
6. Restaurant prepares the order and marks it ready.
7. BiteFlow assigns an available delivery partner.
8. Delivery partner confirms pickup and updates delivery status.
9. Customer sees order progress and delivery completion.
10. The system records the final order and payment states.

Exact inclusion of ratings, reviews, coupons, and advanced search filters will be decided in the MVP backlog.

## 4. Out of scope for the initial release
- Native Android and iOS applications
- Grocery, pharmacy, parcel, and courier delivery
- Multi-country operations
- Multi-city operational launch (future architecture support is desired)
- Restaurant POS hardware integrations
- Subscription and loyalty programs
- Advanced AI recommendations
- Complex route optimization
- Franchise/white-label deployments
- Advanced financial settlement and accounting automation

## 5. Future candidates
- Multi-city and multi-zone operations
- Coupons, promotions, and loyalty
- Advanced restaurant recommendations
- Automated dispatch optimization
- Live map-based courier location visualization
- Restaurant analytics and settlement reports
- Customer support and dispute workflows
- Advanced fraud detection and risk controls

## 6. Scope assumptions and dependencies
- BiteFlow operates the delivery-partner network.
- Restaurants must be approved before they can receive orders.
- One city is used for the initial operational configuration.
- COD and online payment methods are planned.
- Payment gateway, maps/geocoding, and notification providers will be selected later.
- Delivery fees, restaurant commissions, tax treatment, cancellation windows, refund rules, and serviceability rules require business decisions.

## 7. Scope change control
Any proposed addition or change must be recorded and assessed for:
- Business value and stakeholder impact
- Development and testing effort
- Technical complexity and dependencies
- Security, privacy, and operational implications
- Impact on delivery milestones and existing features

Approved changes must update the relevant requirements, backlog, and documentation.

## 8. Acceptance of scope
This scope is a discovery baseline, not a final implementation contract. It will be reviewed after business requirements and MVP prioritization are completed.
