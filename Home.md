# Home

Welcome to the **Abrogare** (*"Privacy as a Right."*) wiki — formerly OptOutOS — a FOSS, local-first platform for removing
your personal data from online data brokers ("people search" sites).

This wiki is the human-friendly front door; the authoritative,
version-controlled source for all of this content lives in the repo's
[`docs/`](https://github.com/abrogare/abrogare/tree/main/docs) folder and
root-level governance files. If the two ever disagree, the repo is correct —
open an issue.


### Why the Name "Abrogare"?

***Abrogare*** *(Latin: to formally repeal, annul, or revoke by right or law — the root of the English word "abrogate").*

We chose **Abrogare** as a statement of principle: privacy should be a right, not a favor you ask brokers for or a subscription you rent from a third party. In practice, outside a few jurisdictions (such as California), most US data brokers face little legal recourse if they relist you later — removals are often temporary until laws change, which is why Abrogare includes scheduled re-checks.

### Why Abrogare Is Different

Most commercial data-removal services collect a complete, user-verified profile and send broad removal requests across their broker list. Even when done in good faith, mass-sending full profiles has an unintended side effect: brokers can receive fresh, user-verified data for people they did not previously list or for stale and inaccurate records.

Abrogare takes a local-first, search-first approach:
- **No removal request to a searchable broker that does not have you listed** (search-first with minimal `searchFields`, local confidence & evidence gates, fail closed; non-public registry brokers require explicit per-broker opt-in).
- **Minimized, observed-only deletion disclosures (Spec 011 / PR #98):** every Tier A removal form and email is structurally gated to transmit strictly broker-observed fields plus a reply alias — withholding street, ZIP, DOB, phones, middle name, relatives, and unobserved names by default.
- **Zero central PII server** (your household data stays in your own local encrypted vault with zero telemetry).

## Start here

- **New user?** → [Getting Started](Getting-Started) — install, run your
  first (dry-run, harmless) test search.
- **Want to know if this is ready for real use?** → [Project Status & MVP](Project-Status-and-MVP)
- **Curious how it works / why it's built this way?** → [Architecture & Design](Architecture-and-Design)
- **Want to contribute?** → [Contributing](Contributing)
- **Concerned about privacy/security?** → [Threat Model & Security](Threat-Model-and-Security)

## What is Abrogare?

Data brokers and people-search sites (Advanced Background Checks, Spokeo,
Whitepages, and similar) republish your name, address, phone number, and
relatives — usually sourced from a small set of aggregators. Abrogare
automates opting out of those aggregators, prioritizing **privacy, security,
and an honest account of what actually works** over convenience shortcuts
that require trusting a third party with your PII.

**Core principle**: search a broker using only your first and last name (the
minimum any broker's own search UI requires), compare the results against
your locally-stored full profile *on your own device*, and only submit a
removal request once a match is confirmed with real confidence. The broker
never receives more of your PII than the search step strictly required.

## Current honest status (2026-12-21, PRs #62–#140 — Specs 004–023 Complete)

🚧 **Core engine, encrypted SQLite operational pipeline, Web UI, Tauri 2 Desktop wrapper, Zero-Knowledge E2EE Sync, and `abrogare.org` static site are shipped and verified in CI (900 passing tests across 110 test files, 0 open code-scanning alerts)** — including:
- **Multi-State Statutory Catalog & Declarative Adapters (Specs 005, 013, 014):** **796 built-in brokers** (47 Tier A adapters — 21 live-searchable out of the box, 41 verified compliance emails — plus 749 official CA/TX/OR statutory Tier B registries).
- **Local Anti-Bot Solvers & Anti-Enrichment Gate (Specs 003, 011, 012):** Built-in `patchright` Cloudflare/Turnstile solver + local CPU ONNX reCAPTCHA v2 tile classifier, plus strict observed-only deletion disclosures.
- **Persistent Match Review, Encrypted SQLite WAL Engine, & Autonomous Pipeline (Specs 021, 022, 023 / PRs #137, #139, #140):** Persistent vault match review queue, zero-dependency `node:sqlite` operational engine with row-level AES-256-GCM + AAD and keyed HMAC-SHA256 digests, unlimited historical observed listings, 14-stage broker lifecycle & SLA tracking, crash-recoverable 8-job durable worker (`search_broker`, `web_opt_out`, `email_opt_out`, `email_follow_up`, `imap_sync`, `confirm_link`, `verify_removal`, `health_probe`), smart channel router with automatic Web → Email failover, multi-page search pagination (same-origin HTTPS, bounded to 5–10 pages / 500 candidates), and SSRF-hardened confirmation-link clicking.
- **Desktop, Sync, Email UX, & Public Site (Specs 017, 018, 019, 020):** Native Tauri 2 cross-platform Desktop wrapper (`linux-x64`, `macos-arm64`, `windows-x64`), optional zero-knowledge BYO Folder/WebDAV/S3 E2EE Sync + Ed25519 signed catalog manifests, streamlined TLS SMTP/IMAPS setup & DNS checks (`docs/EMAIL_SETUP.md`), Tier 1 PII-free MCP server, and the zero-backend `abrogare.org` static site.

See [Project Status & MVP](Project-Status-and-MVP) for the exact breakdown of what is verified and what remains before `v0.1.0`.

## Pages in this wiki

- [Getting Started](Getting-Started)
- [Running a Test Search](Running-a-Test-Search)
- [Project Status & MVP](Project-Status-and-MVP)
- [Architecture & Design](Architecture-and-Design)
- [Requirements](Requirements)
- [Broker Coverage Status](Broker-Coverage-Status)
- [Threat Model & Security](Threat-Model-and-Security)
- [Contributing](Contributing)
