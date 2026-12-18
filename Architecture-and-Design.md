# Architecture & Design

Full detail lives in
[`docs/DESIGN.md`](https://github.com/abrogare/abrogare/blob/main/docs/DESIGN.md)
in the repo — this page is a summary; the repo file is authoritative.

## High-level layout

```
packages/core     — two-tier multi-state broker catalog (47 Tier A + 749 CA/TX/OR
                     Tier B = 796 built-in brokers), declarative adapter engine,
                     anti-enrichment removal engine, built-in patchright + local
                     ONNX reCAPTCHA v2 solver, request throttler & cooldowns,
                     encrypted household vault, automated TLS SMTP/IMAPS engine,
                     re-scan verification/proof/cascade/escalation modules,
                     onboarding/encrypted backup/zero-PII .ics/Privacy Shield,
                     Tier 1 PII-free MCP server, and deterministic Vitest
                     hygiene/architecture/spec harness tests
apps/web          — local/LAN HTTPS Hono 5 Web UI (default 127.0.0.1:4173 over
                     HTTPS, opt-in CIS-hardened LAN Docker — built, working)
```

## The core data flow

1. **PII source** (encrypted household store) supplies only a name for the
   initial search.
2. **Broker's own search()** returns candidates, verbatim as the broker
   displays them.
3. **Local scoring** (`scoreCandidate()`) compares candidates against the
   user's full profile — entirely on-device, nothing sent for this step.
4. Only if a candidate clears the confidence threshold (0.6) does
   **`optOut()`** ever run, and only with that one candidate's context.

The full profile never crosses step 2 — this is enforced as a mandatory
chokepoint (`runRemoval()`), not left to per-adapter discipline.

## Key decisions (why it's built this way)

- **Local-first over centrally-hosted AWS SaaS.** Pivoted early after
  research showed the Privacy Guides community's consensus that data-removal
  tools should run on the user's own device by default. The AWS/Terraform
  path still exists as an opt-in, still-self-hosted-only mode, never a
  shared central service.
- **Physical isolation over logical multi-tenancy.** Each household gets its
  own encrypted file or BWS secret — never shared database rows behind an
  access-control check. An entire category of leak bug simply can't exist
  this way.
- **Method priority: form (bypassing anti-bot where a solver exists) > API >
  email, last resort (revised 2026-09-09).** Previously API > form > email
  with email as the anti-bot fallback; reversed after finding 7/12 brokers
  blocked specifically by Cloudflare/Turnstile.
- **Anti-bot policy: bypass with a real, locally-run solver when available
  (revised 2026-09-09).** Originally a hard "never bypass" line. Still
  forbidden: any third-party paid CAPTCHA-solving API — only real-browser,
  self-hosted solvers (e.g. EzSolver, Theyka/Turnstile-Solver) are in scope,
  following the same self-hosted-HTTP-service pattern as FlareSolverr. Still
  required: fail closed to `requires_manual_verification` if no working
  solver exists for a given challenge type.
- **FlareSolverr + direct HTML parsing, not Playwright re-navigation.**
  Passive Cloudflare JS challenges are solved via FlareSolverr; the reliable
  pattern is parsing FlareSolverr's raw HTML response directly with
  `cheerio` rather than injecting cookies into a fresh Playwright context
  (which proved inconsistent on some routes).
- **Explainable, field-weighted scoring — not ML.** This is a
  privacy-critical gate; it must be auditable by reading the code.
- **No CLI framework.** Dependency surface is itself part of the threat
  model for a PII-handling tool.
- **Passphrases/tokens: environment variables only, never CLI flags** —
  flag values land in shell history and are visible to other processes.
- **Repo-native Spec-First SDD & deterministic Vitest harness over external
  SDD CLIs (2026-12-15).** Uses zero-dependency Markdown templates (`specs/`),
  a 100-line prescriptive `AGENTS.md` with a code-over-stale-prose precedence
  rule, and deterministic Vitest sensors (`architecture-harness.test.ts` and
  `spec-harness.test.ts`) rather than external CLI scaffolding (`spec-kit`,
  `OpenSpec`, `BMAD`, or `Kiro`).

## Storage backends

Two implementations of one `PeopleStore` interface:
- `LocalEncryptedFileStore` — fully offline, AES-256-GCM, scrypt-derived key.
  No passphrase recovery by design.
- `BitwardenSecretsPeopleStore` — delegates encryption-at-rest/backup to
  Bitwarden Secrets Manager.

See [Requirements](Requirements) for the full functional/non-functional
requirements list this design satisfies.
