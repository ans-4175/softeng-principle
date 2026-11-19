# Security

Security review starts from design: if you can't name the trust boundaries of a feature, you're not ready to secure it. OWASP lists this as A06:2025 Insecure Design.

## Step 1: draw the trust boundaries

A trust boundary is where data or control passes between parties with different privileges: internet → API, mobile app → backend, tenant A → shared service, service → third-party API, CI → production, admin panel → database.

For each boundary write: who is on each side, what crosses it, how the receiver authenticates the sender, what it authorises, and where input is validated. Use the request-flow diagram from `SKILL.md` and mark boundaries with `║`.

## Step 2: STRIDE per boundary

| Threat | Question | Typical control |
|---|---|---|
| **S**poofing | Can someone pretend to be another user/service? | Authentication, signed webhooks, mTLS, token audience checks |
| **T**ampering | Can data be changed in transit or at rest? | TLS, signatures/HMAC, integrity checks, server-side recomputation (never trust client totals) |
| **R**epudiation | Can someone deny an action? | Audit log with actor, time, before/after |
| **I**nformation disclosure | Can data leak? | Authorization per object, field-level filtering, no internals in errors/logs |
| **D**enial of service | Can someone exhaust resources? | Rate limits, quotas, timeouts, bounded payloads and queries |
| **E**levation of privilege | Can someone gain rights they shouldn't have? | Least privilege, server-side role checks, no mass assignment |

## Saltzer & Schroeder, as audit questions

| Principle | Ask |
|---|---|
| Economy of mechanism | Is the security-relevant code small enough to review? One auth path, not five? |
| Fail-safe defaults | Is access denied when a check is missing, errors, or a config key is absent? |
| Complete mediation | Is authorization checked on *every* access, per object, not only at login or in the UI? |
| Open design | Would it stay secure if the code were public? (Kerckhoffs) |
| Separation of privilege | Do high-impact actions need two conditions (two keys, two people, step-up auth)? |
| Least privilege | Does each user, token, service account and CI job have only what it needs, scoped and time-limited? |
| Least common mechanism | Are tenants/users isolated, or do they share caches, queues, temp dirs that can leak? |
| Psychological acceptability | Is the secure path the easy path for users *and* developers? |

## OWASP Top 10:2025, mapped to what to look for

| ID | Risk | Look for |
|---|---|---|
| A01 | Broken Access Control | IDOR (`/orders/{id}` without ownership check), missing tenant filter, client-side-only role checks, CORS `*` with credentials |
| A02 | Security Misconfiguration | Debug mode on, default credentials, verbose errors, open buckets, permissive headers |
| A03 | Software Supply Chain Failures | Unpinned or unmaintained dependencies, no lockfile, unverified CI actions/images, typosquats, build artifacts without provenance |
| A04 | Cryptographic Failures | Home-made crypto, weak hashing for passwords (use argon2/bcrypt/scrypt), secrets in plaintext, missing TLS, predictable tokens |
| A05 | Injection | String-built SQL/shell/LDAP/template, unescaped HTML output, unsafe deserialisation, prompt injection into LLM tools |
| A06 | Insecure Design | No trust-boundary model, business logic abuse (negative quantities, replaying a coupon), missing rate limits on sensitive flows |
| A07 | Authentication Failures | No rate limit on login/OTP, weak session handling, tokens without expiry, password reset leaking account existence |
| A08 | Software or Data Integrity Failures | Unsigned updates, unverified webhooks, trusting client-computed prices or flags |
| A09 | Security Logging and Alerting Failures | No audit trail for sensitive actions, no alert on brute force, secrets/PII written to logs |
| A10 | Mishandling of Exceptional Conditions | Fail-open on error, exceptions leaking internals, half-completed operations leaving inconsistent or privileged state |

Use OWASP ASVS as the detailed requirement catalogue when a full verification is needed.

## The three-tier boundary (adapted from addyosmani/agent-skills)

**Always:** validate external input at the boundary · parameterise queries · encode output for its context · authorise per object · TLS everywhere · hash passwords with a slow KDF · keep secrets out of code, logs and client binaries · secure, httpOnly, sameSite cookies · treat third-party responses as untrusted.

**Ask first (human decision):** new auth flows or token scopes · new third-party data sharing · storing new categories of personal data · disabling a security control "temporarily" · broadening IAM/CORS · handling payment or identity documents.

**Never:** commit secrets · ship API keys in a mobile app or frontend bundle expecting them to stay secret · roll your own crypto · disable TLS verification · log tokens, passwords, OTPs or full card numbers · trust client-side checks for authorization or price.

## Secrets

- Source: a secret manager or environment injected at runtime; never in the repo, image layers or the mobile binary.
- Scope and rotate: one credential per service and environment, least privilege, expiry, a rotation runbook that has been exercised.
- A key that must ship in a client (maps, analytics) is public by definition (Kerckhoffs): restrict it by app signature/referrer and quota; never give it write access to anything that matters.
- A secret that was committed is compromised, even after the commit is removed: rotate it.

## Mobile security

OWASP Mobile Top 10 (2024): M1 Improper Credential Usage · M2 Inadequate Supply Chain Security · M3 Insecure Authentication/Authorization · M4 Insufficient Input/Output Validation · M5 Insecure Communication · M6 Inadequate Privacy Controls · M7 Insufficient Binary Protections · M8 Security Misconfiguration · M9 Insecure Data Storage · M10 Insufficient Cryptography.

OWASP MASVS control groups for structured verification: STORAGE, CRYPTO, AUTH, NETWORK, PLATFORM, CODE, RESILIENCE, PRIVACY.

Key rules: the client can be decompiled, modified and replayed, so every authorization decision happens on the server; tokens go in Keychain/Keystore, not plain preferences; deep links and intents are untrusted input; certificate pinning only with a tested rotation plan.

## Misuse to avoid

- Security findings rated by "has it been exploited yet". Rate by what an attacker *can* do.
- Fixing the instance, not the class: one endpoint patched for IDOR while the pattern (no central ownership check) remains.
- Obscurity as a control: hidden endpoints, obfuscated keys.
- Checklists without a boundary model: OWASP items applied where no trust boundary exists, while the real boundary goes unexamined.
