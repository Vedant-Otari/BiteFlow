# Decision Log – BiteFlow

**Document ID:** BF-PM-001  
**Version:** 0.1  
**Status:** Active  
**Last updated:** 08 December 2026

This log records material business and technical decisions, including their rationale and status. Update it when a decision is made, revised, or superseded.

| ID | Decision | Selected approach | Rationale | Status |
|---|---|---|---|---|
| BD-001 | Business model | Multi-restaurant marketplace | Supports the intended marketplace workflow with customers, restaurants, delivery partners, and administrators. | Accepted |
| BD-002 | Initial market | India | Establishes the initial business and localization context. | Accepted |
| BD-003 | Application type | Responsive web application | One web product can provide role-specific interfaces without building native apps initially. | Accepted |
| BD-004 | Delivery operating model | Platform-managed delivery | Enables BiteFlow to coordinate delivery assignments and tracking consistently. | Accepted |
| BD-005 | Restaurant onboarding | Self-registration/application with administrator approval | Allows restaurants to apply while preserving platform control over activation. | Accepted |
| BD-006 | Payment methods | COD and online payments | Supports common customer payment preferences; gateway selection remains open. | Accepted |
| BD-007 | Initial geography | One launch city, with future multi-city support considered in design | Keeps initial operations manageable without preventing later expansion. | Accepted |
| BD-008 | User interfaces | Customer website, restaurant dashboard, delivery-partner responsive dashboard, admin dashboard | Provides role-specific workflows in a web-based product. | Accepted |

## Open decisions
| ID | Topic | Decision needed |
|---|---|---|
| OD-001 | Launch city | Select the initial city and define serviceable areas/zones. |
| OD-002 | Revenue model | Define restaurant commission, delivery fee, platform fee, and other charges. |
| OD-003 | Payment provider | Select gateway and define payment authorization, capture, failure, refund, and webhook handling. |
| OD-004 | Delivery assignment | Define manual/automatic assignment, acceptance timeout, reassignment, and capacity rules. |
| OD-005 | Cancellation/refund policy | Define who can cancel, when cancellation is allowed, and applicable refund rules. |
| OD-006 | Restaurant operations | Define opening hours, preparation estimates, rejection reasons, and order acceptance timeout. |
| OD-007 | Delivery partner onboarding | Define eligibility, verification, approval, and availability rules. |
| OD-008 | Serviceability | Define how customer addresses are matched to restaurants and delivery areas. |

## Decision change process
When a decision changes, do not silently overwrite its history. Add the new decision or update the row with the date, rationale, and reference to the superseded decision.
