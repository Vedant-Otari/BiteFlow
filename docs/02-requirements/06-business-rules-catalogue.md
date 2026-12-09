# Business Rules Catalogue – BiteFlow

**Document ID:** BF-REQ-006  
**Version:** 0.1  
**Status:** Draft – proposed rules and open policy decisions

## 1. Purpose
Maintain explicit, uniquely identified business rules. Business rules constrain how the marketplace operates and should be referenced by functional requirements and tests.

## 2. Proposed baseline rules
| ID | Rule | Status |
|---|---|---|
| RULE-001 | A restaurant must be approved by an administrator before it is visible as orderable. | Proposed baseline |
| RULE-002 | A restaurant must be active/open and serviceable for the selected delivery address to accept a new order. | Proposed baseline |
| RULE-003 | A customer checkout must revalidate item availability and prices; cart contents alone are not authoritative. | Proposed baseline |
| RULE-004 | An order must retain a snapshot of item names, quantities, and prices at purchase time. | Proposed baseline |
| RULE-005 | Order status and payment status must be represented separately. | Proposed baseline |
| RULE-006 | Only authorized restaurant users may process orders belonging to their restaurant. | Proposed baseline |
| RULE-007 | Only the assigned delivery partner or authorized operations user may update a delivery assignment. | Proposed baseline |
| RULE-008 | Order and delivery status changes must follow explicitly permitted transitions and be timestamped. | Proposed baseline |
| RULE-009 | Payment-provider notifications must be verified before changing payment state. | Proposed baseline |
| RULE-010 | Repeated checkout/payment callbacks must not create duplicate orders or duplicate payment effects. | Proposed baseline |

## 3. Policy decisions still open
| ID | Topic | Questions to resolve |
|---|---|---|
| POL-001 | Cart policy | Can a cart contain items from multiple restaurants? Recommended: one restaurant per cart for MVP. |
| POL-002 | Restaurant acceptance | How long does a restaurant have to accept/reject an order? What happens on timeout? |
| POL-003 | Delivery assignment | Is assignment automatic, manual, or hybrid? What is the offer timeout and reassignment policy? |
| POL-004 | Delivery eligibility | How are partner proximity, capacity, availability, and service zones considered? |
| POL-005 | Serviceability | Is delivery eligibility based on radius, polygon zones, distance, or a combination? |
| POL-006 | Fees and commission | How are delivery fee, platform fee, restaurant commission, taxes, and discounts calculated? |
| POL-007 | Cancellation | Which actor may cancel at each order state, and what reason is required? |
| POL-008 | Refunds | Which events trigger a refund, how is the amount calculated, and how is status reconciled? |
| POL-009 | COD | Is COD allowed for every order/address/customer? How is cash collection reconciled? |
| POL-010 | Delivery completion | What proof or confirmation is required to mark an order delivered? |
| POL-011 | Restaurant hours | How are opening hours, holidays, temporary closures, and preparation times represented? |
| POL-012 | Customer support | Who handles disputes, missing items, late deliveries, and failed delivery attempts? |

## 4. Rule governance
Rules should be approved by the product/business owner before being treated as final. When a rule changes, update affected requirements, use cases, UI behavior, test cases, and the decision log.
