---
name: review-code
description: Independently inspect a BiteFlow diff for correctness, security, data integrity, scope, and verification gaps.
---
# Review a change

Read the approved requirements, relevant decisions, plan, and diff. Trace concrete inputs through the changed paths.

Check behavior and edge cases, authorization/resource ownership, validation, concurrent or repeated actions, database integrity, secret/privacy exposure, error handling, and missing regression coverage as relevant. Confirm docs match behavior and no deferred feature slipped into MVP.

Report findings by severity with file/line, reproducible impact, and a suggested fix. Do not edit files during an independent review. Say what you did not inspect or verify; if no concrete issue is found, state that briefly.
