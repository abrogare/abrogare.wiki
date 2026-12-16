# Project Status & MVP

**Last updated: 2026-12-16 (PRs #62–#76 — Built-In Out-of-the-Box `patchright` Cloudflare & Turnstile Solver, PII-Free Audit Log Export, Intelius 404 Fix, Four New Live-Searchable US Broker Adapters, Repo-Native AI SDLC / Spec-First SDD Harness, Automated TLS SMTP/IMAPS Email Transport, and SAST/Gitleaks/Trivy v0.77.0 CI Hardening).** This page is
intentionally blunt — see also
[`docs/ROADMAP.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/ROADMAP.md)
in the repo, which this page summarizes.

## Is this an MVP yet? No.

An MVP for a data-broker removal tool means a user can install it, add
themselves, and have it **actually search AND remove** their data from a
meaningful fraction of target brokers, unattended, repeatably.

| Requirement | Status |
|---|---|
| Real working search for 6+/12 brokers | ✅ **10/16 live-searchable out of the box** — `advancedbackgroundchecks`, `beenverified`, `instantcheckmate`, `intelius` (clean HTTP 404 fix in PR #74), `peoplefinders`, `searchpeoplefree`, `spokeo`, `thatsthem` (2026 Tailwind DOM fix in PR #76), `truthfinder`, and `usphonebook` all work without external sidecar containers via Playwright + the built-in on-demand `patchright` solver (Spec 003 / PR #76); remaining 6 honestly fail closed with `requires_manual_verification` (0 PII sent; `clustrmaps` DNS-sinkholed to `127.0.0.1`, `radaris` transferred 2026-08-27) |
| At least one verified real removal submission | ❌ Zero — automated web paths either require a live confirmed match or fail closed on CAPTCHA/account gates (issue #8), and the new email deletion workflow has been live-tested on synthetic data rather than a real confirmed removal |
| Real-browser CAPTCHA/Turnstile solver | ✅ **Built-in by default (Spec 003 / PR #76)** — on-demand `patchright` solver reusing the container's Chromium under on-demand `Xvfb` (zero extra containers, single-slot mutex, SSRF/DNS/redirect guards, Web UI Settings toggle, and CIS-hardened Docker CI smoke test), with optional external `FLARESOLVERR_URL` / `TURNSTILE_SOLVER_URL` overrides (external-first with built-in fallback). Wired into `advancedbackgroundchecks`, `beenverified`, `thatsthem`, `searchpeoplefree`, `spokeo`, and `infotracer`. Free self-hosted reCAPTCHA v2 image/audio solving remains backlogged (issue #12) |
| Email-based removal path | ✅ Shipped (issue #9, PR #63) — zero-credential `mailto:` / Copy default **plus** optional zero-dependency TLS-enforced SMTP (`465` TLS / `587` mandatory `STARTTLS`) and read-only IMAPS (`993`, `EXAMINE` + `BODY.PEEK`) transport with Purelymail, Migadu, Fastmail, and Custom presets, per-broker alias routing (`symbolic_subaddress`, `plus_subaddress`, `domain_prefix`), rolling 24h send caps, reply deduplication (`lastReplyMessageId`), vault-only masked App Passwords, verified compliance emails on 13/16 adapters, 25 privacy-law jurisdictions + California DROP, ≥60% match-gated deletion and follow-up letters, deterministic local reply triage, encrypted `BrokerEmailRequest` lifecycle, and Settings + Review Modal Section 4 UI |
| Scheduled/recurring runs | ✅ Built and live-verified — `schedule-run` CLI command with vault settings, `dismissedCandidates`, reload-merge concurrency safety, shared stealth browser, and non-PII JSONL audit log |
| **Local web GUI** | ✅ Shipped (issues #9, #13, #14, #15, PRs #51–#76) — Hono 5 local/LAN Web UI (`4173`) with default HTTPS (`OPTOUTOS_TLS=auto`), `HttpOnly; SameSite=Strict; Secure` session cookies, configurable inactivity auto-lock (which cancels active runs), strict CSP/clickjacking/Origin guards, BWS and passphrase unlock with exponential brute-force backoff and fail-closed LAN BWS unlock guard (`OPTOUTOS_WEB_UNLOCK_SECRET`), authenticated `/api/system/status` probes, encrypted **Settings** modal (including the Built-In Solver toggle), household/relationship CRUD with offline USPS Pub 28 + opt-in US Census address verification and per-person authorized-agent capacity roles, per-person broker dashboard, minimum-evidence-gated match scoring + tie warnings, targeted `candidateId` takedown, persistent encrypted **"Not me"** suppression + cross-broker doppelgänger scoring, Review & Request Transparency modal, and PII-free audit log viewer with **Copy Summary** and **Export JSON** (`GET /api/people/:id/logs/export`, PR #74) |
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
  reachable from **both** the CLI and the local/LAN HTTPS Web GUI sharing one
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
- **Match-gated email deletion, reply triage, and optional TLS SMTP/IMAPS transport (`packages/core/src/email/`)**
  — 25 verified privacy-law jurisdictions + California DROP, ≥60%
  match-gated initial and follow-up letters (`refuse_id`,
  `overdue_reminder`, `final_notice`) with fail-closed
  `allowedProfileHosts` validation and strict PII withholding, local
  negation-aware broker reply classification, encrypted
  `BrokerEmailRequest` lifecycle metadata, zero-credential `mailto:` / Copy
  default, and optional zero-dependency `node:net`/`node:tls` SMTP + read-only
  IMAPS transport with per-broker aliases, 24h send caps, and vault-only App
  Passwords.
- **Per-broker & shared-owner-family request throttling and rate-limit cooldowns (`packages/core/src/brokers/throttler.ts`, PRs #65 & #71)**
  — paces consecutive requests to the same broker or shared-WAF family
  (`spokeo` + `thatsthem`; `usphonebook` + `advancedbackgroundchecks`; `intelius` + `truthfinder` + `instantcheckmate`) with a
  configurable jittered gap (default `10 s` + `0–8 s` random jitter),
  interleaves same-family adapters in household/scheduled runs, and trips an
  automatic exponential cooldown (`30 m → 60 m → 120 m` cap) on HTTP `429` /
  `WAF_RATE_LIMITED` so retries fail closed with `RATE_LIMIT_COOLDOWN`
  (`transport: "none"`, zero PII sent). Configurable via encrypted vault
  Settings, env vars (`OPTOUTOS_BROKER_*`), and the Web UI Settings modal
  (with active non-PII cooldown visibility and `POST /api/system/cooldowns/reset`).
- CI/security hygiene — GitHub Actions CI with full 40-char SHA action
  pinning (enforced by test), dedicated `Security` job (`npm audit`, Gitleaks
  v8.30.1 with scoped `.gitleaks.toml`, Semgrep OSS), Trivy v0.77.0 container
  scanning (blocking on fixed HIGH/CRITICAL app-library CVEs, with
  `npm`/`corepack` stripped from the runtime image), live CIS-hardened Docker
  image build (`--cap-drop=ALL --read-only` Playwright + default-HTTPS + DISA
  STIG header smoke test), Dependabot alerts and version updates with a 7-day
  supply-chain cooldown across npm, Docker, and GitHub Actions, explicit
  16-byte AES-256-GCM `authTagLength` hardening, CI `node --check public/app.js`
  frontend syntax check, deterministic Vitest hygiene, architecture, and spec
  harness sensors (`repo-hygiene.test.ts`, `architecture-harness.test.ts`, and
  `spec-harness.test.ts`), structured Stage-0 GitHub Issue intake forms,
  single-command `npm run verify`, and **667 passing tests across 70 test
  files** (`packages/core` 533, `apps/cli` 41, and `apps/web` 93).
  The repository follows GitHub Flow (short-lived branches, Conventional
  Commits, squash-only PRs, and a client-side `.githooks/pre-push` guard
  blocking direct pushes to `main`). The repository is currently private on
  GitHub Free, so CodeQL (configured excluding captured-HTML test fixtures) is
  gated on `private == false`, and GitHub branch protection / secret scanning
  are inactive while private.
- **Linting runs on Rslint** (typescript-go native), not ESLint +
  `@typescript-eslint` — switched 2026-09-09/10 after TypeScript 7's new
  Go-based compiler broke `@typescript-eslint` compatibility outright.

## Immediate priorities (in order, revised 2026-12-15)

1. **A first real, verified removal submission** (issue #8) — zero have
   happened across the project's life; still the single most important
   unmet milestone (now testable end to end via the automated Purelymail /
   Migadu SMTP + IMAPS email workflow or automated web paths).
2. **Live post-submit DOM capture for InfoTracer and BeenVerified's 13-state
   portal** — both solver-backed search paths are wired and fail closed on
   unrecognized HTML (`UNVERIFIED_RESULT_DOM`), awaiting first live capture
   with a local Turnstile/FlareSolverr daemon on a non-rate-limited IP.
3. **Self-hosted reCAPTCHA v2 solver** (issue #12) — backlogged; no clean,
   free, Playwright-automatable option found yet for ABC/USPhonebook's
   real reCAPTCHA gates.

See [Broker Coverage Status](Broker-Coverage-Status) for the live,
per-broker breakdown.
