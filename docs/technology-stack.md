# Technology Stack

**Author:** Vedant Otari  
**Version:** 0.1  
**Last updated:** 12 December 2026  
**Status:** Draft; stack not selected

This document will record the languages, frameworks, libraries, data stores, and hosting used to build and run BiteFlow. The project owner deferred the selection until the design phase. No technology choices below are approved.

## Decisions to make during design

| Area | Choice | Notes to consider |
|---|---|---|
| Frontend framework and language | Not selected | Responsive customer site and role-based dashboards; solo-developer familiarity and learning goals. |
| Backend framework and language | Not selected | Authentication, role access, ordering, payment records, and integrations. |
| Database | Not selected | Relational data for users, restaurants, menus, orders, delivery, and status history. |
| UI and utility libraries | Not selected | Accessibility, mobile layouts, forms, validation, and maintainability. |
| Authentication and one-time codes | Not selected | Users can register with email or phone and verify using a one-time code. |
| Maps and distance calculation | Not selected | Needed to apply each restaurant's serviceability radius. |
| Notifications | Not selected | MVP direction is in-app notifications. |
| Hosting and deployment | Not selected | Select a practical path for development, release, configuration, backups, and monitoring. |
| Testing tools | Not selected | Support checks at component, API, and end-to-end levels as appropriate. |

## Selection criteria

- A solo developer can build and maintain it.
- It supports the MVP's role-based workflows and order lifecycle.
- It has clear documentation and a learning path.
- Deployment and operating costs are manageable for a learning project.
- Security updates, testing, backups, and future change are practical.

The stack decision belongs to system design. Record the selected tools and the reason for each here after the owner reviews the proposal. See [SDLC Lifecycle Guide](SDLC%20Lifecycle%20Guide.md) for the phase flow.
