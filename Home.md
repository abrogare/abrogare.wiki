# Home

Welcome to the **Abrogare** (*"Privacy as a Right."*) wiki — formerly OptOutOS — a FOSS, local-first platform for removing
your personal data from online data brokers ("people search" sites).

This wiki is the human-friendly front door; the authoritative,
version-controlled source for all of this content lives in the repo's
[`docs/`](https://github.com/OptOutOS/optoutos/tree/main/docs) folder and
root-level governance files. If the two ever disagree, the repo is correct —
open an issue.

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

## Current honest status (2026-12-17, PRs #62–#96 — Specs 004–009 (+ Spec 010 rebrand to Abrogare): Overview Dashboard & Unattended Scheduler, Tier 1 PII-Free MCP Server, Two-Tier 625-Broker CalPrivacy Catalog + Custom Brokers & Exclusions, Built-In Recurring Scheduler, First-Class CalPrivacy / CPPA & Delete Act Compliance Matrix, Maiden / Former Names & Name Aliases, Built-In Out-of-the-Box Cloudflare & Turnstile Solver, Automated TLS SMTP/IMAPS Transport, and SAST/CodeQL/Trivy CI Hardening)

🚧 **Working spike / pre-alpha with a hardened core and functional local Web UI** — not yet an MVP. See
[Project Status & MVP](Project-Status-and-MVP) for exactly what that means
and what's missing.

## Pages in this wiki

- [Getting Started](Getting-Started)
- [Running a Test Search](Running-a-Test-Search)
- [Project Status & MVP](Project-Status-and-MVP)
- [Architecture & Design](Architecture-and-Design)
- [Requirements](Requirements)
- [Broker Coverage Status](Broker-Coverage-Status)
- [Threat Model & Security](Threat-Model-and-Security)
- [Contributing](Contributing)
