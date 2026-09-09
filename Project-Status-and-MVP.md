# Project Status & MVP

**Last updated: 2026-09-09.** This page is intentionally blunt — see also
[`docs/ROADMAP.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/ROADMAP.md)
in the repo, which this page summarizes.

## Is this an MVP yet? No.

An MVP for a data-broker removal tool means a user can install it, add
themselves, and have it **actually search AND remove** their data from a
meaningful fraction of target brokers, unattended, repeatably.

| Requirement | Status |
|---|---|
| Real working search for 6+/12 brokers | ❌ 1/12 (`advancedbackgroundchecks`) |
| At least one verified real removal submission | ❌ Zero — every path either has no search to gate on, or correctly refuses on CAPTCHA |
| Email-based removal path | ❌ Not started |
| Scheduled/recurring runs | ❌ Not built |
| Packaged install (not "clone + npm build") | ❌ Developer-only today |

**Honest current status: working spike / pre-alpha with a hardened core.**

## What IS genuinely solid

The trust-critical foundation is production-grade quality for what it
covers:
- Privacy-minimization gate (`runRemoval()`) — never submits without a
  locally-confirmed match, TDD-covered with regression tests.
- Encrypted, multi-person, relationship-aware household storage.
- Anti-bot refusal policy — verified to correctly detect and refuse on
  reCAPTCHA/Turnstile rather than attempt bypass.
- CI/security hygiene — Dependabot, secret scanning, CodeQL, branch
  protection, 112 passing tests, all on free GitHub tooling.

## Immediate priorities (in order, revised 2026-09-09)

1. **Integrate a real-browser CAPTCHA/Turnstile solver** — now the
   highest-leverage unlock per the revised anti-bot policy (see
   [Threat Model & Security](Threat-Model-and-Security)); 7/12 brokers are
   Cloudflare/Turnstile-blocked on web forms specifically.
2. **Spokeo / USPhonebook search parsing** — apply the proven
   FlareSolverr-raw-HTML + cheerio pattern already working for Advanced
   Background Checks.
3. **A first real, verified removal submission** end to end.
4. **Scheduling** — even a documented cron recipe using the existing CLI.
5. **Email-based removal path** — demoted to last-resort fallback for
   brokers where no technical bypass path exists at all.

See [Broker Coverage Status](Broker-Coverage-Status) for the live,
per-broker breakdown.
