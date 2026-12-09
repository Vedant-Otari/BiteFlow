# Use Case Catalogue – BiteFlow

**Document ID:** BF-REQ-005  
**Version:** 0.1  
**Status:** Draft

## 1. Purpose
List the main interactions between actors and BiteFlow. Detailed use-case specifications can be expanded for complex workflows during analysis and design.

## 2. Actors
Customer; Restaurant User; Delivery Partner; Administrator; Payment Provider; Notification Provider; Mapping/Geocoding Provider.

## 3. Use case catalogue
| ID | Use case | Primary actor |
|---|---|---|
| UC-001 | Register and sign in | Customer |
| UC-002 | Manage delivery addresses | Customer |
| UC-003 | Discover restaurants | Customer |
| UC-004 | Browse restaurant menu | Customer |
| UC-005 | Manage cart | Customer |
| UC-006 | Checkout and place order | Customer |
| UC-007 | Pay online | Customer / Payment Provider |
| UC-008 | View order status | Customer |
| UC-009 | Cancel order where eligible | Customer |
| UC-010 | Apply to join BiteFlow | Restaurant Owner |
| UC-011 | Review restaurant application | Administrator |
| UC-012 | Manage restaurant profile and menu | Restaurant User |
| UC-013 | Process incoming order | Restaurant User |
| UC-014 | Manage delivery availability | Delivery Partner |
| UC-015 | Assign delivery partner | BiteFlow System / Administrator |
| UC-016 | Accept or decline delivery assignment | Delivery Partner |
| UC-017 | Confirm pickup and complete delivery | Delivery Partner |
| UC-018 | Manage platform participants | Administrator |
| UC-019 | Monitor orders and exceptions | Administrator |
| UC-020 | Send business-event notification | Notification Provider / System |

## 4. Detailed use case – UC-006 Checkout and place order

**Primary actor:** Customer  
**Supporting actors:** Payment Provider (for online payment)  
**Preconditions:**
- Customer is authenticated.
- Customer has selected a delivery address.
- Cart contains at least one item.
- Restaurant and items are eligible for ordering.

**Main flow:**
1. Customer opens checkout.
2. System validates restaurant status, serviceability, item availability, and current prices.
3. System calculates the order summary using configured pricing rules.
4. Customer confirms address and selects an available payment method.
5. System creates an order in the appropriate initial state.
6. For COD, system records the payment method and pending collection state.
7. For online payment, system initiates payment with the provider and processes the verified outcome.
8. System makes the order available to the restaurant when the applicable order/payment policy permits.
9. System displays order confirmation or a clear pending/failure result.

**Alternative and exception flows:**
- A menu item becomes unavailable before submission: reject checkout and ask the customer to update the cart.
- Price changes before submission: show the updated total and require customer confirmation.
- Restaurant becomes unavailable: prevent order submission.
- Online payment fails: record failure and provide a safe retry/cancel path without creating duplicate paid orders.
- Payment provider response is delayed: show a pending state and reconcile using verified provider status/webhook.
- Customer retries submission: prevent duplicate order creation through an idempotency mechanism.

**Postconditions:**
- A valid order and its item-price snapshot are persisted, or a clear failure/pending state is recorded.
- Payment state is tracked separately from order state.
- The customer can retrieve the resulting order status.

## 5. Detailed use case – UC-013 Process incoming order

**Primary actor:** Restaurant User

**Preconditions:** Restaurant is approved and active; an order has been routed to it.

**Main flow:**
1. Restaurant user views incoming order details.
2. Restaurant accepts the order within the configured acceptance window.
3. Restaurant updates preparation progress.
4. Restaurant marks the order ready for pickup.
5. System makes the order eligible for delivery pickup according to workflow rules.

**Alternative flows:**
- Restaurant rejects the order with a reason.
- Restaurant does not respond before timeout.
- Restaurant temporarily becomes unavailable.
- An item or operational issue requires intervention.

**Postconditions:** The order status and relevant timestamps are recorded; the customer and operational users receive applicable updates.

## 6. Detailed use case – UC-017 Confirm pickup and complete delivery

**Primary actor:** Delivery Partner

**Preconditions:** A delivery assignment has been accepted and the order is ready for pickup.

**Main flow:**
1. Delivery partner views pickup and drop-off details.
2. Delivery partner confirms collection from the restaurant.
3. System records pickup time and updates order/delivery progress.
4. Delivery partner proceeds to the customer.
5. Delivery partner confirms delivery completion using the configured completion process.
6. System records completion and updates the customer-facing order status.

**Alternative flows:** Customer unavailable, incorrect address, delivery partner cannot complete delivery, or an exception requires operations intervention.

**Postconditions:** Delivery outcome and status history are recorded; relevant notifications are generated.
