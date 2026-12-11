# Project Status & MVP

**Last updated: 2026-12-11 (Round 14 — Full Web UI + Review & Request Transparency).** This page is
intentionally blunt — see also
[`docs/ROADMAP.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/ROADMAP.md)
in the repo, which this page summarizes.

## Is this an MVP yet? No.

An MVP for a data-broker removal tool means a user can install it, add
themselves, and have it **actually search AND remove** their data from a
meaningful fraction of target brokers, unattended, repeatably.

| Requirement | Status |
|---|---|
| Real working search for 6+/12 brokers | ❌ 3/11 live direct search (`spokeo`, `intelius`, `usphonebook`) + 1 via local FlareSolverr (`advancedbackgroundchecks`) — remaining 7 honestly fail closed with `requires_manual_verification` (0 PII sent) |
| At least one verified real removal submission | ❌ Zero — every path either has no confirmed match to gate on, or correctly refuses on CAPTCHA/account-gate (see issue #8) |
| Real-browser CAPTCHA/Turnstile solver | ✅ Built and live-verified (EzSolver-compatible), wired into one adapter as reference. Free self-hosted reCAPTCHA v2 image/audio solving is policy-approved but no clean Playwright-automatable option was found (issue #12, backlogged) |
| Email-based removal path | ❌ Not started (last resort, issue #9) |
| Scheduled/recurring runs | ✅ Built and live-verified — `schedule-run` CLI command, encrypted per-broker rollup, non-PII audit log |
| **Local web GUI** | ✅ Shipped (issues #13, #14, #15) — BWS and passphrase unlock, household and relationship CRUD, per-person broker dashboard with honest capability badges, run control with mandatory search-only default, targeted `candidateId` takedown, Review & Request Transparency modal, and non-PII audit log viewer |
| Packaged install (not "clone + npm build") | ❌ Developer-only today |

**Honest current status: working spike / pre-alpha with a hardened core and functional local Web UI.**

## What IS genuinely solid

The trust-critical foundation is production-grade quality for what it
covers:
- Privacy-minimization gate (`runRemoval()`) — never submits without a
  locally-confirmed match (≥ 60% local confidence), TDD-covered with
  regression tests, plus per-field match signals and single-record
  `candidateId` targeting.
- **Reviewability & request transparency (in-memory only)** — the local Web
  UI displays every returned candidate record, its per-field match scoring
  breakdown, listing links, exact sent vs. withheld fields, and opt-out
  preview, while `JsonlRunLogger` strips all of that before writing to disk.
- Encrypted, multi-person, relationship-aware household storage, now
  reachable from **both** the CLI and a local-only web GUI sharing one
  implementation (`packages/core/src/people/person-commands.ts`,
  `packages/core/src/brokers/run-for-person.ts`,
  `packages/core/src/brokers/registry.ts`).
- **Real-browser Turnstile/CAPTCHA solver integration** — live-verified
  against a real self-hosted solver instance, correctly injects a solved
  token into a real page form; the *old* "detect and refuse" anti-bot
  policy is superseded by this (2026-09-09 policy reversal — see
  [Threat Model & Security](Threat-Model-and-Security)). Paid third-party
  CAPTCHA APIs remain permanently out of scope.
- **Recurring-run scheduling + audit logging** — a compact `lastRunAt`
  rollup lives inside the encrypted per-person record (the scheduler's only
  source of truth for "is this due"), paired with a separate non-PII JSONL
  audit log for debugging — deliberately two different mechanisms for two
  different jobs, not one log doing both.
- **Adapter-authoring kit** — shared anti-bot detection
  (`packages/core/src/brokers/detection.ts`) consolidated out of 6
  independently hand-rolled per-adapter checks that had real drift, plus a
  from-scratch `docs/ADAPTER_GUIDE.md` documenting the three proven
  scraping patterns this repo actually uses.
- **Opt-in, off-by-default paywall-bypass policy** — a real, separate
  category from anti-bot (a payment paywall is the broker's product, not
  an indiscriminate bot filter); mechanism exists, no adapter uses it yet.
- CI/security hygiene — Dependabot, secret scanning, CodeQL config
  excluding captured-HTML test fixtures, branch protection, **290 passing
  tests** across `packages/core` (204), `apps/cli` (40), and `apps/web`
  (46).
- **Linting runs on Rslint** (typescript-go native), not ESLint +
  `@typescript-eslint` — switched 2026-09-09/10 after TypeScript 7's new
  Go-based compiler broke `@typescript-eslint` compatibility outright.

## Immediate priorities (in order, revised 2026-12-11)

1. **A first real, verified removal submission** (issue #8) — zero have
   happened across the project's life; still the single most important
   unmet milestone.
2. **Expand live-searchable broker coverage** beyond the 3 direct-Playwright
   brokers (`spokeo`, `intelius`, `usphonebook`) and 1 FlareSolverr broker
   (`advancedbackgroundchecks`).
3. **Email-based removal path** (issue #9) — last-resort fallback only,
   for brokers with no technical bypass at all (IP bans, or
   account-gating like BeenVerified, where creating third-party accounts
   is out of scope).
4. **Self-hosted reCAPTCHA v2 solver** (issue #12) — backlogged; no clean,
   free, Playwright-automatable option found yet for ABC/USPhonebook's
   real reCAPTCHA gates.

See [Broker Coverage Status](Broker-Coverage-Status) for the live,
per-broker breakdown.
