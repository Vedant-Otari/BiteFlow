# BiteFlow — Security Overview

**Purpose:** Record security controls to design, implement, test and operate across browser, API, database, network, integrations and deployment.

**Status:** Security baseline/checklist, not a penetration-test report or proof that every control is implemented. Mark a control implemented only when code/configuration and tests or operational evidence exist.

## 1. Principles

- Defense in depth; least privilege; secure defaults.
- Backend authorization is decisive; frontend checks are usability only.
- Minimize collected data and retention.
- Fail safely when authorization or provider status is uncertain.
- Log security-relevant events without logging secrets or OTPs.

## 2. Data protection and cryptography

| Need | Recommended control | Notes |
|---|---|---|
| Data in transit | TLS 1.2 or newer; prefer TLS 1.3 where supported | HTTPS for browser/API and secure provider connections |
| Password storage, if introduced | Argon2id preferred; bcrypt acceptable with suitable cost | Passwords are hashed, not encrypted; current MVP is OTP-based |
| OTP storage | Keyed hash/HMAC, not plaintext | Server-side secret, short expiry, attempt limits and one-time consumption |
| Session/refresh credentials | High-entropy random secrets; hash refresh tokens at rest where applicable | Rotate, revoke, expire and never log |
| Data at rest | Encrypted storage/volume or managed database encryption | Protect keys separately; encryption does not replace authorization |
| Application secrets | Secret manager or protected deployment environment | Never commit or expose in browser bundles |
| Backups | Encrypted, access-controlled, off-host | Define retention and test restoration |

**Cryptographic distinctions:**
- Hashing is one-way; use it for password/OTP verification.
- Encryption is reversible with a key; use it for data that must later be read.
- TLS protects data in transit.
- AES-256-GCM is an authenticated-encryption option if application-level encryption is genuinely needed. Use vetted libraries and unique nonces under a key; do not invent cryptography.
- JWTs are signed, not automatically encrypted. Do not place secrets or sensitive personal data in claims.

## 3. Authentication and authorization

MVP direction: email OTP only. Phone OTP and account recovery are deferred beyond the MVP. Email codes expire after 10 minutes; up to 3 can be sent per email in 15 minutes. Use a documented verification-attempt limit when the authentication design is completed.

Controls:
- Generate codes with a cryptographically secure random generator.
- Store keyed hashes/HMACs, not plaintext.
- Enforce expiry, resend cooldown, send limits and verification-attempt limits.
- Consume valid codes atomically to prevent replay.
- Use generic responses to reduce account enumeration.
- Rate-limit by contact/account and appropriate network signals.
- Use Secure, HttpOnly cookies and an appropriate SameSite policy if cookies are selected.
- For cookie-authenticated state changes, implement CSRF defenses and strict origin checks.
- Revoke sessions on logout, recovery and relevant security events.

### RBAC plus resource ownership

| Role | Example scope |
|---|---|
| Customer | Own profile, addresses, cart and orders |
| Restaurant | Its restaurant profile, menus and orders |
| Delivery Partner | Own profile, availability and valid assigned/offered deliveries |
| Admin | Explicitly authorized onboarding and operational actions |

Never trust role, user ID, restaurant ID or order ownership asserted by the client. Enforce permissions in NestJS guards/services and test cross-user/cross-restaurant access.

## 4. Frontend security

- Render untrusted text as text; avoid unsafe HTML injection.
- Use safe React rendering, output encoding and a Content Security Policy (CSP); review any use of dangerouslySetInnerHTML.
- Do not store long-lived credentials or secrets in localStorage/sessionStorage.
- Keep private keys server-side; never expose them through NEXT_PUBLIC variables or browser bundles.
- Configure CSRF protection for cookie-authenticated writes and strict trusted origins.
- Restrict CORS to known frontend origins; avoid wildcard origins with credentials.
- Validate in the UI for usability, then validate again on the backend.
- Prevent sensitive pages/data from entering shared public caches.
- Do not expose stack traces or internal errors to users.

## 5. Backend and API security

- Validate bodies, query and path parameters with DTOs and allowlists.
- Use Prisma safe APIs/parameterized queries; parameterize PostGIS raw SQL.
- Authenticate and authorize every protected operation, including resource ownership.
- Rate-limit OTP, login, search, checkout and abuse-prone routes.
- Set request timeouts, payload-size and upload limits.
- Use Helmet/security headers and a restrictive CSP where appropriate.
- Configure strict CORS.
- Use safe error handling and avoid mass assignment; map validated DTO fields explicitly.
- Use idempotency for retryable state-changing operations such as checkout.
- Enforce legal order-state transitions in domain logic.
- Verify provider signatures if webhooks are introduced.
- Update dependencies and scan for known vulnerabilities.

## 6. Database security

- Keep PostgreSQL inaccessible from the public internet; allow only required app/admin networks.
- Use a dedicated least-privilege runtime user; never run the app as a DB superuser.
- Separate migration and runtime credentials where practical.
- Require TLS for remote database connections.
- Use strong credentials and rotate them safely.
- Apply constraints and transactions to protect invariants.
- Restrict backup and administration access.
- Use anonymized/synthetic development data.
- Encrypt backups and test restore.
- For account/data deletion, remove or anonymize personal data and retain necessary order/financial records for 6 months (D30).
- Audit privileged data access where appropriate.

## 7. Network and infrastructure security

Target deployment: Ubuntu VPS, Docker/Compose, Nginx reverse proxy, TLS and optional Cloudflare proxy/DNS.

- Expose only required public ports (typically 80/443 and controlled administration access).
- Prefer SSH keys; disable password login where feasible and restrict source IPs when practical.
- Keep PostgreSQL and Redis on private Docker networks; do not publish their ports publicly.
- Configure Nginx for intended frontend/API routes and WebSocket upgrades.
- Enforce HTTPS and redirect HTTP to HTTPS.
- Configure origin TLS correctly when Cloudflare proxying is enabled.
- Apply Ubuntu security updates; remove unused services.
- Configure host firewall and failed-login monitoring.
- Run containers as non-root where feasible; use minimal images and avoid privileged containers.
- Keep persistent data deliberate and backups off-host.
- Separate development, test and production secrets/environments.

## 8. Common attacks and controls

| Threat | Example | Mitigation |
|---|---|---|
| SQL injection | Input alters a query | Parameterized queries, validation, least-privilege DB user |
| XSS | Untrusted content executes in browser | Safe rendering, output encoding, CSP |
| CSRF | Browser sends an unwanted authenticated write | SameSite cookies, CSRF token/origin checks |
| IDOR / broken access control | Customer changes order ID to read another order | Backend ownership checks and negative tests |
| OTP brute force/abuse | Repeated guesses or send requests | Rate limits, attempt limits, expiry and monitoring |
| Session theft | Stolen token reused | HTTPS, HttpOnly/Secure cookies, rotation/revocation |
| Replay/duplicate checkout | Retry creates duplicate order | Idempotency keys, unique constraints and transactions |
| Race condition | Two partners claim one delivery | Atomic conditional update and concurrency tests |
| SSRF | User-controlled URL accesses internal services | Avoid arbitrary URL fetches, allowlists and egress controls |
| DoS/resource exhaustion | Expensive requests or oversized payloads | Rate limits, payload limits, timeouts and monitoring |
| Supply-chain compromise | Vulnerable/malicious dependency | Lockfiles, scanning, trusted sources and updates |
| Secret leakage | Credentials committed or logged | Secret scanning, protected storage, redaction and rotation |
| WebSocket abuse | User joins another user's order room | Authenticate connection and authorize each room join |
| Prompt injection (only if AI is added) | Text tricks assistant into unsafe tool use | Treat content as untrusted; backend tool authorization, allowlists and approvals |

No single control guarantees prevention; combine controls and test them.

## 9. Uploads and external integrations

If uploads are introduced:
- Allowlist file types and verify actual content, not only extension.
- Enforce file-size/rate limits and generate server-side object names.
- Scan files where appropriate.
- Separate public menu imagery from private verification documents.
- Store private files privately and use authenticated retrieval or short-lived signed URLs.

For maps, email/SMS and image providers:
- Restrict API keys by service, origin, API and environment.
- Keep secrets server-side.
- Set timeouts and handle provider outages safely.
- Validate external response data.

## 10. Logging, monitoring and incident response

Log authentication failures, OTP abuse, authorization denials, admin actions, suspicious assignment conflicts, configuration changes and deployment events.

Never log OTP values, passwords, access/refresh tokens or API keys. Avoid unnecessary personal data. Use correlation IDs and relevant entity IDs; restrict log access and retention.

Incident response:
1. Detect and triage.
2. Contain affected credentials/services.
3. Preserve evidence.
4. Assess user/data impact.
5. Recover and rotate credentials as needed.
6. Notify affected parties/authorities where legally required.
7. Record root cause and preventive actions.

## 11. Release security checklist

- [ ] HTTPS enforced and TLS configuration reviewed.
- [ ] No secrets in repository, build artifacts or browser bundle.
- [ ] OTP expiry, send/verification limits and replay prevention tested.
- [ ] Authentication and session revocation tested.
- [ ] Role and resource ownership tests cover sensitive endpoints.
- [ ] XSS, CSRF and CORS reviewed for chosen session design.
- [ ] SQL injection defenses and raw SQL reviewed.
- [ ] Rate limits, payload limits and timeouts configured.
- [ ] Checkout idempotency and delivery concurrency tested.
- [ ] WebSocket handshake and room authorization tested.
- [ ] Database/Redis ports are not public.
- [ ] Host firewall, SSH, updates and container privileges reviewed.
- [ ] Dependency/container vulnerability checks run.
- [ ] Logs redact secrets and minimize personal data.
- [ ] Backup encryption, retention and restore test completed.
- [ ] Account/data deletion and retention behavior tested.
- [ ] Incident and rollback procedures documented.

## 12. Scope and compliance note

This is a technical baseline, not a certification, penetration test, legal opinion or guarantee of compliance. A real Indian food-delivery launch requires separate review of applicable privacy/data-protection, consumer, tax, food-safety, partner/employment, payment and other legal obligations. Revisit this document when product features, providers or requirements change.