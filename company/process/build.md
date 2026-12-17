# Build

Start after the owner approves the Design baseline. Use `docs/planning/milestone-feature-delivery-plan.md` as the implementation sequence and `docs/acceptance-examples.md` as the behavior baseline.

For each task or small milestone:

1. Project manager identifies the relevant requirements, D# decisions, design artifacts, affected files, risks, and checks.
2. Developer implements one focused vertical slice and its automated tests. Do not add behavior that is only implied by an unresolved Q#.
3. Run the repository's configured checks. Report commands and results; do not invent commands or claim unrun checks passed.
4. Reviewer performs an independent diff and risk review. Fix concrete blocking findings and re-review affected changes.
5. Tester verifies relevant acceptance examples and failure paths in the running application where available.
6. At meaningful milestone boundaries, present the working result, acceptance coverage, risks, and remaining work to the owner. Incorporate feedback that stays within approved behavior; pause for a decision if it changes scope or policy.
7. Update design/setup docs when approved decisions or operation steps change. Summarize what works, remaining gaps, and the next task.

Keep changes reviewable. A change to product behavior routes through `company/process/support.md` and the owner's decision before implementation.
