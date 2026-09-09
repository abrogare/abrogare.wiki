# Threat Model & Security

Full detail lives in
[`THREAT_MODEL.md`](https://github.com/OptOutOS/optoutos/blob/main/THREAT_MODEL.md)
and
[`SECURITY.md`](https://github.com/OptOutOS/optoutos/blob/main/SECURITY.md)
in the repo — this page summarizes.

## Reporting a vulnerability

Use GitHub's private vulnerability reporting (Security tab → "Report a
vulnerability") on the repo. Do not open a public issue for security reports.

## What this tool protects against

| Adversary | Mitigation |
|---|---|
| Curious/malicious local user on a shared machine | PII sourced from a password manager at runtime by default, not left in plaintext files; evidence logs exclude raw PII |
| Cloud provider, in opt-in self-hosted cloud mode | Per-deployment KMS key, envelope encryption, no shared cross-tenant infrastructure |
| Network attacker (MITM) | HTTPS/TLS only; adapters reject non-TLS endpoints |
| Malicious/compromised npm dependency | Minimal dependency surface, Dependabot + CodeQL scanning, dependency review in CI |
| Project maintainers themselves | Public source, no telemetry (nothing to exfiltrate silently), review requirement on core engine changes |

## What this tool explicitly does NOT try to solve

- **Anonymity** — by design, this tool must identify you accurately enough
  for brokers to find and remove your records. It is not an anonymity tool.
- **Permanent removal** — brokers routinely re-list people every 30–90 days
  from fresh source data. Re-running periodically helps; nothing guarantees
  permanence.
- **A compromised or malicious broker** — once PII is submitted to a
  broker's opt-out form, its handling is outside this tool's control.
- **Legal enforcement** — this automates *submission*, not legal follow-up
  if a broker ignores a request.

## Accepted risk: Terms of Service

Automating interaction with a broker's site — even solely to submit a
legitimate opt-out request — likely violates that broker's Terms of Service
in the general case. This is a deliberate, accepted tradeoff: manual-only
submission doesn't scale to 12+ brokers on a recurring basis, and every
automated interaction here exists exclusively for the user's own opt-out,
never for scraping broker data. Flagged explicitly so it's visible to
contributors and self-hosters, not left implicit.

## Anti-bot policy (hard line, not a tradeoff)

**This project never attempts to bypass an active CAPTCHA, Turnstile, or
reCAPTCHA challenge.** When one is detected, the adapter fails closed to
`requires_manual_verification` — a human must complete that step, or that
broker is simply not automatable for now. See
[Broker Coverage Status](Broker-Coverage-Status) for how many brokers this
currently affects (7 of 12).

## Data handling

- Secrets (store passphrase, Bitwarden token) are read from environment
  variables only — never accepted as CLI flags, since flag values persist
  in shell history and are visible to other processes.
- PII at rest is always encrypted (AES-256-GCM for the local file store;
  delegated to Bitwarden Secrets Manager for the BWS-backed store).
- No telemetry, no phone-home, no analytics anywhere in the reference build.
