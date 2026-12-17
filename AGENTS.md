# BiteFlow Assistant Notes

BiteFlow is a solo-developer learning project for a food delivery marketplace in India. The user is the sponsor, product owner, and developer. Assistants can draft, recommend, and implement; only the user decides product behavior, scope, and approvals.

## Project state

Start with [README](README.md), then review the short docs under `docs/`. Initiation and Requirements are owner-approved and baselined; the project is entering Design. Treat proposed design choices as proposals until the owner records a decision in the project tracker.

## Working approach

- Keep documentation in Markdown and keep it concise. The core set is the project overview, product requirements (MVP features, deferred features, acceptance examples), project tracker, and SDLC lifecycle guide.
- Decisions (`D#`) and open questions (`Q#`) live in the project tracker. When a business value changes, also update the engineering reference docs that repeat it (mind map, security overview, interview prep).
- Do not create PDFs or document-ID headers. Use short `D#` references for decisions when useful.
- Do not invent business policies. Leave unresolved behavior open or configurable until the user decides it.
- For meaningful scope or policy changes, update the product requirements and tracker so the current direction stays clear.
- Keep the user aware of an open phase gate when work starts early, and record the trade-off in the tracker when it matters.
- Examples must use fake data. Do not add credentials or secrets.
- Do not claim legal, tax, privacy, food-safety, or payment compliance; a real launch needs separate review.
- Do not edit generated files or remove project history unless the user asks.

## AI delivery team

- Treat the project manager as the primary assistant and the user's single point of contact. For each prompt, inspect the current tracker state and relevant source documents before acting; do not repeat questions already answered there.
- Use the role instructions in `company/roles/` and the reusable procedures in `.agents/skills/`. Codex specialist definitions are in `.codex/agents/`. Delegate bounded work when it is useful; otherwise perform distinct specialist passes yourself and report which pass you performed.
- BiteFlow's approved requirements and decisions remain authoritative in `docs/`. Do not create a second project state or copy the requirements into a parallel `project/` folder.
- Current phase is Design. Continue from the open questions and M0 deliverables in `docs/project-tracker.md` and `docs/planning/milestone-feature-delivery-plan.md`. Do not start application implementation until the owner approves the Design baseline.
- For meaningful changes, prepare a concise specification and implementation plan before editing. Small fixes within approved behavior can proceed directly. Keep plans and review evidence with the relevant issue/commit or concise Markdown record; do not create ceremony for trivial edits.
- Use specialist review and testing passes for application work. Run only configured checks, report exact commands and results, and never mark unrun checks as passed.
- Owner approval is required for product behavior/scope decisions and externally visible releases. Never treat silence, an ambiguous response, or a request to implement as approval of an unresolved product rule.
- Before installing tools outside the repository, spending money, creating external accounts, publishing, or deploying, explain the action and any cost or exposure and wait for explicit approval.

## Learning goal

Explain process steps briefly when they help the user understand how a client project works: who uses the artifact and what decision or risk it supports. Keep the process proportional to one developer.
