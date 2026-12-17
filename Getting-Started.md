# Getting Started

## Option 1: Docker / Rancher Desktop (recommended)

No local Node.js or Playwright Chromium installation required:

```bash
git clone https://github.com/abrogare/abrogare.git
cd abrogare
docker compose up -d --build
```

Open **https://127.0.0.1:4173** in your browser. Both encryption at rest (`AES-256-GCM` + `scrypt` or Bitwarden Secrets Manager) and encryption in transit (HTTPS with an auto-generated, persisted ECDSA P-256 self-signed cert in `/data/tls`, or bring-your-own Let's Encrypt / CA PEMs) are enabled by default. To serve directly on a NAS / LAN IP and any custom port, set `ABROGARE_PUBLISH_HOST=0.0.0.0`, `ABROGARE_WEB_PORT=<port>`, and `ABROGARE_ALLOWED_ORIGIN=https://<nas-ip>:<port>` (or `https://<fqdn>` with Let's Encrypt DNS-01 certs or behind a TLS reverse proxy). The container runs strictly as non-root `pwuser` and bundles matching Chromium and the SHA-256-verified Bitwarden Secrets Manager CLI (`bws`). See [`docs/DOCKER.md`](https://github.com/abrogare/abrogare/blob/main/docs/DOCKER.md) for NAS/LAN setup, Let's Encrypt DNS-01 options, Bitwarden Secrets Manager mode, the optional internal-only `--profile flaresolverr` sidecar, and one-shot `schedule-run`.

## Option 2: Local Node.js build

### Prerequisites

- Node.js 22.12+ (required by Rslint native TypeScript configs and Hono v5 —
  see [Contributing](Contributing))
- npm
- Git

## Clone and build

```bash
git clone https://github.com/abrogare/abrogare.git
cd abrogare
npm install
npx playwright install chromium
npm run build
```

## Verify it works (CLI or local Web UI)

```bash
# CLI smoke check
cd apps/cli
node dist/cli.js list-brokers

# Or launch the local-only Web UI on https://127.0.0.1:4173
npm run web
```

You should see the registered broker ids (e.g. `spokeo`, `intelius`,
`usphonebook`, `advancedbackgroundchecks`, `whitepages`, ...). If this
works, you're ready to try a real search — see
[Running a Test Search](Running-a-Test-Search).

## A note on realistic expectations

**Ten of sixteen registered brokers** support live search **out of the box** —
no FlareSolverr, Byparr, or Turnstile sidecar container needed (`advancedbackgroundchecks`,
`beenverified`, `instantcheckmate`, `intelius`, `peoplefinders`, `searchpeoplefree`,
`spokeo`, `thatsthem`, `truthfinder`, and `usphonebook`). Every other broker id
currently returns `requires_manual_verification` with zero PII sent — this is
honest, not broken. **Thirteen brokers** have verified compliance emails for
drafting match-gated deletion letters and triaging broker replies inside the
Web UI Review modal, and the Logs page includes **Copy Summary** and **Export
JSON** buttons for PII-free audit exports. See
[Broker Coverage Status](Broker-Coverage-Status) for the live-verified state of
all brokers, and [Project Status & MVP](Project-Status-and-MVP) for what's
actually done vs. still needed.

## Built-in Cloudflare & Turnstile solver (and optional external overrides)

Abrogare includes a **built-in, on-demand `patchright` Cloudflare & Turnstile
solver** enabled by default (using the Playwright Chromium already bundled in
the container under an on-demand Linux `Xvfb` display — zero extra containers
and zero idle RAM). It launches an isolated, zero-cookie browser context only
when a broker serves a Cloudflare interstitial or Turnstile widget, and tears
down immediately afterward.

You can toggle it off via **Settings → Anti-Bot Solvers** in the Web UI or
`ABROGARE_BUILTIN_SOLVER=0`, or optionally point `FLARESOLVERR_URL` /
`TURNSTILE_SOLVER_URL` at your own self-hosted local/LAN sidecar (which takes
priority with automatic fallback to the built-in solver). See
[`docs/FLARESOLVERR.md`](https://github.com/abrogare/abrogare/blob/main/docs/FLARESOLVERR.md)
for details.

## Running recurring checks

Once you've added yourself via `optoutos person add` (see
[Running a Test Search](Running-a-Test-Search)), you can run
`optoutos schedule-run --store <path>` to re-check every broker whose
re-check interval has elapsed (default ~100 days, dry-run by default). See
[`docs/SCHEDULING.md`](https://github.com/abrogare/abrogare/blob/main/docs/SCHEDULING.md)
in the repo for cadence rationale and cron/Task Scheduler setup.
