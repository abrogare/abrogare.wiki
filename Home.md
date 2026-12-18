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

## Current honest status (2026-12-18, PRs #62–#117 — Specs 004–016c: Waves 1, 2, & 3 Complete — Multi-State CA/TX/OR Statutory Catalog Fusion [796 Built-In Brokers], Declarative Tier A Adapter Engine [47 Adapters / 21 Live-Searchable / 41 Verified Compliance Emails], Built-In Local ONNX reCAPTCHA v2 Solver, Full-Loop Re-Scan Verification + Domain-Verified IMAPS Confirmation-Link Execution + AES-256-GCM Proof Artifacts & Inline Proof Viewer, Parent-Company Cascade Suppression, Standalone Printable HTML Regulator Complaints, Zero-PII Progress Digest & `.ics` Calendar Check-Ins, State-First Guided Onboarding, Portable Encrypted Vault Backup/Restore, 22-Module Wave 3 Privacy Shield + Protected Consumer Minor Freeze Letters, Deterministic Local Mock-Broker Full-Loop E2E, Anti-Enrichment Observed-Only Disclosure Gate, Tier 1 PII-Free MCP Server, Built-In Recurring Scheduler, and CodeQL/actionlint/zizmor/Trivy/Cosign CI Hardening)

🚧 **Waves 1, 2, & 3 complete (pre-alpha with hardened core, full Consumer Web UI, and deterministic mock-broker E2E)** — next milestone is **Spec 017** (1-Click Desktop Companion + Optional Free Zero-Knowledge E2EE Sync). See
[Project Status & MVP](Project-Status-and-MVP) for exactly what is shipped and verified
and what's next.

## Pages in this wiki

- [Getting Started](Getting-Started)
- [Running a Test Search](Running-a-Test-Search)
- [Project Status & MVP](Project-Status-and-MVP)
- [Architecture & Design](Architecture-and-Design)
- [Requirements](Requirements)
- [Broker Coverage Status](Broker-Coverage-Status)
- [Threat Model & Security](Threat-Model-and-Security)
- [Contributing](Contributing)
