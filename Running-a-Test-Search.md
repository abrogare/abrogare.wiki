# Running a Test Search

This walks through adding yourself to a local encrypted household store and
running a real, read-only (dry-run) search against a live broker — the same
steps used to verify OptOutOS during development.

**Nothing is submitted anywhere in dry-run mode.** Only a public search
request is made to the broker; the comparison against your stored profile
happens entirely on your own machine.

## 1. Set a passphrase

```bash
export OPTOUTOS_PASSPHRASE="pick a strong passphrase — not stored anywhere by this tool"
```

This encrypts your local household file. There is **no recovery** if you
lose it — that's deliberate (a recoverable passphrase is a weaker
passphrase). Back up the passphrase and the encrypted file separately.

## 2. Add yourself to a household

```bash
cd apps/cli

node dist/cli.js person add --store ./my-household.enc.json \
  --first <YourFirstName> --last <YourLastName> \
  --street "<your street>" --city "<your city>" --state <ST> --zip <zip>
```

## 3. Find your person id

```bash
node dist/cli.js person list --store ./my-household.enc.json
```

Copy the UUID printed next to your name.

## 4. Run a dry-run search

Only `advancedbackgroundchecks` has working search today (see
[Broker Coverage Status](Broker-Coverage-Status)), and it needs
[FlareSolverr](Getting-Started#flaresolverr-needed-for-the-one-working-broker)
running first:

```bash
export FLARESOLVERR_URL=http://localhost:8191

node dist/cli.js run --broker advancedbackgroundchecks \
  --person <yourPersonId> --store ./my-household.enc.json
```

## What you'll get back

A JSON result like:

```json
{
  "broker": "advancedbackgroundchecks",
  "status": "dry_run_match_found",
  "evidence": { "candidatesReturned": 20, "bestScore": 1, "threshold": 0.6 },
  "matchDetails": {
    "candidate": { "observedName": "...", "observedCity": "...", "..." },
    "score": 1,
    "matchedFields": ["name", "city", "state", "zip"]
  }
}
```

- `no_match_found` — the broker's search didn't return anything scoring
  above the confidence threshold. This is common and does NOT necessarily
  mean you aren't listed — it means nothing found cleared the bar for
  automated confirmation.
- `dry_run_match_found` — a real candidate was found and matched with real
  confidence, but nothing was submitted (no `--execute` flag).
- `requires_manual_verification` — either the broker's opt-out page hit an
  active CAPTCHA (this tool never bypasses those), or the broker has no
  automatable search at all yet.

## Actually submitting a removal (once you're confident)

Add `--execute`. The adapter itself may still refuse (e.g. active CAPTCHA on
the removal step) — that's correct, expected behavior, not a bug:

```bash
node dist/cli.js run --broker advancedbackgroundchecks \
  --person <yourPersonId> --store ./my-household.enc.json --execute
```

## Multiple people / relationships

```bash
node dist/cli.js person add --store ./my-household.enc.json --first Jane --last Smith
node dist/cli.js person link --store ./my-household.enc.json \
  --a <yourId> --b <janeId> --type spouse
```

Linked relatives can boost match confidence if a broker's listing shows a
relative's name that matches someone actually linked to you in your store —
see [Architecture & Design](Architecture-and-Design) for how that scoring
works.
