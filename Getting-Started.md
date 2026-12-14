# Getting Started

## Option 1: Docker / Rancher Desktop (recommended)

No local Node.js or Playwright Chromium installation required:

```bash
git clone https://github.com/OptOutOS/optoutos.git
cd optoutos
docker compose up -d --build
```

Open **https://127.0.0.1:4173** in your browser. Both encryption at rest (`AES-256-GCM` + `scrypt` or Bitwarden Secrets Manager) and encryption in transit (HTTPS with an auto-generated, persisted ECDSA P-256 self-signed cert in `/data/tls`, or bring-your-own Let's Encrypt / CA PEMs) are enabled by default. To serve directly on a NAS / LAN IP and any custom port, set `OPTOUTOS_PUBLISH_HOST=0.0.0.0`, `OPTOUTOS_WEB_PORT=<port>`, and `OPTOUTOS_ALLOWED_ORIGIN=https://<nas-ip>:<port>` (or `https://<fqdn>` with Let's Encrypt DNS-01 certs or behind a TLS reverse proxy). The container runs strictly as non-root `pwuser` and bundles matching Chromium and the SHA-256-verified Bitwarden Secrets Manager CLI (`bws`). See [`docs/DOCKER.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/DOCKER.md) for NAS/LAN setup, Let's Encrypt DNS-01 options, Bitwarden Secrets Manager mode, the optional internal-only `--profile flaresolverr` sidecar, and one-shot `schedule-run`.

## Option 2: Local Node.js build

### Prerequisites

- Node.js 22.12+ (required by Rslint native TypeScript configs and Hono v5 —
  see [Contributing](Contributing))
- npm
- Git

## Clone and build

```bash
git clone https://github.com/OptOutOS/optoutos.git
cd optoutos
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

**Three brokers** (`spokeo`, `intelius`, `usphonebook`) support live direct
search via Playwright, and a fourth (`advancedbackgroundchecks`) works with
local FlareSolverr. Every other broker id currently returns
`requires_manual_verification` with zero PII sent — this is honest, not
broken. Nine brokers have verified compliance emails for drafting
match-gated deletion letters and triaging broker replies inside the Web UI
Review modal. See [Broker Coverage Status](Broker-Coverage-Status) for the
live-verified state of all brokers, and
[Project Status & MVP](Project-Status-and-MVP) for what's actually done vs.
still needed.

## FlareSolverr (needed for `advancedbackgroundchecks`, optional fallback for `spokeo`)

`advancedbackgroundchecks` sits behind a passive Cloudflare JS challenge
(and `spokeo` can fall back to FlareSolverr if direct Playwright is
challenged). OptOutOS clears passive JS challenges via a self-hosted
[FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) instance:

```bash
git clone https://github.com/FlareSolverr/FlareSolverr.git
cd FlareSolverr
python -m venv venv
./venv/bin/pip install -r requirements.txt   # or venv\Scripts\pip on Windows
# See FlareSolverr's own README for Chrome/Chromium setup specifics.
python flaresolverr.py
```

Once it's serving on `http://localhost:8191`, set:

```bash
export FLARESOLVERR_URL=http://localhost:8191
```

before running `optoutos run` against `advancedbackgroundchecks` or
`spokeo`. `usphonebook`'s search uses a direct Playwright browser session
instead and doesn't need FlareSolverr.

## Running recurring checks

Once you've added yourself via `optoutos person add` (see
[Running a Test Search](Running-a-Test-Search)), you can run
`optoutos schedule-run --store <path>` to re-check every broker whose
re-check interval has elapsed (default ~100 days, dry-run by default). See
[`docs/SCHEDULING.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/SCHEDULING.md)
in the repo for cadence rationale and cron/Task Scheduler setup.
