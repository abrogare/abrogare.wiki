# Project Status & MVP

**Last updated: 2026-12-14 (Round 17 — Confidence Scoring Fix, Encrypted Settings UI + Tooltips, Address Validation, and Authorized-Agent Roles).** This page is
intentionally blunt — see also
[`docs/ROADMAP.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/ROADMAP.md)
in the repo, which this page summarizes.

## Is this an MVP yet? No.

An MVP for a data-broker removal tool means a user can install it, add
themselves, and have it **actually search AND remove** their data from a
meaningful fraction of target brokers, unattended, repeatably.

| Requirement | Status |
|---|---|
| Real working search for 6+/12 brokers | ❌ 3/11 live direct search (`spokeo`, `intelius`, `usphonebook`) + 1 via local FlareSolverr (`advancedbackgroundchecks`) — remaining 7 honestly fail closed with `requires_manual_verification` (0 PII sent; `radaris.com` is no longer operating following a 2026-08-27 NJ court-ordered transfer) |
| At least one verified real removal submission | ❌ Zero — automated web paths either require a live confirmed match or fail closed on CAPTCHA/account gates (issue #8), and the new email deletion workflow has been live-tested on synthetic data rather than a real confirmed removal |
| Real-browser CAPTCHA/Turnstile solver | ✅ Built and live-verified (EzSolver-compatible), wired into one adapter as reference. Free self-hosted reCAPTCHA v2 image/audio solving is policy-approved but no clean Playwright-automatable option was found (issue #12, backlogged) |
| Email-based removal path | ✅ Shipped (2026-12-14, Round 15, issue #9) — local-first, zero-SMTP-credential workflow: verified compliance emails on 9/11 adapters, 25 privacy-law jurisdictions + California DROP, ≥60% match-gated deletion and follow-up letters (`mailto:` + Copy, never sending DOB/phone/street/ZIP/relatives), deterministic local Paste Broker Reply triage, encrypted `BrokerEmailRequest` lifecycle, and Review Modal Section 4 UI |
| Scheduled/recurring runs | ✅ Built and live-verified — `schedule-run` CLI command, encrypted per-broker rollup, non-PII audit log |
| **Local web GUI** | ✅ Shipped (issues #9, #13, #14, #15, PRs #51–#57) — Hono 5 local/LAN Web UI (`4173`) with default HTTPS (`OPTOUTOS_TLS=auto`), `HttpOnly; SameSite=Strict; Secure` session cookies, configurable inactivity auto-lock, strict CSP/clickjacking/Origin guards, BWS and passphrase unlock, encrypted **Settings** modal (solvers, timeout, paywall bypass, session timeout) with live **Test** buttons and CSP-safe `?` tooltips, household/relationship CRUD with offline USPS Pub 28 + opt-in US Census address verification and per-person authorized-agent capacity roles, per-person broker dashboard, minimum-evidence-gated match scoring + tie warnings, targeted `candidateId` takedown, persistent encrypted **"Not me"** suppression + cross-broker doppelgänger scoring, Review & Request Transparency modal, and PII-free audit log viewer |
| Packaged install (not "clone + npm build") | ✅ Shipped as CIS-hardened Docker / Rancher Desktop container (2026-12-14) — multi-stage `Dockerfile` (`mcr.microsoft.com/playwright:v1.66.0-noble`, non-root `pwuser`, SHA-256-verified `bws` v2.1.0), CIS-hardened `compose.yml` (`cap_drop: [ALL]`, `read_only: true` + `noexec,nosuid` `/tmp` tmpfs, `pids_limit: 512`, `mem_limit: 2g`, `no-new-privileges:true`, optional `--profile flaresolverr`, `--profile byparr`, and `--profile cli`), **HTTPS by default** (`OPTOUTOS_TLS=auto`), and `docs/DOCKER.md` + `docs/SECURITY_BENCHMARKS.md` (native desktop installer still deferred) |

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
- **Match-gated email deletion & reply triage (`packages/core/src/email/`)**
  — 25 verified privacy-law jurisdictions + California DROP, ≥60%
  match-gated initial and follow-up letters (`refuse_id`,
  `overdue_reminder`, `final_notice`) with fail-closed
  `allowedProfileHosts` validation and strict PII withholding, local
  negation-aware broker reply classification, encrypted
  `BrokerEmailRequest` lifecycle metadata, and zero SMTP/IMAP credentials.
- CI/security hygiene — GitHub Actions CI (including live CIS-hardened Docker
  image build with `--cap-drop=ALL --read-only` Playwright + default-HTTPS +
  DISA STIG header smoke test), Dependabot alerts and version updates, CI
  repo-hygiene PII/secret leak test (`repo-hygiene.test.ts`), and **467 passing
  tests** across `packages/core` (349), `apps/cli` (40), and `apps/web` (78).
  The repository follows GitHub Flow (short-lived branches, Conventional
  Commits, squash-only PRs, and a client-side `.githooks/pre-push` guard
  blocking direct pushes to `main`). The repository is currently private on
  GitHub Free, so CodeQL (configured excluding captured-HTML test fixtures) is
  gated on `private == false`, and GitHub branch protection / secret scanning
  are inactive while private.
- **Linting runs on Rslint** (typescript-go native), not ESLint +
  `@typescript-eslint` — switched 2026-09-09/10 after TypeScript 7's new
  Go-based compiler broke `@typescript-eslint` compatibility outright.

## Immediate priorities (in order, revised 2026-12-14)

1. **A first real, verified removal submission** (issue #8) — zero have
   happened across the project's life; still the single most important
   unmet milestone (now testable via either automated web paths or the new
   email deletion workflow).
2. **Expand live-searchable broker coverage** beyond the 3 direct-Playwright
   brokers (`spokeo`, `intelius`, `usphonebook`) and 1 FlareSolverr broker
   (`advancedbackgroundchecks`).
3. **Self-hosted reCAPTCHA v2 solver** (issue #12) — backlogged; no clean,
   free, Playwright-automatable option found yet for ABC/USPhonebook's
   real reCAPTCHA gates.
4. **Prebuilt container registry images / native installer** — optional
   GHCR image publishing or native wrapper beyond local
   `docker compose up -d --build`.

See [Broker Coverage Status](Broker-Coverage-Status) for the live,
per-broker breakdown.
