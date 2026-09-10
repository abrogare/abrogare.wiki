# Getting Started

## Prerequisites

- Node.js 22.6+ (Rslint, the project's linter, needs native TypeScript
  config-file support — see [Contributing](Contributing))
- npm
- Git

## Clone and build

```bash
git clone https://github.com/OptOutOS/optoutos.git
cd optoutos
npm install
npm run build --workspace=@optoutos/core
npm run build --workspace=@optoutos/cli
```

## Verify it works

```bash
cd apps/cli
node dist/cli.js list-brokers
```

You should see a list of broker ids (e.g. `advancedbackgroundchecks`,
`spokeo`, `whitepages`, ...). If this works, you're ready to try a real
search — see [Running a Test Search](Running-a-Test-Search).

## A note on realistic expectations

**Three brokers** (`advancedbackgroundchecks`, `spokeo`, `usphonebook`) have
a real, working search implementation as of 2026-09-09. Every other broker
id will currently return `requires_manual_verification` — this is honest,
not broken. See [Broker Coverage Status](Broker-Coverage-Status) for the
live-verified state of all 12 target brokers, and
[Project Status & MVP](Project-Status-and-MVP) for what's actually done vs.
still needed. No broker has a working *removal* submission yet — every
opt-out path either has no confirmed match to act on, or correctly refuses
at an active CAPTCHA/reCAPTCHA/account-gate step.

## FlareSolverr (needed for two of the three working brokers)

`advancedbackgroundchecks` and `spokeo` sit behind a passive Cloudflare JS
challenge. OptOutOS never attempts to bypass CAPTCHAs itself, but this
particular challenge doesn't require human interaction — it's cleared via a
self-hosted [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr)
instance:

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
