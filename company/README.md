# BiteFlow AI delivery team

Use this as the operating guide for prompt-driven work in BiteFlow. The project manager coordinates specialist roles; reusable procedures live in `.agents/skills/`, and Codex agent profiles live in `.codex/agents/`.

This adapts the role, skill, and phase-playbook approach from `D:\Projects\ai_development_kit`. BiteFlow uses its existing tracker and approved docs instead of importing the kit's separate `node kit` state engine, `project/` tree, or generated agent mirrors.

## Resume the project

1. Read the root `AGENTS.md`, `README.md`, and [Project Tracker](../docs/project-tracker.md).
2. Follow [Resume and triage](process/resume-and-triage.md) to identify the current phase and next useful action.
3. Read only the relevant requirements, design, and engineering references for the task.
4. Keep approved requirements and D# decisions in `docs/`. The tracker is the status and open-question record.

## Current handoff

Initiation and Requirements are approved. The project is in Design. Continue with the Q# questions and M0 design artifacts listed in the tracker and [Milestone & Feature Delivery Plan](../docs/planning/milestone-feature-delivery-plan.md). UX and architecture work can overlap where their dependencies allow. No application source exists yet; implementation starts after the owner approves the Design baseline.

## Roles

- **Project manager:** coordinates work and is the user's point of contact.
- **UX designer:** defines journeys, screens, accessibility behavior, and wireframes.
- **Architect:** turns approved requirements into data, API, security, and architecture decisions.
- **Developer:** implements one focused vertical slice and its tests.
- **Reviewer:** independently checks a change and reports findings without editing it.
- **Tester:** verifies the running app against acceptance examples and failure cases.
- **DevOps:** makes local checks, deployment, backups, and recovery repeatable.

Use a specialist agent when the work is bounded and independent. Otherwise the project manager performs distinct role passes. No role may approve product behavior or a release on the owner's behalf.

## Working rules

- Do not ask again for information already in the approved docs or tracker.
- Ask the owner only when an unresolved choice affects product behavior, scope, architecture, security, cost, or data handling. Record accepted decisions as D39 onward and update affected reference docs.
- For substantial work, prepare a short plan and name the files and checks. Keep it with the issue or change record; skip formal paperwork for trivial edits.
- Keep work incremental and reviewable. Each application milestone should deliver a usable end-to-end slice, following the approved milestone plan.
- Do not claim verification without evidence. Never weaken checks to make a change pass.
- Keep credentials and production data out of the repository and agent context. External account creation, paid services, publishing, and production deployment require explicit owner approval.

## Process guides

Read the guide for the current activity:

1. [Resume and triage](process/resume-and-triage.md)
2. [Design](process/design.md)
3. [Build](process/build.md)
4. [Release](process/release.md)
5. [Deploy](process/deploy.md)
6. [Support and change](process/support.md)
