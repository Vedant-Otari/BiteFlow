---
name: write-tests
description: Design or update automated tests for BiteFlow behavior, acceptance examples, authorization, and regressions.
---
# Test behavior

- Derive expected results from approved acceptance examples and design decisions.
- Cover important success, boundary, failure, permission, duplicate-request, and concurrency cases appropriate to the change.
- Assert user-visible or persisted outcomes, not private implementation details.
- Use fake accounts and data; do not depend on production services or secrets.
- Keep tests deterministic and runnable through the documented project commands.
- Add regression coverage for a confirmed bug. Do not weaken or remove a check to make a change pass.
- Report the test command and result. If a check was not run or cannot be run, state why.
