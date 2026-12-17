# SDLC Lifecycle Guide – BiteFlow

**Author:** Vedant Otari
**Version:** 1.0
**Last updated:** 17 December 2026
**Status:** Published

## Purpose

The software development life cycle (SDLC) describes how BiteFlow moves from an idea to a product that can be released, operated, and improved. Each stage has a clear purpose and review outcome. The process is intentionally lightweight for a solo-developer project, but important decisions, requirements, and review evidence are recorded.

## BiteFlow lifecycle

```mermaid
flowchart LR
    A[Initiate] --> B[Requirements]
    B --> C[Design]
    C --> D[Build]
    D --> E[Test and review]
    E -->|Fix or improve| D
    E --> F[Release]
    F --> G[Operate and maintain]
    G -->|Feedback and new needs| B
```

| Stage | Main question | BiteFlow activities | Exit evidence |
|---|---|---|---|
| Initiate | Why are we building this, for whom, and within what boundaries? | Define the problem, users, goals, scope, assumptions, and constraints. | Owner-approved project overview. |
| Requirements | What must the product do, and what rules must it follow? | Define MVP features, business rules, exclusions, and acceptance examples. | Owner-approved requirements baseline and acceptance examples. |
| Design | How will the product be structured and how will each requirement be implemented? | Define architecture, order lifecycle, data model, authorization, API contracts, integrations, and UI flows. | Reviewed design decisions and implementation-ready specifications. |
| Build | Can we implement the designed behavior in working software? | Implement small, end-to-end slices; keep code reviewable and maintainable. | Working features with automated checks. |
| Test and review | Does the implementation satisfy the agreed behavior and quality expectations? | Test acceptance examples, permissions, failure paths, integration behavior, and regression cases; review the result against requirements. | Test results, resolved defects, and owner review. |
| Release | Can this version be deployed and recovered safely? | Prepare environment and configuration, deploy, verify critical journeys, and document rollback/recovery. | Release record and deployment verification. |
| Operate and maintain | Is the product healthy, and what should improve next? | Monitor, handle incidents and feedback, maintain dependencies and backups, and prioritize changes. | Operational notes and an updated backlog. |

## How the work moves

BiteFlow will use an iterative, incremental approach:

1. Select a small, valuable slice of the product.
2. Confirm its requirements and relevant design decisions.
3. Implement the slice and run automated and manual checks.
4. Review it against the acceptance examples.
5. Fix defects and incorporate approved feedback.
6. Merge and release when the release criteria are met.

Testing is continuous; it is not postponed until all development is finished. Build and test activities can repeat within a feature, while release remains a deliberate readiness decision. Feedback from operation may lead to new or changed requirements, which are assessed and recorded before implementation.

## Roles and decision-making

The project owner is the product decision-maker and solo developer. AI tools may assist with research, planning, implementation, and review, but the owner remains responsible for decisions, verification, and release approval.

Record important product and technical decisions in the project documentation. When an approved requirement changes, update the source-of-truth documentation and assess its impact on related design, implementation, and tests.

## Current project status

**Completed:** Initiation and Requirements

As of 17 December 2026:

- **Initiation:** complete. The project overview was approved as the Initiation baseline.
- **Requirements:** complete. Requirements and acceptance examples A1-A28 were owner-approved and published on 15 December 2026. Design refinements A14 and A29 record D42 and D43 without reopening that baseline.
- **Design:** M0 proposal prepared for owner review. Q8, Q12, Q14, Q15, and Q17 were answered on 17 December 2026 and recorded as D39-D43. Application implementation has not started; the Design baseline still needs owner approval.
- **Build, Test, Release, and Operate:** not started. No application source code has been implemented yet.

The phase status and outstanding decisions are maintained in the [Project Tracker](project-tracker.md). The agreed product scope is described in [MVP Features](mvp-features.md) and [Deferred Features](deferred-features.md).

## Working principles

- Keep the MVP focused; defer features that are not required to validate the core marketplace journey.
- Prefer a complete, testable vertical slice over implementing many disconnected components.
- Treat documented requirements and decisions as the baseline; do not silently change business rules in code.
- Keep security, authorization, validation, and failure handling in the design and implementation from the beginning.
- Use automated tests for repeatable behavior and manual owner review for product usability and acceptance.
- Keep deployment, backups, monitoring, and recovery in scope before a real release.

---

This guide defines the lifecycle and working method. It does not claim that future stages have been completed; project progress is tracked separately in the Project Tracker.
