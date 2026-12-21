# Project Status & MVP

**Last updated: 2026-12-21 (PRs #62–#140 — Specs `004`–`023` complete: Persistent Vault Match Review Queue & Web UI Declutter [Spec 021 / PR #137], Zero-Dependency Encrypted SQLite WAL Operational Engine + Unlimited Observed Listings + 14-Stage Lifecycle/SLA Timeline + Crash-Recoverable Durable Job Queue [Spec 022 / PR #139], Autonomous Opt-Out Pipeline + Smart Channel Router + Multi-Page Search Pagination + Autonomous SLA Sweep + SSRF-Hardened Confirmation-Link Clicking + Re-Search Verification [Spec 023 / PR #140], Native Tauri 2 Desktop Packaging + Cross-Platform CI Matrix [Spec 019], Optional Free Zero-Knowledge E2EE Sync + Ed25519 Signed Catalog Manifest [Spec 017], `abrogare.org` Zero-Backend Public Site [Spec 018], Streamlined Email Setup UX & Reference-Only MCP Setup Tools [Spec 020], Built-In Local ONNX reCAPTCHA v2 Solver, Multi-State CA/TX/OR Statutory Catalog Fusion [796 built-in brokers], Declarative Tier A Adapter Engine [47 adapters / 21 live-searchable / 41 verified compliance emails], Full-Loop Verification + Encrypted Proof Artifacts, 22-Module Direct Defenses, and CodeQL/actionlint/zizmor/SAST/Gitleaks/Trivy/Cosign CI Hardening).** This page is
intentionally blunt — see also
[`docs/ROADMAP.md`](https://github.com/abrogare/abrogare/blob/main/docs/ROADMAP.md)
in the repo, which this page summarizes.

## Is this an MVP yet? No.

An MVP for a data-broker removal tool means a user can install it, add
themselves, and have it **actually search AND remove** their data from a
meaningful fraction of target brokers, unattended, repeatably.

| Requirement | Status |
|---|---|
| Real working search across people-search brokers | ✅ **21/47 Tier A live-searchable out of the box (Spec 014 / PR #104)** — 16 hand-crafted + 31 Zod-validated declarative adapters (`addresses`, `advancedbackgroundchecks`, `allpeople`, `anywho`, `beenverified`, `cyberbackgroundchecks`, `freepeopledirectory`, `instantcheckmate`, `intelius`, `mylife`, `peoplefinders`, `searchpeoplefree`, `smartbackgroundchecks`, `spokeo`, `thatsthem`, `truthfinder`, `usapeoplesearch`, `usphonebook`, `ussearch`, `veripages`, `zabasearch`), all independently live-probed `2026-12-17`; remaining 26 honestly fail closed with `requires_manual_verification` (0 PII sent) |
| At least one verified removal loop | ⚠️ **Verified end-to-end via deterministic local mock-broker full-loop E2E (Spec 016c / PR #115)** — match → encrypted `before_removal` PNG → IMAPS reply with phishing rejection + trusted link → verified confirmation click → mock broker removes listing → re-scan `verified_gone` + encrypted `after_verified_gone` PNG → zero-PII digest → locked `423`; live household submission awaits a user with an active broker listing (issue #8) |
| Real-browser CAPTCHA/Turnstile/reCAPTCHA solver | ✅ **Built-in by default (Spec 003 / PR #76 + Spec 012 / PR #101)** — on-demand `patchright` solver reusing the container's Chromium under on-demand `Xvfb` (zero extra containers, single-slot mutex, SSRF/DNS/redirect guards, Web UI Settings toggle, and CIS-hardened Docker CI smoke test) **plus** a built-in zero-API local CPU ONNX reCAPTCHA v2 tile classifier (`onnxruntime-node` + SHA-256-pinned 14-class `recaptcha_cls_s.onnx` pre-baked in Docker, live-verified `4/5` against Google's demo), with optional self-hosted FOSS overrides (`FLARESOLVERR_URL`, `TURNSTILE_SOLVER_URL`, `ABROGARE_RECAPTCHA_SOLVER_URL`; paid CAPTCHA farms permanently banned; issue `#12` closed) |
| Email-based removal path | ✅ Shipped (issue #9, PR #63, expanded in PRs #104, #105, & #136 / Spec 020) — zero-credential `mailto:` / Copy default **plus** optional zero-dependency TLS-enforced SMTP (`465` TLS / `587` mandatory `STARTTLS`) and read-only IMAPS (`993`, `EXAMINE` + `BODY.PEEK`) transport with Purelymail, Migadu, Fastmail, and Custom presets, per-broker alias routing with live Web UI previews and contextual fields, inline SMTP/IMAP test banners, live MX/SPF/DKIM/DMARC DNS readiness checks, [`docs/EMAIL_SETUP.md`](https://github.com/abrogare/abrogare/blob/main/docs/EMAIL_SETUP.md), rolling 24h send caps, reply deduplication, vault-only masked App Passwords, verified public compliance emails on **41/47** Tier A adapters and **574/749** Tier B registry brokers, 25 privacy-law jurisdictions + California DROP, ≥60% match-gated letters, local reply triage, and domain-bound SSRF-hardened confirmation-link verification |
| Broad multi-state broker catalog | ✅ **Shipped (Spec 005 / PR #92 + Spec 013 / PR #103 + Spec 014 / PR #104)** — Two-Tier Multi-State Broker Catalog combining **47 Tier A** people-search adapters, **749 official Tier B** statutory registry entries fused cleanly from California CalPrivacy/CPPA (`625`), Texas SOS Ch. 510 (`433`, with breach & known-child disclosures), and Oregon DFR (`399`) + VT Act 138 (`2027-01-01`) hook (**796 built-in brokers** total, 20 parent-company cascade families, 454 multi-state entries, zero personal employee emails in git), plus encrypted user custom brokers and household exclusions |
| Full-loop verification, proof, cascade, & escalation | ✅ **Shipped (Specs 015 & 016c / PRs #105, #110, #115)** — automated re-scan verification (`verified_gone` / `reappeared` / `still_listed`) overriding broker self-reported `done_claimed` in the "Needs You" inbox, domain-verified IMAPS confirmation-link extraction + 1-click Web UI execution (`/confirm-link/execute`) + opt-in fail-closed `confirmLinksAutomatically`, AES-256-GCM + AAD `EncryptedProofStore` with automated Playwright before/after/reappearance PNG capture & CSP-hardened inline Web UI Proof Viewer, parent-company cascade suppression planner, standalone zero-CDN printable HTML regulator complaint packets (`?format=html`), and strictly zero-PII household progress digests (`GET /api/digest` + Tier 1 MCP `abrogare_get_progress_digest`) |
| Consumer onboarding, backup/restore, `.ics`, & Privacy Shield | ✅ **Shipped (Specs 016, 016b, & 016c / PRs #106, #110, #115)** — full Web UI parity verified via real Playwright Chromium HTTPS E2E (`apps/web/src/ui-e2e.test.ts`), state-first Guided Onboarding Plan (`GET /api/onboarding/plan`), portable OWASP scrypt + AES-256-GCM encrypted backup/restore with `dryRun` preview (`POST /api/backup/export`, `POST /api/backup/restore`), RFC 5545 strictly zero-PII repeating `.ics` check-in calendar (`GET /api/calendar/checkins.ics`), complete **22-module Wave 3 Privacy Shield** across 9 categories (5 credit freezes, OptOutPrescreen, FTC Do Not Call, LexisNexis, CA DROP, FTC IdentityTheft.gov, Google *Results About You* & Street View blur, Bing removal, PimEyes & FaceCheck with ID-redaction cautions, CatalogChoice, Valpak, DMAchoice with honest fee badge, DAA WebChoices, Healthcare NPI, State ACP, and Protected Consumer freezes), plus `15 U.S.C. § 1681c-1(j)` minor/adult credit freeze letter downloads (`GET /api/people/:id/minor-freeze-letter`) |
| Scheduled/recurring runs | ✅ **Shipped (Spec 006 / PR #93)** — zero-dependency built-in `InAppScheduler` inside the Web UI with opt-in Settings controls, live sidebar status badge, hardcoded search-only (`dryRun: true`) due re-checks (customizable 7–365 day cadence), read-only IMAPS reply sync, fail-closed vault-lock abort, and non-PII `.runs.jsonl` entries tagged `evidence.scheduled: true` |
| First-class CPPA & Delete Act compliance | ✅ **Shipped (Spec 007 / PR #94)** — [`docs/PRIVACY_COMPLIANCE.md`](https://github.com/abrogare/abrogare/blob/main/docs/PRIVACY_COMPLIANCE.md) control matrix, upgraded California letters citing CCPA/CPRA & Delete Act (`11 CCR §§ 7021, 7026, 7027, 7612-7621`) with auto-triggered `Cal. Civ. Code § 1798.121` Sensitive PI clauses (without expanding user PII), multi-milestone statutory clocks (10bd ack / 15bd opt-out / 45d/90d deletion / AB 883 30-day cycle from 2027-01-01), encrypted per-person California DROP tracker + `11 CCR §§ 7063/7621` Authorized Agent permission template, default-redacted regulator evidence packet downloads, and non-PII Tier 1 MCP compliance metrics |
| Anti-enrichment & observed-only gate | ✅ **Shipped (Spec 011 / PR #98)** — structural `buildObservedOnlyProfile()` & `enforceObservedOnlyGate()` enforcement guaranteeing Tier A removal forms and emails transmit strictly broker-observed fields plus a reply alias (never handing a broker fresher legal names, addresses, phones, or emails than it published), plus strict network-egress architecture-harness tests |
| Maiden / former names & name aliases | ✅ **Shipped (Spec 008 / PR #95)** — encrypted `formerNames` array on household profiles (max 10 entries, case-insensitive dedupe, non-echoing validation), `parseNameVariants()` + bounded minimal secondary searches (up to 3 variants under `BrokerThrottler`), local `observedName` and broker `extra.aliases` corroboration without score inflation, drafting-boundary verification so deletion letters never disclose unused former names, Tier 1 MCP redaction, and Web UI input + review badges |
| Tier 1 PII-free MCP server | ✅ **Shipped (Spec 004 + Spec 020 / PR #136)** — `stdio` + opt-in TLS Streamable HTTP MCP server exposing 9 strictly non-PII Tier 1 tools (status, catalog, email setup status + DNS check, read-only SMTP/IMAP transport test, dashboard, progress digest, audit log, dry-run due checks, reply sync) plus opt-in (`ABROGARE_MCP_ALLOW_SETUP=1`) reference-only `abrogare_configure_email_transport` (`env` / `bws` UUID binding; raw passwords rejected fail-closed), all enforced by `assertNoPiiInMcpOutput()` |
| **Local web GUI** | ✅ Shipped (issues #9, #13, #14, #15, PRs #51–#140, Specs 020–023) — Hono 5 local/LAN Web UI (`4173`) with default HTTPS (`ABROGARE_TLS=auto`), `HttpOnly; SameSite=Strict; Secure` session cookies, configurable inactivity auto-lock (which cancels active runs and stops the durable job runner), strict CSP/clickjacking/Origin guards, BWS and passphrase unlock with exponential brute-force backoff and fail-closed LAN BWS unlock guard (`ABROGARE_WEB_UNLOCK_SECRET`), authenticated `/api/system/status` probes, encrypted **Settings** modal, household/relationship CRUD, per-person broker dashboard, **persistent encrypted vault match review queue** (Spec 021), candidate-first Review Modal with **SQLite History / SLA / Email timeline drawer** (Spec 022), **Durable Job Queue modal** with `Run Auto-Protect` and `Sweep SLAs` controls (Spec 023), minimum-evidence-gated match scoring + tie warnings, targeted `candidateId` takedown, persistent encrypted **"Not me"** suppression + cross-broker doppelgänger scoring, and PII-free audit log viewer with **Copy Summary** and **Export JSON** |
| **Encrypted SQLite Engine & Autonomous Pipeline** | ✅ **Shipped (Specs 022 & 023 / PRs #139 & #140)** — zero-dependency embedded `node:sqlite` WAL operational engine with row-level AES-256-GCM + AAD, keyed HMAC-SHA256 digests, DISA DB SRG PRAGMA hardening, zero plaintext PII across `.engine.db`, `-wal`, and `-shm`, unlimited historical `observed_listings`, 14-stage `broker_lifecycle` & SLA tracking, crash-recoverable 8-job `DurableJobRunner` (`search_broker`, `web_opt_out`, `email_opt_out`, `email_follow_up`, `imap_sync`, `confirm_link`, `verify_removal`, `health_probe`), smart channel router (`web_opt_out` → `email_opt_out` → `manual_guided`) with automatic Web → Email failover, bounded multi-page broker search pagination (same-origin HTTPS, 5 default / 10 max pages, 500-candidate cap), autonomous SLA sweeps (Day 15 follow-up, Day 30–45 final notice, 14-day removal verification), and pre-navigation SSRF-hardened Playwright confirmation-link clicking |
| Packaged install (Docker + Native Desktop + Sync) | ✅ **Shipped (Specs 017 & 019)** — CIS-hardened Docker / Rancher Desktop container (`mcr.microsoft.com/playwright:v1.66.1-noble`, non-root `pwuser`, SHA-256-verified `bws` v2.1.0, `cap_drop: [ALL]`, `read_only: true`, default HTTPS, live `EngineDatabase` PRAGMA & zero-PII smoke tests in CI), **native Tauri 2 Desktop wrapper** verified in 3-OS CI (`linux-x64`, `macos-arm64`, `windows-x64`) with bundled Node `node:sqlite` verification, and optional **Zero-Knowledge BYO E2EE Sync** (Folder, WebDAV, S3 SigV4) + Ed25519 signed catalog update manifests |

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
  pinning (enforced by test), dedicated `Security` job (digest-pinned
  `actionlint`, SHA-pinned `zizmor`, `npm audit`, Gitleaks v8.30.1 with scoped
  `.gitleaks.toml`, Semgrep OSS), Trivy v0.77.0 container scanning (blocking on
  fixed HIGH/CRITICAL app-library CVEs, with `npm`/`corepack` stripped and
  foreign `onnxruntime-node` binaries trimmed from the runtime image), live
  CIS-hardened Docker image build (`tzdata`, `--cap-drop=ALL --read-only`
  Playwright + ONNX CPU forward-pass + default-HTTPS + DISA STIG header smoke
  test, solver sidecars defaulting to `LOG_LEVEL=error` and `LOG_HTML=false`),
  signed multi-arch GHCR images (SLSA build provenance + keyless Cosign),
  `release-please` SemVer releases + `CHANGELOG.md`, weekly zero-PII
  `broker-audit.yml` DNS/MX catalog liveness audits, Dependabot alerts and
  version updates with a 7-day supply-chain cooldown, Secret Scanning + Push
  Protection, Private Vulnerability Reporting, GitHub Discussions, explicit
  16-byte AES-256-GCM `authTagLength` hardening, frontend `node --check` on
  `app.js`, `directory.js`, and `consumer-ux.js`, deterministic Vitest hygiene,
  architecture, and spec harness sensors (`repo-hygiene.test.ts`,
  `architecture-harness.test.ts`, and `spec-harness.test.ts`), structured
  GitHub Issue forms (`bug`, `feature`, `broker`, `feedback`), single-command
  `npm run verify`, and **900 passing tests across 110 test files**
  (`packages/core` 743 across 78 files, and `apps/web` 157 across 32 files).
  The repository is public on GitHub with an active `Protect main` ruleset
  enforcing PR-only squash merges, native GitHub Stacked Pull Requests (`gh stack`)
  for dependent PR chains, and 5 required checks (`Verify`, `Security`,
  `Docker`, CodeQL `javascript-typescript`, and CodeQL `actions`) alongside a
  client-side `.githooks/pre-push` guard.
- **Linting runs on Rslint** (typescript-go native), not ESLint +
  `@typescript-eslint` — switched 2026-09-09/10 after TypeScript 7's new
  Go-based compiler broke `@typescript-eslint` compatibility outright.

## Immediate priorities (in order, revised 2026-12-21)

1. **Live broker removal verification on a real active listing** (issue #8) — already proven end-to-end against a deterministic local mock broker in CI (Spec 016c) and across the full 8-job autonomous SQLite pipeline (Specs 022 & 023).
2. **Code signing & notarization for public Tauri 2 Desktop release installers** (`v0.1.0` launch readiness) — 3-OS CI builds (`linux-x64`, `macos-arm64`, `windows-x64`) are green and passing on every PR.
3. **Ongoing broker selector & compliance-email maintenance** driven by the weekly zero-PII 5-pillar `catalog-integrity.yml` audit.

See [Broker Coverage Status](Broker-Coverage-Status) for the live,
per-broker breakdown.
