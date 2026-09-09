# Requirements

Full detail lives in
[`docs/REQUIREMENTS.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/REQUIREMENTS.md)
in the repo — this page is a summary.

## Must-have (the core promise)

- Search a broker using only first/last name.
- Compare candidates against the full local profile entirely on-device.
- Only submit removal for a candidate clearing a confidence threshold.
- Support multiple people with typed relationships as a match signal.
- Persist PII across runs, encrypted at rest, user's choice of backend.
- Dry-run mode (read-only search, no submission) by default.
- Bypass CAPTCHA/Turnstile/reCAPTCHA using a real-browser, locally-run
  solver when one is available (revised 2026-09-09) — fail closed only when
  no working solver exists for that challenge type.
- Support form (bypassing anti-bot where possible) > API > email removal
  methods, in that priority order — email is now the last resort.

## Should-have (not yet built)

- CAPTCHA/Turnstile solver integration (real-browser-based) — now the
  higher-leverage near-term unlock per the revised anti-bot policy.
- Email-based removal path — demoted to last-resort fallback.
- Scheduled/recurring re-runs.
- Packaged distribution (not just "clone and build").

## Non-functional requirements

- No telemetry, no phone-home, no analytics.
- PII at rest always encrypted, never plaintext by default.
- Secrets never accepted as CLI arguments — environment variables only.
- Match-scoring must be simple/explainable, not ML — auditable by
  inspection.
- TDD for all new work; regression tests, not just manual verification.
- Free-tier GitHub CI/security tooling (Dependabot, secret scanning,
  CodeQL, branch protection).
- AGPL-3.0 license.
- Multi-tenant isolation must be structural, not just access-control logic.

## Explicit non-goals

See [Threat Model & Security](Threat-Model-and-Security) — not an anonymity
tool, cannot guarantee permanent removal (brokers re-acquire data), doesn't
defend against a broker's own misuse of submitted PII, doesn't pursue legal
remedies.
