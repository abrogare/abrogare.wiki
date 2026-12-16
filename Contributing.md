# Contributing

Full detail lives in
[`CONTRIBUTING.md`](https://github.com/OptOutOS/optoutos/blob/main/CONTRIBUTING.md)
in the repo — this page summarizes.

## Required workflow: Risk-Tiered AI SDLC, Spec-First SDD, and Strict TDD

See [`docs/AI_SDLC.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/AI_SDLC.md)
and [`specs/README.md`](https://github.com/OptOutOS/optoutos/blob/main/specs/README.md)
for the full playbook. Pick the lane before coding:

- **Lane 0 — Spike / Discovery:** Bounded read-only probes for unknown broker
  behavior or exploratory UX; record facts and discard spike code before
  writing a spec.
- **Lane 1 — Lite (TDD-only):** Obvious 1–2 file fixes, copy updates, or
  chores outside safety, privacy, and security boundaries.
- **Lane 2 — Full Spec-First SDD:** Required for multi-workspace changes, 3+
  production files with new behavior, safety/privacy/security boundaries, new
  persisted schema fields, or new broker/transport integrations. Write a
  ~1-page EARS spec (`specs/<NNN>-<short-slug>.md`), implement via TDD citing
  each `AC-N`, run a fresh-context adversarial review, and archive the spec to
  `specs/archive/` before merging.

All new code (features, bug fixes, and adapter changes) must follow strict TDD:

1. **RED** — write a test for the new behavior first. Run it. Watch it fail
   for the right reason.
2. **GREEN** — write the minimal code to make it pass.
3. **REFACTOR** — clean up with tests staying green throughout.

**No production code without a failing test first.** This applies
especially to `packages/core/src/brokers/engine.ts` and `matching.ts` — the
privacy-minimization gate is the single most safety-critical part of this
project. A weakened confidence threshold or a bypassed search-before-optout
check is a privacy regression, not just a bug.

## Git workflow (GitHub Flow)

Never commit or push directly to `main`. Create a short-lived `<type>/<short-slug>` branch from an up-to-date `main`, use Conventional Commits, complete the PR Evidence Packet in `.github/pull_request_template.md`, open a Pull Request, and squash-merge only after all CI checks are green. Running `npm install` activates the tracked `.githooks/pre-push` guard automatically.

## Before opening a PR

```bash
npm install         # from repo root (installs deps and activates .githooks)
npm run verify      # build, Rslint (69 rules), tsc --noEmit, all 583 tests
                    # (including hygiene, layering, and spec harnesses), and
                    # node --check apps/web/public/app.js
```

CI runs the same checks (plus `npm audit`, Gitleaks, Semgrep, Trivy, and the
hardened Docker HTTPS smoke test) on every push and PR.

## Adding a new broker adapter

1. **Inspect the real live site first** — never guess selectors or
   fabricate result structure. Use a real browser session to confirm form
   fields / result markup before writing any code.
2. If the broker's search or opt-out route is protected by a passive
   Cloudflare JS challenge (not a CAPTCHA), consider the FlareSolverr +
   direct-HTML-parsing pattern (see
   [Architecture & Design](Architecture-and-Design)) rather than fighting
   Playwright re-navigation.
3. If you hit an active CAPTCHA/Turnstile/reCAPTCHA, attempt to bypass it
   using a real-browser, locally-run solver (e.g. a self-hosted EzSolver or
   Theyka/Turnstile-Solver instance) if one is available and working
   (revised 2026-09-09 — see [Threat Model & Security](Threat-Model-and-Security)).
   Never use a third-party paid CAPTCHA-solving API. If no working solver
   exists for that challenge type, fail closed to
   `requires_manual_verification`.
4. Write the adapter's `search()`/`optOut()` against a real saved HTML
   fixture from the live site, TDD-first.
5. Update `docs/BROKER_STATUS.md` honestly — a broker that doesn't work is
   documented as such, not silently omitted or claimed to work.

## Security-sensitive changes

Changes to `packages/core/src/brokers/engine.ts`, `matching.ts`, or the
`people/` encryption/storage modules should get real scrutiny — these are
the privacy-critical gate and the PII-at-rest boundary respectively.

## License

AGPL-3.0 — contributions are accepted under the same license.
