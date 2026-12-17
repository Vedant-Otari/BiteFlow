---
name: debug
description: Reproduce and isolate a BiteFlow defect, fix its cause, and report focused regression evidence.
---
# Debug

1. Capture the expected behavior from approved requirements and the actual behavior, reproduction steps, environment, and relevant logs.
2. Reproduce with fake/local data where possible. Inspect neighboring flows and recent changes.
3. Form a specific cause before editing; distinguish code defects from unclear or changed requirements.
4. If behavior is unresolved, ask the owner before choosing a policy. Otherwise implement the smallest complete fix and appropriate regression coverage.
5. Run relevant configured checks, inspect the diff, and report commands/results, remaining uncertainty, and any workaround.
