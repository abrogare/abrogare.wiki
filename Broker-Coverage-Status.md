# Broker Coverage Status

Full detail, including per-broker verification notes, lives in
[`docs/BROKER_STATUS.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/BROKER_STATUS.md)
in the repo (kept current there — this page summarizes the state as of
2026-12-14, through Round 15).

| Broker | Search | Removal / Web Opt-Out | Verified Compliance Email (Round 15) | Notes |
|---|---|---|---|---|
| Spokeo | ✅ Live direct search (Playwright + state/city URL routing, FlareSolverr fallback) | ❌ Manual email confirmation + listing URL (`manual_email`) | `privacy@spokeo.com` (Spokeo, Inc.) | Live-verified (30 candidates returned, `profileUrl` parsed) |
| Intelius | ✅ Live direct search (Playwright on `/people-search/{first}-{last}/{st}/`) | ❌ Login-gated PeopleConnect suppression SPA (`manual_account`) | `privacy@intelius.com` (Intelius, LLC) | Live-verified (20 candidates returned); PeopleConnect Suppression Center callout shown in Review modal |
| USPhonebook | ✅ Live direct search (direct Playwright URL routing with state-only fallback) | ❌ Real reCAPTCHA on opt-out (`manual_captcha`) | `privacy@mtalley.zendesk.com` (Mississippi Tornado Alley, LLC) | Live-verified (10 candidates returned, `"Lives in:"` address parser fixed) |
| Advanced Background Checks | 🟡 Needs local FlareSolverr (`FLARESOLVERR_URL`) | ❌ reCAPTCHA on opt-out (`manual_captcha`) | `privacy@mtalley.zendesk.com` (Mississippi Tornado Alley, LLC) | Cloudflare 403 without FlareSolverr; fails closed with `requires_manual_verification` |
| That's Them | ❌ Manual only (Cloudflare/CloudFront 403, `blocked_manual`) | ❌ Same | `privacy@spokeo.com` (Spokeo, Inc.) | Fails closed with 0 PII sent; Turnstile-solver helper remains wired |
| BeenVerified | ❌ Manual only (login/hCaptcha/Turnstile gate, `blocked_manual`) | ❌ Same | `privacy@beenverified.com` (BeenVerified, LLC) | Account-gated; fails closed with 0 PII sent (deprioritized per issue #11, not excluded) |
| CheckPeople | ❌ Manual only (free tier carries no match signal, `blocked_manual`) | ❌ Paywalled checkout funnel | `support@checkpeople.com` (CheckPeople, LLC) | Fails closed with 0 PII sent instead of false `no_match_found` |
| InfoTracer | ❌ Manual only (anti-bot / affiliate redirect, `blocked_manual`) | ❌ Same | `privacy@infotracer.com` (InfoPay, Inc.) | Fails closed with 0 PII sent |
| PublicDataUSA | ❌ Manual only (DNS SERVFAIL, `blocked_manual`) | — | *None (undefined)* | Domain unreachable independent of network filtering |
| Radaris | ❌ No longer operating (`blocked_manual`, `optOutCapability: unavailable`) | ❌ Discontinued | *None (undefined)* | `radaris.com` was transferred by NJ Superior Court default judgment on 2026-08-27 (*Atlas Data Privacy Corp v. Radaris.com*, Daniel's Law); adapter fails closed without navigating |
| Whitepages | ❌ Manual only (Cloudflare 403 IP block, `blocked_manual`) | ❌ Same | `support@whitepages.com` (Whitepages, Inc.) | Fails closed with 0 PII sent |
| ClustrMaps | Not testable | Not testable | — | Serves registrar parking page / resets TLS |

## Summary

- **3 of 11 registered brokers** support live direct search via headless Chromium without FlareSolverr (`spokeo`, `intelius`, `usphonebook`).
- **1 broker** (`advancedbackgroundchecks`) supports live search when local `FLARESOLVERR_URL` is configured.
- **9 of 11 registered brokers** have live-verified compliance email contacts for match-gated legal deletion letters and local reply triage in the Web UI Review modal (PublicDataUSA and Radaris are intentionally `undefined`).
- **7 brokers** honestly report `requires_manual_verification` with **0 PII sent** instead of returning silent `[]` / false `no_match_found` (Radaris.com is no longer operating as a live people-search broker).
- **0 of 11** brokers have completed a real verified removal submission end to end yet (issue
  #8).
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
