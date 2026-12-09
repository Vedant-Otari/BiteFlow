# Requirements Traceability Matrix (RTM) – BiteFlow

**Document ID:** BF-REQ-007  
**Version:** 0.1  
**Status:** Draft

## 1. Purpose
Trace business needs through stakeholder, system, and software requirements to verification. This helps identify missing coverage and assess the impact of changes.

## 2. Initial traceability
| Business Req. | Stakeholder Req. | System Req. | Software Req. | Verification idea |
|---|---|---|---|---|
| BR-001 Restaurant discovery | STK-001 | SYS-004, SYS-005 | FR-RES-001 to FR-RES-003 | Integration/API and UI tests for address serviceability and listing |
| BR-002 Place orders | STK-002, STK-003, STK-005 | SYS-006, SYS-007, SYS-008 | FR-CART-001 to FR-ORD-008; FR-PAY-001 to FR-PAY-006 | Checkout, duplicate-submit, payment success/failure tests |
| BR-003 Restaurant approval | STK-006, STK-011 | SYS-003 | FR-ADM-001 | Approval workflow and access-control tests |
| BR-004 Menu management | STK-007 | SYS-005 | FR-RES-005 | Restaurant ownership and menu availability tests |
| BR-005 Restaurant order processing | STK-008 | SYS-009 | FR-ORD-003 to FR-ORD-006 | Order accept/reject/preparation workflow tests |
| BR-006 Delivery assignment | STK-009 | SYS-010, SYS-011 | FR-DEL-001 to FR-DEL-006 | Assignment, timeout, reassignment, pickup tests |
| BR-007 Order tracking | STK-004, STK-010 | SYS-012, SYS-013 | FR-ORD-006, FR-ORD-007, FR-DEL-007, FR-NOT-001 | Status history and customer visibility tests |
| BR-009 Admin operations | STK-011, STK-012, STK-013 | SYS-014, SYS-015 | FR-ADM-002, FR-ADM-003, FR-AUD-001 | Admin authorization and audit tests |

## 3. Traceability maintenance
- Add links from every approved requirement to one or more test cases.
- Mark requirements as proposed, approved, implemented, verified, or deferred.
- Review the matrix whenever requirements or scope change.
- A requirement without verification coverage must be treated as a gap before release.
