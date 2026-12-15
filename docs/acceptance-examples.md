# Acceptance Examples

**Author:** Vedant Otari  
**Version:** 0.1  
**Last updated:** 15 December 2026  
**Status:** Draft, for owner review

Acceptance examples turn the confirmed MVP rules into cases that can be checked. The owner reviews them to close the requirements gate. During build, a slice is done when its examples pass. They cover decided rules only (D#). Gaps point to open questions (Q#) in the [Project Tracker](project-tracker.md). All data is fake.

## Sign-in

| # | Given | When | Then |
|---|---|---|---|
| A1 | A new user enters `asha@example.com` | They request a code | A code is sent and is valid for 10 minutes (D15) |
| A2 | Three codes were sent to the same email or phone in the last 15 minutes | A fourth code is requested | No code is sent and the user is asked to try later (D15) |
| A3 | A code was issued 11 minutes ago | The user submits it | Sign-in fails; the user may request a new code within the send limit |

## Discovery

| # | Given | When | Then |
|---|---|---|---|
| A4 | Restaurant "Test Dhaba" is approved, open, and uses the 5 km default radius | A customer selects an address 4 km away by road | The restaurant is shown (D13; distance method: Q8) |
| A5 | The same restaurant | The customer's address is 6 km away by road | The restaurant is not shown |
| A6 | The restaurant is paused or outside its weekly hours | A customer browses | It is not available for ordering (D11) |
| A7 | A restaurant application is still pending | A customer browses | The restaurant is not shown (D4) |

## Ordering

| # | Given | When | Then |
|---|---|---|---|
| A8 | A cart subtotal of ₹300 | The customer checks out | The customer pays ₹330 by COD (₹300 + ₹20 delivery + ₹10 platform) and a ₹30 commission is recorded for the restaurant (D5, D8; taxes: Q6) |
| A9 | The customer taps "Place order" twice or the request is retried | The second request arrives | Only one order exists |
| A10 | The restaurant has not responded | 5 minutes pass after the order is placed | The order is cancelled and the customer gets an in-app notification (D11) |
| A11 | The restaurant rejects the order | — | The customer sees the rejected status and an in-app notification |
| A12 | The restaurant has not accepted yet | The customer cancels | Cancellation is allowed (D10; immediate or reviewed: Q7) |
| A13 | The restaurant has accepted | The customer tries to cancel | It is refused; only operations can cancel (D10) |

## Delivery

| # | Given | When | Then |
|---|---|---|---|
| A14 | An order is marked ready and two eligible partners are available | The offer is made | Only one partner receives it, and it expires after 2 minutes (D9; eligibility: Q4) |
| A15 | That partner declines or the offer expires | — | The order is offered to the next eligible partner (D9) |
| A16 | No partner accepts | Offers run out | The order is flagged for manual assignment by an administrator (D9; trigger: Q4) |
| A17 | A partner's offer expired | They tap "Accept" late | The acceptance is refused and the order is not assigned to them |
| A18 | A partner has accepted | They confirm pickup, then delivery | The customer sees each status, ending with "Delivered" |

## Access and administration

| # | Given | When | Then |
|---|---|---|---|
| A19 | Customer A is signed in | A requests customer B's order by ID | Access is denied and no order data is returned |
| A20 | A restaurant user is signed in | They try to edit another restaurant's menu | Access is denied |
| A21 | A delivery partner's application is pending | Orders become ready nearby | The partner receives no offers (D12) |
| A22 | An administrator approves a restaurant application | — | The restaurant can go live (D4) |
| A23 | A user requests account deletion | — | The request is recorded for processing (D17; what is kept: Q9) |

Add or change examples when a Q# is answered. Each example should map to at least one automated test once code exists.
