# Acceptance Examples

**Author:** Vedant Otari  
**Version:** 1.2<br>
**Last updated:** 17 December 2026<br>
**Status:** Published — owner-approved Requirements baseline with Design refinements

Acceptance examples turn the confirmed MVP rules into cases that can be checked. The owner approved examples A1–A28 on 15 December 2026 as part of the Requirements baseline. A14 was clarified for D42 and A29 was added for D43 during Design on 17 December 2026; these refinements do not reopen the Requirements baseline. During build, a slice is done when its applicable examples pass. All data is fake.

## Sign-in

| # | Given | When | Then |
|---|---|---|---|
| A1 | A new user enters `asha@example.com` | They request a code | A code is sent and is valid for 10 minutes (D15) |
| A2 | Three codes were sent to the same email in the last 15 minutes | A fourth code is requested | No code is sent and the user is asked to try later (D15, D37) |
| A3 | A code was issued 11 minutes ago | The user submits it | Sign-in fails; the user may request a new code within the send limit |
| A29 | A new email OTP was issued; the user has submitted four incorrect codes for that challenge | They submit a fifth incorrect code, then try the previously issued correct code | The challenge is invalidated and the correct code is rejected; a new code is required, subject to the existing send limit (D43) |

## Discovery

| # | Given | When | Then |
|---|---|---|---|
| A4 | Restaurant "Test Dhaba" is approved, open, and uses the 5 km default radius | A customer selects an address 4 km away by road | The restaurant is shown using the approved straight-line shortlist and road-routing approach (D13, D29) |
| A5 | The same restaurant | The customer's address is 6 km away by road | The restaurant is not shown |
| A6 | The restaurant is paused or outside its weekly hours | A customer browses | It is not available for ordering (D11) |
| A7 | A restaurant application is still pending | A customer browses | The restaurant is not shown (D4) |

## Ordering

| # | Given | When | Then |
|---|---|---|---|
| A8 | A cart subtotal of ₹300 with tax-inclusive menu prices | The customer checks out | The customer pays ₹330 by COD (₹300 + ₹20 delivery + ₹10 platform); no separate tax line is shown and ₹30 commission is recorded for the restaurant (D5, D8, D27) |
| A9 | The customer taps "Place order" twice or the request is retried | The second request arrives | Only one order exists |
| A10 | The restaurant has not responded | 5 minutes pass after the order is placed | The order is cancelled and the customer gets an in-app notification (D11) |
| A11 | The restaurant rejects the order | — | The customer sees the rejected status and an in-app notification |
| A12 | The restaurant has not accepted yet | The customer cancels | The order is cancelled immediately and both customer and restaurant are notified (D28) |
| A13 | The restaurant has accepted | The customer tries to cancel | It is refused; only operations can cancel (D10) |

## Delivery

| # | Given | When | Then |
|---|---|---|---|
| A14 | An order is marked ready; two partners otherwise qualify, but the nearest location is 121 seconds old and the next-nearest was refreshed 30 seconds ago | The offer is made | The stale partner is excluded; only the nearest fresh eligible partner receives the offer, and it expires after 2 minutes. Partners must be approved, online, available, fresh within 120 seconds, and within the order's serviceable area (D25, D42) |
| A15 | A partner declines or the offer expires | — | The order is offered to the next nearest eligible partner, without offering to the same partner twice for this order (D25) |
| A16 | Five offers expire or are declined, or all available eligible partners have been tried | No partner accepts | The order enters manual assignment and an administrator is notified (D25) |
| A17 | A partner's offer expired | They tap "Accept" late | The acceptance is refused and the order is not assigned to them |
| A18 | A partner has accepted a COD order | They confirm pickup, then mark it Delivered | The customer sees each status milestone, ending with "Delivered"; the partner confirms full COD collection; no live location map is shown (D23, D36) |

## Access and administration

| # | Given | When | Then |
|---|---|---|---|
| A19 | Customer A is signed in | A requests customer B's order by ID | Access is denied and no order data is returned |
| A20 | A restaurant user is signed in | They try to edit another restaurant's menu | Access is denied |
| A21 | A delivery partner's application is pending | Orders become ready nearby | The partner receives no offers (D12) |
| A22 | An administrator approves a restaurant application | — | The restaurant can go live (D4) |
| A23 | A user requests account deletion | The request is processed | Personal data is removed or anonymized; necessary order/financial records are retained for 6 months after processing the request (D17, D30) |

## Cart, checkout and notifications

| # | Given | When | Then |
|---|---|---|---|
| A24 | A customer has items from Restaurant A in the cart | They try to add an item from Restaurant B | The cart does not mix restaurants; the customer must clear or complete the existing cart first (D26) |
| A25 | A customer has a cart below any suggested order threshold | They check out | Checkout is not blocked by a minimum order value (D26) |
| A26 | A cart contains an item that is now unavailable | The customer checks out | Checkout is blocked until the customer removes or replaces the unavailable item (D26) |
| A27 | An item's price changed after it was added to the cart | The customer checks out | The updated total is shown and must be confirmed before the order is placed (D26) |
| A28 | A restaurant or delivery partner has granted browser notification permission | A new order or delivery offer arrives while the dashboard is closed | A browser push notification is sent; in-app notification remains available if push is unavailable or permission is denied. Sound alerts play while the dashboard is open (D24) |

Each example should map to at least one automated test once code exists.
