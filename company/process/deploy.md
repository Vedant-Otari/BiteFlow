# Deploy

Planning and preparing a deployment may happen before approval. Any externally visible production deployment requires explicit owner approval for the concrete release and target.

Before requesting approval, show the owner the target environment, expected cost, data exposure, required accounts/secrets, verification steps, and rollback plan. Keep secrets out of chat and source control. Use a preview/test environment first when available.

After approval, deploy through configured automation, verify health and the core journey, check logs, and report the actual result. Do not create accounts, spend money, publish a public endpoint, or change production data without explicit approval.
