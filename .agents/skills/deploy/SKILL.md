---
name: deploy
description: Prepare or perform an explicitly approved BiteFlow deployment with cost, exposure, checks, and rollback documented.
---
# Deploy safely

Before production deployment, show the owner the target, cost, public/data exposure, required account actions, release evidence, and rollback path. Wait for explicit approval for that concrete release. Never ask for passwords or keys in chat or read secret files.

Use configured CI/CD and owner-controlled credentials. Prefer a test or preview deployment first. After authorization, verify health and the core journey, check logs, record the release details, and report actual results. Do not claim deployment or compliance beyond the evidence.
