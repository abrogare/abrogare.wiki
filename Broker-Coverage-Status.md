# Broker Coverage Status

Full detail, including per-broker verification notes, lives in
[`docs/BROKER_STATUS.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/BROKER_STATUS.md)
in the repo (kept current there — this page summarizes the state as of
2026-12-11, through Round 14).

| Broker | Search | Removal | Notes |
|---|---|---|---|
| Spokeo | ✅ Live direct search (Playwright + state/city URL routing, FlareSolverr fallback) | ❌ Manual email confirmation + listing URL (`optOutCapability: manual_email`) | Live-verified 2026-12-11 (30 candidates returned, `profileUrl` parsed for easy copy into opt-out form) |
| Intelius | ✅ Live direct search (Playwright on `/people-search/{first}-{last}/{st}/`) | ❌ Login-gated PeopleConnect suppression SPA (`optOutCapability: manual_account`) | Live-verified 2026-12-11 (20 candidates returned, fixture-backed HTML parser); no anonymous opt-out path exists |
| USPhonebook | ✅ Live direct search (direct Playwright URL routing `/{first}-{last}/{st}/{city}` with state-only fallback) | ❌ Real reCAPTCHA on opt-out (`optOutCapability: manual_captcha`) | Live-verified 2026-12-11 (10 candidates returned, `"Lives in:"` address parser fixed) |
| Advanced Background Checks | 🟡 Needs local FlareSolverr (`FLARESOLVERR_URL`) | ❌ reCAPTCHA on opt-out (`optOutCapability: manual_captcha`) | Cloudflare 403 without FlareSolverr; throws `SearchBlockedError` → `requires_manual_verification` instead of silent `[]` |
| That's Them | ❌ Manual only (Cloudflare/CloudFront 403, `blocked_manual`) | ❌ Same | Fails closed with 0 PII sent; Turnstile-solver helper remains wired for when challenge is served |
| BeenVerified | ❌ Manual only (login/hCaptcha/Turnstile gate, `blocked_manual`) | ❌ Same | Account-gated; fails closed with 0 PII sent (deprioritized per issue #11, not excluded) |
| CheckPeople | ❌ Manual only (free tier carries no match signal, `blocked_manual`) | ❌ Paywalled checkout funnel | Fails closed with 0 PII sent instead of false `no_match_found` |
| InfoTracer | ❌ Manual only (anti-bot / affiliate redirect, `blocked_manual`) | ❌ Same | Fails closed with 0 PII sent |
| PublicDataUSA | ❌ Manual only (DNS SERVFAIL, `blocked_manual`) | — | Domain unreachable independent of network filtering |
| Radaris | ❌ Manual only (Cloudflare JS challenge + email confirmation, `blocked_manual`) | ❌ Manual only | Fails closed with 0 PII sent |
| Whitepages | ❌ Manual only (Cloudflare 403 IP block, `blocked_manual`) | ❌ Same | Fails closed with 0 PII sent |
| ClustrMaps | Not testable | Not testable | Serves registrar parking page / resets TLS |

## Summary

- **3 of 11 registered brokers** support live direct search via headless Chromium without FlareSolverr (`spokeo`, `intelius`, `usphonebook`).
- **1 broker** (`advancedbackgroundchecks`) supports live search when local `FLARESOLVERR_URL` is configured.
- **7 brokers** honestly report `requires_manual_verification` with **0 PII sent** instead of returning silent `[]` / false `no_match_found`.
- **0 of 11** brokers have completed a real automated removal submission (issue
  #8) — every path either requires CAPTCHA, email confirmation, or account login.
- **Scope policy (2026-09-10, issue #11, closed):** no broker is ever
  dropped permanently for having an unusual shape (account-gating,
  email-only confirmation, etc.) — those brokers are deprioritized by
  effort, not excluded from the roadmap.
- A real-browser, locally-run Turnstile/CAPTCHA solver (EzSolver-compatible)
  is built and live-verified — but a live re-survey found most of the
  remaining blocked brokers are actually IP-banned, account-gated, or
  behind real reCAPTCHA (not simply Turnstile-gated), so the solver alone
  won't unlock most of them.
- **Opt-in, off-by-default paywall-bypass policy exists** (a payment
  paywall is treated as a different category from anti-bot — it's the
  broker's product, not an indiscriminate filter) — the mechanism is
  built but no adapter currently implements a genuine free bypass.

Every result above was actually observed against the live site, not assumed
— see `docs/BROKER_STATUS.md` for the verification method per broker.
