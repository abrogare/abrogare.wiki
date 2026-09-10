# Project Status & MVP

**Last updated: 2026-09-09 (Round 8).** This page is intentionally blunt —
see also
[`docs/ROADMAP.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/ROADMAP.md)
in the repo, which this page summarizes.

## Is this an MVP yet? No.

An MVP for a data-broker removal tool means a user can install it, add
themselves, and have it **actually search AND remove** their data from a
meaningful fraction of target brokers, unattended, repeatably.

| Requirement | Status |
|---|---|
| Real working search for 6+/12 brokers | ❌ 3/12 (`advancedbackgroundchecks`, `spokeo`, `usphonebook`) |
| At least one verified real removal submission | ❌ Zero — every path either has no confirmed match to gate on, or correctly refuses on CAPTCHA/account-gate |
| Real-browser CAPTCHA/Turnstile solver | ✅ Built and live-verified (EzSolver-compatible), wired into one adapter as reference |
| Email-based removal path | ❌ Not started (now demoted to last resort) |
| Scheduled/recurring runs | ✅ Built and live-verified — `schedule-run` CLI command, encrypted per-broker rollup, non-PII audit log |
| Packaged install (not "clone + npm build") | ❌ Developer-only today |

**Honest current status: working spike / pre-alpha with a hardened core.**

## What IS genuinely solid

The trust-critical foundation is production-grade quality for what it
covers:
- Privacy-minimization gate (`runRemoval()`) — never submits without a
  locally-confirmed match, TDD-covered with regression tests.
- Encrypted, multi-person, relationship-aware household storage.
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
- CI/security hygiene — Dependabot, secret scanning, CodeQL, branch
  protection, 167 passing tests, all on free GitHub tooling.
- **Linting runs on Rslint** (typescript-go native), not ESLint +
  `@typescript-eslint` — switched 2026-09-09/10 after TypeScript 7's new
  Go-based compiler broke `@typescript-eslint` compatibility outright.

## Immediate priorities (in order, revised 2026-09-09, Round 8)

1. **Find a live re-verification target for the Turnstile solver.** It's
   proven working end-to-end, but its wired adapter (That's Them) currently
   returns a flat CloudFront 403 before its Turnstile challenge is even
   served — a real-broker live proof is still pending a reachable gate.
2. **USPhonebook search parsing** — ✅ done (2026-09-09). All 3 brokers
   previously known to be FlareSolverr/browser-reachable now have real
   search.
3. **Thread a matched candidate's URL from `search()` into `optOut()`** —
   needed for Spokeo, whose opt-out requires a broker-issued per-listing
   URL that a bare profile can't supply. Real engine-interface change, not
   done yet. Spokeo's `/optout` page itself is currently a flat 403 (not a
   solver-fixable challenge) — this work is on hold until the page is
   verifiably reachable again.
4. **A first real, verified removal submission** end to end.
5. **Scheduling** — ✅ done (2026-09-09). `schedule-run` CLI command with
   per-broker cadence, cited from privacyguides.org (re-check every
   3-4 months), plus cron/Task Scheduler setup docs.
6. **Email-based removal path** — last-resort fallback only, for brokers
   with no technical bypass at all (IP bans, or account-gating like
   BeenVerified, where creating third-party accounts is out of scope).

See [Broker Coverage Status](Broker-Coverage-Status) for the live,
per-broker breakdown.
