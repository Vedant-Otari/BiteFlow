# SDLC Lifecycle Guide – BiteFlow

**Author:** Vedant Otari  
**Version:** 0.2  
**Last updated:** 12 December 2026  
**Status:** Draft

The software development life cycle (SDLC) is the path from an idea to software people can use and maintain. Each stage answers a different question. A small project can keep its records light while still making important choices visible.

```mermaid
flowchart LR
    A[Idea] --> B[Initiate]
    B --> C[Requirements]
    C --> D[Design]
    D --> E[Build]
    E --> F[Test and review]
    F -->|Fix or improve| E
    F --> G[Release]
    G --> H[Operate and maintain]
    H --> C
```

| Stage | Question | BiteFlow example |
|---|---|---|
| Initiate | Why, for whom, and within what scope? | Define marketplace users and MVP boundary. |
| Requirements | What should users be able to do? | Agree checkout, delivery, fees, and order behavior. |
| Design | How should the software fit together? | Choose data, APIs, security, screens, and providers. |
| Build | Can we implement a useful slice? | Build ordering through restaurant handling and delivery. |
| Test and review | Does it work as expected? | Check acceptance examples, failures, and access; owner reviews. |
| Release | Can people use this version safely? | Deploy, check the main flow, and have a recovery plan. |
| Operate | What needs fixing or improving? | Handle issues and feedback, then plan the next change. |

## How work moves

Build a small piece, check it, show it to the owner, and adjust from feedback. Requirements and design guide the work; testing provides evidence that it behaves as agreed. Before changing an agreed feature, consider what else it affects.

The owner is sponsor, product owner, and solo developer. The decisions still need to be explicit: record important choices, review results against the goal, and decide whether a change belongs in the MVP.

BiteFlow has owner-selected product directions but no approved requirements baseline or release plan yet. See [Project Tracker](project-tracker.md) for remaining details and next steps.
