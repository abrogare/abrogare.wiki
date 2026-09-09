# Architecture & Design

Full detail lives in
[`docs/DESIGN.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/DESIGN.md)
in the repo — this page is a summary; the repo file is authoritative.

## High-level layout

```
packages/core     — broker registry, removal engine, PII-source abstraction,
                     multi-person household store, Playwright/FlareSolverr
                     adapters (shared by every surface)
apps/cli          — local-first CLI client (built, working)
apps/desktop      — (planned) GUI for non-technical self-hosters
apps/cloud        — (scaffolded, de-scoped) Terraform + Lambda, see below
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
- **Method priority: API > form > email.** APIs essentially don't exist for
  these brokers in practice; forms are the most anti-bot-fragile channel;
  email (formal GDPR/CCPA requests) is the fallback for Cloudflare/
  Turnstile-blocked brokers.
- **Never bypass CAPTCHA/Turnstile/reCAPTCHA.** A hard line, not a
  cost/effort tradeoff — verified in adapter code that this is detected and
  refused, not worked around.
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

## Storage backends

Two implementations of one `PeopleStore` interface:
- `LocalEncryptedFileStore` — fully offline, AES-256-GCM, scrypt-derived key.
  No passphrase recovery by design.
- `BitwardenSecretsPeopleStore` — delegates encryption-at-rest/backup to
  Bitwarden Secrets Manager.

See [Requirements](Requirements) for the full functional/non-functional
requirements list this design satisfies.
