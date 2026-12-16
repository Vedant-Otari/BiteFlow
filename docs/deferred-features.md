# Deferred Features

**Author:** Vedant Otari  
**Version:** 1.2<br>
**Last updated:** 16 December 2026<br>
**Status:** Published

These items are outside the confirmed MVP. They may be reconsidered later; none has a committed release date.

| Feature or decision | Current position | Revisit |
|---|---|---|
| Online payments | MVP supports COD only. | After the MVP; choose a provider and payment/refund workflow before building. Noted direction: full refund when an order is rejected, times out, or is cancelled before acceptance; other cases are handled individually. |
| Ratings and reviews | Not in the MVP. | Reconsider after the core ordering journey works. |
| Coupons and promotions | Not in the MVP. | Reconsider after the core ordering journey works. |
| Advanced search and filters | Basic restaurant discovery only; advanced filters are deferred. | Reconsider after the core ordering journey works. |
| Native mobile apps | Responsive web application is the first release. | Reassess from user feedback and project capacity. |
| Phone OTP | MVP sign-in uses email OTP only. | Reconsider after selecting a provider and meeting applicable sender/template prerequisites. |
| Account recovery | Out of MVP scope. | Revisit in a later phase and define a verified recovery process before implementation. |
| Admin reporting | Excluded from the MVP (D38). | Reconsider only through a later scope decision. |

Changing this list changes scope. The owner should review the effect on requirements, design, code, and schedule before adding a deferred feature to the MVP.
