# Threat Model & Security

Full detail lives in
[`THREAT_MODEL.md`](https://github.com/abrogare/abrogare/blob/main/THREAT_MODEL.md)
and
[`SECURITY.md`](https://github.com/abrogare/abrogare/blob/main/SECURITY.md)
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
| Malicious/compromised npm dependency or CI action | Minimal dependency surface (including zero-dependency `node:net`/`node:tls` SMTP/IMAPS transports), 40-char SHA-pinned GitHub Actions (test-enforced), Dependabot with 7-day cooldown, Semgrep OSS, Gitleaks, Trivy v0.77.0 container scan, and CodeQL (when public) |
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

## Anti-bot / CAPTCHA policy (updated 2026-12-16, Spec 003)

**Bypass anti-bot challenges — including Cloudflare passive JS interstitials
and interactive Turnstile challenges — using a real-browser-based, locally-run
solver:**

1. **Built-in on-demand `patchright` solver (default ON, PR #76):** runs 100%
   locally inside Abrogare using the Chromium binary already installed for
   Playwright under an on-demand Linux `Xvfb` display, serialized through a
   single-slot mutex (`maxConcurrent = 1`) in an ephemeral zero-cookie browser
   context with strict HTTPS/non-private-IP SSRF validation, pre/post DNS
   rebinding checks, passive redirect guarding, and zero access to household
   vault data. Disable via `ABROGARE_BUILTIN_SOLVER=0` or **Settings →
   Anti-Bot Solvers**.
2. **Optional self-hosted external overrides:** local/LAN/Compose-internal
   `FLARESOLVERR_URL` (FlareSolverr / Byparr) or `TURNSTILE_SOLVER_URL`
   (EzSolver / Turnstile-Solver) take priority when configured, with automatic
   fallback to the built-in solver.

**Still a hard line, unchanged:** no third-party paid CAPTCHA-solving API
(2Captcha, CapSolver, Scrappey, etc.) — sending the challenge/traffic to an
external company reintroduces exactly the third-party-trust problem this
project exists to avoid. If no working local solver clears a given challenge
type, the adapter still fails closed to `requires_manual_verification` — never
guess, fabricate, or retry indefinitely.

**Email-based removal is now the last resort**, not the primary anti-bot
workaround — used only when no technical path (API, or form with/without
anti-bot solving) is viable at all. See
[Project Status & MVP](Project-Status-and-MVP) for current priority order.

## Data handling

- Secrets (store passphrase, Bitwarden token) are read from environment
  variables only — never accepted as CLI flags, since flag values persist
  in shell history and are visible to other processes.
- Encryption by default: PII at rest is always encrypted (`AES-256-GCM` with explicit 16-byte `authTagLength` + memory-hard `scrypt` `N=131072` for the local file store; Bitwarden Secrets Manager for BWS mode), and optional SMTP/IMAPS App Passwords live strictly inside the encrypted vault and are masked out of every API response. Operational history, observed listings, email ledgers, and durable jobs live in a zero-dependency local `node:sqlite` WAL database (`packages/core/src/engine-db/`, Spec 022) with row-level `AES-256-GCM` + row-bound AAD, 128-bit keyed HMAC-SHA256 digests, DISA DB SRG PRAGMA hardening (`secure_delete=ON`, `temp_store=MEMORY`, `trusted_schema=OFF`, `0600` file/WAL/SHM permissions), and verified zero plaintext PII on disk. The local/container Web UI serves HTTPS (`TLSv1.2+`) by default with persisted ECDSA P-256 self-signed certificates or bring-your-own Let's Encrypt / CA PEMs; optional SMTP (`465` TLS / `587` mandatory `STARTTLS`) and read-only IMAPS (`993`, `EXAMINE` + `BODY.PEEK`) fail closed on cleartext downgrade.
- SSRF, pagination, and redirect hardening (Spec 023): multi-page broker search pagination enforces strict same-origin HTTPS links, cycle detection, and hard page/candidate bounds (5 default / 10 max pages, 500 candidates); automated confirmation-link verification enforces HTTPS, rejects embedded credentials, private/loopback/IP hosts, and multi-level ccTLD public-suffix spoofing (e.g., `ac.uk`), and installs a Playwright `page.route("**/*")` pre-navigation guard that aborts untrusted redirect hops before any request leaves to an internal or attacker host. Outbound engine mutations enforce server-side `awaiting_approval` gating by default and 20 KiB pre-parse `413` body limits.
- Hardened session, compliance, and container defaults: `HttpOnly; SameSite=Strict; Secure` session cookies, 15-minute inactivity auto-lock (`ABROGARE_SESSION_IDLE_MINUTES`), strict CSP/clickjacking/Origin guards, CIS Docker Benchmark & DISA ASD STIG controls (`cap_drop: [ALL]`, `read_only: true`, `pids_limit`, `mem_limit`, `no-new-privileges:true`) — see [`docs/SECURITY_BENCHMARKS.md`](https://github.com/abrogare/abrogare/blob/main/docs/SECURITY_BENCHMARKS.md) and [`docs/PRIVACY_COMPLIANCE.md`](https://github.com/abrogare/abrogare/blob/main/docs/PRIVACY_COMPLIANCE.md).
- No telemetry, no phone-home, no analytics anywhere in the reference build.
