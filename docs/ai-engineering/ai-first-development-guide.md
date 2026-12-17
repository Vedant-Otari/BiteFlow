# AI-First Development Guide

## Purpose

This guide describes how AI should help develop and maintain BiteFlow. It is about the development workflow only; it does not propose AI features for the BiteFlow product.

The target workflow is: describe a feature, change, or issue in plain language; have the coding agent understand the request, make and verify the change, and prepare a commit; review and approve the result; then release it through the project's deployment process. The owner remains responsible for product decisions and approves externally visible releases.

**Project status:** BiteFlow is entering Design and has no application code yet. The Technology Stack is still a proposed baseline. Set up the workflow incrementally as the repository and applications are created; do not treat future tools or checks below as already available.

## The working setup

### 1. Keep project context in the repository

The agent needs a small, reliable set of instructions and references:

- **Root `AGENTS.md`:** what BiteFlow is, how the agent should work, where authoritative information lives, current phase, and actions requiring owner approval.
- **Product context:** [Project Overview](../project-overview.md), [MVP Features](../mvp-features.md), [Deferred Features](../deferred-features.md), [Acceptance Examples](../acceptance-examples.md), and [Project Tracker](../project-tracker.md). Decisions and unresolved questions belong in the tracker; unresolved behavior must not be invented.
- **Engineering context:** [Technology Stack](../technology-stack.md), then approved architecture, API/data design, and security requirements as they are produced.
- **Code context:** source, tests, migrations, scripts, and CI configuration once they exist. The agent should inspect these before changing code.

Keep detailed rules in their relevant documents and link to them from `AGENTS.md`; avoid copying the same facts into multiple instructions. Update the source documents when an approved decision changes. AI summaries and generated plans are not sources of truth.

### 2. Use one primary coding agent

Choose one agent that can read and edit the repository, run approved local commands, use Git, and show a reviewable diff. Configure it to read `AGENTS.md` at the start of each task. Keep its permissions limited to the repository and local/test environments; do not give it production credentials or data.

Use the project manager as the coordinator and user-facing assistant. Codex specialist definitions are stored in `.codex/agents/`; the project manager can dispatch a bounded role when supported, or perform that specialist pass itself. Keep one implementer per overlapping file set. Agents can recommend and report; they cannot approve product decisions, merge protected changes, or release BiteFlow.

### 3. Add reusable skills

Skills are short, repeatable procedures the agent uses for recurring work. Portable Codex skills live in `.agents/skills/<name>/SKILL.md`; keep their content linked to canonical project docs. BiteFlow's initial skills cover:

- **Feature/change delivery:** trace a request to approved requirements, plan the change, implement a focused slice, update relevant docs, and report results.
- **Issue investigation:** reproduce the issue, find its cause, make a focused fix, and add regression coverage.
- **Testing and review:** choose configured checks, inspect the diff, and report evidence, risks, and anything not verified.

Add framework-specific skills for the approved frontend, backend, database, and deployment conventions after those exist. Skills should point to canonical project documents rather than restating them.

### 4. Make repeatable work deterministic

As the application is bootstrapped, provide documented scripts for setup, formatting/linting, type checks, tests, builds, and local database work. Add CI (for example, workflows under `.github/workflows/`) to run the required checks for proposed changes. Use local or disposable test data. The agent must discover and use configured scripts rather than assume commands exist.

Later, add fast Git hooks or browser automation if they address a demonstrated need. External integrations should be read-only and narrowly scoped by default. MCP, retrieval databases, and multi-agent orchestration are optional; none is needed for the initial repository workflow.

## Request-to-release workflow

For a request such as "I want this feature," "make this change," or "check this issue," the agent should:

1. **Understand:** read `AGENTS.md`, inspect the relevant requirements, decisions, open questions, code, and tests. Restate the expected outcome and identify ambiguities.
2. **Plan:** for meaningful changes, outline the approach, affected areas, risks, and checks. Proceed directly for small, low-risk work within approved requirements. Stop for owner input when product behavior, scope, architecture, security boundaries, cost, or data handling needs a decision.
3. **Change:** work on a focused branch, implement the smallest complete change, and avoid unrelated edits or unapproved dependencies.
4. **Verify:** run relevant configured checks and tests, inspect the results, and review the final diff. Fix failures caused by the change. Clearly report checks that could not run; never claim unrun checks passed.
5. **Record:** update affected requirements, design, setup, or operational documentation when approved behavior or engineering decisions change. Keep unresolved questions open.
6. **Commit and present:** commit the verified work on the feature branch when the repository workflow is configured. Present a concise summary, commit/branch or pull request, checks and results, limitations, and any decision needed from the owner.
7. **Approve and ship:** the owner reviews and approves the change. Only then merge and deploy through the configured release workflow. The release process runs deployment checks and reports the result. Production actions, destructive data changes, and irreversible operations always require explicit owner approval.

The normal goal is to automate steps 1-6 within the configured permissions, leaving the owner a clear review and approval point before shipping. A request is not permission to invent a missing product rule or to bypass a failed check.

## Build-up plan

Implement this setup in stages as the project advances:

1. **Design stage:** maintain concise root instructions; resolve relevant design questions; record approved architecture, data, API, and security decisions in project docs.
2. **Repository and application setup:** configure repository instructions, specialist roles, and reusable skills; establish branches, local secrets, and a review/commit convention.
3. **Application skeleton:** add documented local setup and check scripts, a test environment, baseline tests, and CI. Confirm the agent can run them and produce a reviewable branch/commit.
4. **Delivery:** add deployment automation only after the hosting and release process are selected. Keep deployment credentials out of the coding agent's routine environment; require owner approval before production release.
5. **Improve from experience:** add specialist skills, agents, hooks, browser automation, or integrations only when repeated tasks show a clear benefit.

Starting AI workflow setup before Design is complete may require rework as architecture and repository conventions settle. Keep the setup lightweight until those decisions are made.

## Definition of a good handoff

Every completed task should tell the owner what changed, where to review it, which checks actually ran and their results, and what remains uncertain or needs approval. The diff should match the request, relevant documentation should agree with the implementation, and no secret or production data should enter the repository or AI context.

The intended outcome is a solo developer who can direct work in plain language and receive a tested, committed, reviewable change, while retaining control of product decisions and release approval.

## BiteFlow's AI software company workflow

This repository uses the lightweight role-and-skill model from the AI Development Kit, adapted to BiteFlow's existing records. The project manager coordinates discovery, UX, architecture, development, review, testing, and operations. Specialist instructions are in [`company/roles/`](../../company/roles/), Codex agent profiles are in [`.codex/agents/`](../../.codex/agents/), and reusable procedures are in [`.agents/skills/`](../../.agents/skills/).

The current project is already past Kickoff and Requirements. Resume at Design, using the approved baseline in `docs/`, the open Q# items in the tracker, and the M0 design outputs in the milestone plan. Do not recreate the starter kit's separate `project/requirements.md`, `project/state.json`, or gate engine: BiteFlow's tracker and approved documents remain the source of truth.

For every substantial work item, the project manager reads the relevant requirements and decisions, asks only about unresolved behavior that affects the result, prepares a reviewable plan, routes focused work to specialists, and reports checks and evidence. Product decisions, Design approval, and release approval remain with the owner. Skill and agent files are instructions, not proof that work was performed; report what actually ran or was reviewed.
