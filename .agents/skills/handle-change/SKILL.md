---
name: handle-change
description: Assess a new request, changed behavior, or added feature against BiteFlow's approved scope before implementation.
---
# Handle a change

1. Compare the request with `docs/mvp-features.md`, `docs/deferred-features.md`, acceptance examples, tracker decisions, and the current design/code.
2. Identify affected users, behavior, acceptance examples, architecture, data/security, milestones, cost, and prior approvals.
3. Classify as a defect within approved behavior, a design detail, or a material scope/policy change.
4. For a material change, present the owner with the impact and options (now, later, or decline). Do not implement unapproved product behavior.
5. Record an accepted decision as D39 onward and update canonical requirements, tracker, and repeated engineering references before implementation.
6. Update the plan and verification evidence. Recheck release readiness if the change affects a released journey.
