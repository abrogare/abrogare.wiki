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

## Should-have (status updated 2026-12-15)

- **CAPTCHA/Turnstile solver integration (real-browser-based)** — ✅ shipped
  and wired into adapters that require Turnstile solving; flat upstream IP/ASN
  blocks still fail closed.
- **Email-based removal path** — ✅ shipped (manual zero-credential `mailto:`
  / Copy workflow plus optional TLS-enforced SMTP/IMAPS transport and local
  reply classification).
- **Scheduled/recurring re-runs** — ✅ shipped (`schedule-run` CLI, per-broker
  cadence tracking, and non-PII `.runs.jsonl` audit log).
- **Packaged distribution** — ✅ CIS-hardened Docker image and Compose stack
  shipped (`Dockerfile`, `compose.yml`, and `docs/DOCKER.md`); npm publish and
  standalone binaries remain deferred.

## Non-functional requirements

- No telemetry, no phone-home, no analytics.
- PII at rest always encrypted, never plaintext by default.
- Secrets never accepted as CLI arguments — environment variables only.
- Match-scoring must be simple/explainable, not ML — auditable by
  inspection.
- Risk-tiered Spec-First SDD for multi-workspace or safety/security-boundary
  work (`docs/AI_SDLC.md`) plus strict TDD and deterministic Vitest hygiene,
  layering, and spec harness verification (`npm run verify`).
- Free-tier GitHub CI/security tooling (Dependabot, secret scanning,
  CodeQL, branch protection).
- AGPL-3.0 license.
- Multi-tenant isolation must be structural, not just access-control logic.

## Explicit non-goals

See [Threat Model & Security](Threat-Model-and-Security) — not an anonymity
tool, cannot guarantee permanent removal (brokers re-acquire data), doesn't
defend against a broker's own misuse of submitted PII, doesn't pursue legal
remedies.
