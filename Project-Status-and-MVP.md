# Project Status & MVP

**Last updated: 2026-12-17 (PRs #62–#101 — Specs `004`–`012`: Built-In Local ONNX reCAPTCHA v2 Solver & Optional FOSS Sidecar, FOSS Zero-Knowledge Vision, Anti-Enrichment & Observed-Only Disclosure Gate, Abrogare Rebrand, Privacy Command Dashboard & Unattended Scheduler, Tier 1 PII-Free MCP Server, Two-Tier Broker Catalog with 625 official CalPrivacy Registry entries + custom brokers & exclusions, Built-In Recurring In-App Scheduler, First-Class CalPrivacy / CPPA & California Delete Act Compliance Matrix, Maiden / Former Names & Name Aliases, Built-In `patchright` Cloudflare & Turnstile Solver, Automated TLS SMTP/IMAPS Email Transport, and CodeQL/SAST/Gitleaks/Trivy CI Hardening).** This page is
intentionally blunt — see also
[`docs/ROADMAP.md`](https://github.com/abrogare/abrogare/blob/main/docs/ROADMAP.md)
in the repo, which this page summarizes.

## Is this an MVP yet? No.

An MVP for a data-broker removal tool means a user can install it, add
themselves, and have it **actually search AND remove** their data from a
meaningful fraction of target brokers, unattended, repeatably.

| Requirement | Status |
|---|---|
| Real working search for 6+/12 brokers | ✅ **10/16 live-searchable out of the box** — `advancedbackgroundchecks`, `beenverified`, `instantcheckmate`, `intelius` (clean HTTP 404 fix in PR #74), `peoplefinders`, `searchpeoplefree`, `spokeo`, `thatsthem` (2026 Tailwind DOM fix in PR #76), `truthfinder`, and `usphonebook` all work without external sidecar containers via Playwright + the built-in on-demand `patchright` solver (Spec 003 / PR #76); remaining 6 honestly fail closed with `requires_manual_verification` (0 PII sent; `clustrmaps` DNS-sinkholed to `127.0.0.1`, `radaris` transferred 2026-08-27) |
| At least one verified real removal submission | ❌ Zero — automated web paths either require a live confirmed match or fail closed on CAPTCHA/account gates (issue #8), and the new email deletion workflow has been live-tested on synthetic data rather than a real confirmed removal |
| Real-browser CAPTCHA/Turnstile/reCAPTCHA solver | ✅ **Built-in by default (Spec 003 / PR #76 + Spec 012 / PR #101)** — on-demand `patchright` solver reusing the container's Chromium under on-demand `Xvfb` (zero extra containers, single-slot mutex, SSRF/DNS/redirect guards, Web UI Settings toggle, and CIS-hardened Docker CI smoke test) **plus** a built-in zero-API local CPU ONNX reCAPTCHA v2 tile classifier (`onnxruntime-node` + SHA-256-pinned 14-class `recaptcha_cls_s.onnx` pre-baked in Docker, live-verified `4/5` against Google's demo), with optional self-hosted FOSS overrides (`FLARESOLVERR_URL`, `TURNSTILE_SOLVER_URL`, `ABROGARE_RECAPTCHA_SOLVER_URL`; paid CAPTCHA farms permanently banned; issue `#12` closed) |
| Email-based removal path | ✅ Shipped (issue #9, PR #63) — zero-credential `mailto:` / Copy default **plus** optional zero-dependency TLS-enforced SMTP (`465` TLS / `587` mandatory `STARTTLS`) and read-only IMAPS (`993`, `EXAMINE` + `BODY.PEEK`) transport with Purelymail, Migadu, Fastmail, and Custom presets, per-broker alias routing (`symbolic_subaddress`, `plus_subaddress`, `domain_prefix`), rolling 24h send caps, reply deduplication (`lastReplyMessageId`), vault-only masked App Passwords, verified compliance emails on 13/16 adapters, 25 privacy-law jurisdictions + California DROP, ≥60% match-gated deletion and follow-up letters, deterministic local reply triage, encrypted `BrokerEmailRequest` lifecycle, and Settings + Review Modal Section 4 UI |
| Broad broker catalog | ✅ **Shipped (Spec 005 / PR #92)** — Two-Tier Broker Catalog combining 16 live-searchable Tier A adapters, 625 official California Data Broker Registry (CalPrivacy / CPPA) Tier B entries with Sensitive PI disclosure flags, encrypted user custom brokers, household exclusions / "Asks too much" skip-list, and CPPA CSV refresh |
| Scheduled/recurring runs | ✅ **Shipped (Spec 006 / PR #93)** — zero-dependency built-in `InAppScheduler` inside the Web UI with opt-in Settings controls, live sidebar status badge, hardcoded search-only (`dryRun: true`) due re-checks (customizable 7–365 day cadence), read-only IMAPS reply sync, fail-closed vault-lock abort, and non-PII `.runs.jsonl` entries tagged `evidence.scheduled: true` |
| First-class CPPA & Delete Act compliance | ✅ **Shipped (Spec 007 / PR #94)** — [`docs/PRIVACY_COMPLIANCE.md`](https://github.com/abrogare/abrogare/blob/main/docs/PRIVACY_COMPLIANCE.md) control matrix, upgraded California letters citing CCPA/CPRA & Delete Act (`11 CCR §§ 7021, 7026, 7027, 7612-7621`) with auto-triggered `Cal. Civ. Code § 1798.121` Sensitive PI clauses (without expanding user PII), multi-milestone statutory clocks (10bd ack / 15bd opt-out / 45d/90d deletion / AB 883 30-day cycle from 2027-01-01), encrypted per-person California DROP tracker + `11 CCR §§ 7063/7621` Authorized Agent permission template, default-redacted regulator evidence packet downloads, and non-PII Tier 1 MCP compliance metrics |
| Anti-enrichment & observed-only gate | ✅ **Shipped (Spec 011 / PR #98)** — structural `buildObservedOnlyProfile()` & `enforceObservedOnlyGate()` enforcement guaranteeing Tier A removal forms and emails transmit strictly broker-observed fields plus a reply alias (never handing a broker fresher legal names, addresses, phones, or emails than it published), plus strict network-egress architecture-harness tests |
| Maiden / former names & name aliases | ✅ **Shipped (Spec 008 / PR #95)** — encrypted `formerNames` array on household profiles (max 10 entries, case-insensitive dedupe, non-echoing validation), `parseNameVariants()` + bounded minimal secondary searches (up to 3 variants under `BrokerThrottler`), local `observedName` and broker `extra.aliases` corroboration without score inflation, drafting-boundary verification so deletion letters never disclose unused former names, Tier 1 MCP redaction, and Web UI input + review badges |
| Tier 1 PII-free MCP server | ✅ **Shipped (Spec 004)** — `stdio` + opt-in TLS Streamable HTTP MCP server exposing strictly aggregate non-PII status, catalog, scheduler, and compliance metrics enforced by `assertNoPiiLeak()` |
| **Local web GUI** | ✅ Shipped (issues #9, #13, #14, #15, PRs #51–#76) — Hono 5 local/LAN Web UI (`4173`) with default HTTPS (`ABROGARE_TLS=auto`), `HttpOnly; SameSite=Strict; Secure` session cookies, configurable inactivity auto-lock (which cancels active runs), strict CSP/clickjacking/Origin guards, BWS and passphrase unlock with exponential brute-force backoff and fail-closed LAN BWS unlock guard (`ABROGARE_WEB_UNLOCK_SECRET`), authenticated `/api/system/status` probes, encrypted **Settings** modal (including the Built-In Solver toggle), household/relationship CRUD with offline USPS Pub 28 + opt-in US Census address verification and per-person authorized-agent capacity roles, per-person broker dashboard, minimum-evidence-gated match scoring + tie warnings, targeted `candidateId` takedown, persistent encrypted **"Not me"** suppression + cross-broker doppelgänger scoring, Review & Request Transparency modal, and PII-free audit log viewer with **Copy Summary** and **Export JSON** (`GET /api/people/:id/logs/export`, PR #74) |
| Packaged install (not "clone + npm build") | ✅ Shipped as CIS-hardened Docker / Rancher Desktop container (2026-12-14) — multi-stage `Dockerfile` (`mcr.microsoft.com/playwright:v1.66.0-noble`, non-root `pwuser`, SHA-256-verified `bws` v2.1.0), CIS-hardened `compose.yml` (`cap_drop: [ALL]`, `read_only: true` + `noexec,nosuid` `/tmp` tmpfs, `pids_limit: 512`, `mem_limit: 2g`, `no-new-privileges:true`, optional `--profile flaresolverr`, `--profile byparr`, and `--profile cli`), **HTTPS by default** (`ABROGARE_TLS=auto`), and `docs/DOCKER.md` + `docs/SECURITY_BENCHMARKS.md` (native desktop installer still deferred) |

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
  Settings, env vars (`ABROGARE_BROKER_*`), and the Web UI Settings modal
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
  single-command `npm run verify`, and **701 passing tests across 77 test
  files** (`packages/core` 589 across 58 files, and `apps/web` 112 across 19
  files; the standalone `apps/cli` wrapper was retired into the cohesive Web UI
  backed by `@abrogare/core`).
  The repository follows GitHub Flow (short-lived branches, Conventional
  Commits, squash-only PRs, and a client-side `.githooks/pre-push` guard
  blocking direct pushes to `main`), with active CodeQL `security-extended`
  scanning (excluding captured-HTML test fixtures).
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
