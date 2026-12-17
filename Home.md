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

### Why Abrogare Is Different — Avoiding Accidental Broker Data Enrichment

Most commercial data-removal services collect a complete, user-verified profile and send broad removal requests across their broker list. Even when done in good faith, mass-sending full, truthful profiles has an unintended side effect: brokers receive **fresh, user-verified data** — including for people they did not previously list, or for stale and inaccurate records. A broker may unlist the profile for a period, only for it to reappear later with *more accurate data* as a byproduct of the removal request itself.

Abrogare is built to avoid that trap:
- **We never send your info to a broker that does not have you listed** (search-first with minimal fields, local confidence & evidence gates, fail closed).
- **We never send more data than the broker already has** (minimal `searchFields` and strictly minimal deletion disclosures).
- **We never correct inaccurate or incomplete broker data** by supplying extra or verified details as a byproduct of opting out.
- **Zero central PII server** (your household data stays in your own local encrypted vault).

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
