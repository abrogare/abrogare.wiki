# Broker Coverage Status

Full detail, including per-broker verification notes, lives in
[`docs/BROKER_STATUS.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/BROKER_STATUS.md)
in the repo (kept current there — this page summarizes the state as of
2026-12-15, through Round 21 / PR #71).

| Broker | Search | Removal / Web Opt-Out | Verified Compliance Email | Notes |
|---|---|---|---|---|
| Spokeo | ✅ Live direct search (Playwright + state/city URL routing, FlareSolverr fallback) | ❌ Manual email confirmation + listing URL (`manual_email`) | `privacy@spokeo.com` (Spokeo, Inc.) | Live-verified (30 candidates returned, `profileUrl` parsed) |
| Intelius | ✅ Live direct search (Playwright on `/people-search/{first}-{last}/{st}/`) | ❌ Login-gated PeopleConnect suppression SPA (`manual_account`) | `privacy@intelius.com` (Intelius, LLC) | Live-verified (20 candidates returned); `family:peopleconnect` shared throttling + Suppression Center callout |
| USPhonebook | ✅ Live direct search (direct Playwright URL routing with state-only fallback) | ❌ Real reCAPTCHA on opt-out (`manual_captcha`) | `privacy@mtalley.zendesk.com` (Mississippi Tornado Alley, LLC) | Live-verified (10 candidates returned, `"Lives in:"` address parser fixed) |
| BeenVerified | ✅ Live direct search (Playwright on 38-state `/people/<first>-<last>/<st>/` directory with FlareSolverr fallback on 403; 13 omitted states attempt `/svc/optout/search/` when solver configured) | ❌ Turnstile / Cloudflare Managed Challenge gated `/svc/optout/search/` (`manual_captcha`) | `privacy@beenverified.com` (BeenVerified, LLC) | Live-verified (30 candidates on AK; HTTP 404 → 0 candidates; 13 omitted states fail closed with `STATE_NOT_IN_PUBLIC_DIRECTORY` when no solver is set, or `CLOUDFLARE_CHALLENGE` / `UNVERIFIED_RESULT_DOM` if challenged) |
| That's Them | ✅ Live direct search (Playwright on `/name/<First>-<Last>/<City>-<ST>` + local Turnstile solver fallback) | ❌ Manual/Turnstile opt-out (`manual_captcha`) | `privacy@spokeo.com` (Spokeo, Inc.) | CloudFront 403 lifted in Round 18; now reaches live Turnstile challenge and fails closed cleanly without solver |
| PeopleFinders | ✅ Live direct search (Playwright on `/people/{first}-{last}/{st}/{city}` with state-only fallback) | ❌ Manual suppression portal `/do-not-sell` (`manual_captcha`) | `customercare@peoplefinders.com` (PeopleFinders, LLC) | Added in Round 21 (PR #71); live-verified (10/10 cards with ages, cities, relatives, prior addresses, and aliases); also powers `privateeye.com` |
| SearchPeopleFREE | ✅ Live direct search (Playwright on `/find/{first}-{last}/{st}/{city}` with state-only + FlareSolverr fallback; benefits from VPN bypass) | ❌ Manual opt-out portal `/opt-out` (`manual_captcha`) | `support@searchpeoplefree.com` (SearchPeopleFREE) | Added in Round 21 (PR #71); live-verified (10/10 full cards); fails closed on Cloudflare Turnstile when no local solver is configured |
| TruthFinder | ✅ Live direct search (Playwright on `/people-search/{first}-{last}/{st}/`) | ❌ Login-gated PeopleConnect suppression SPA (`manual_account`) | `privacy@truthfinder.com` (TruthFinder, LLC) | Added in Round 21 (PR #71); live-verified (20/20 cards, clean HTTP 404 on empty); shares `family:peopleconnect` throttling with Intelius and Instant Checkmate |
| Instant Checkmate | ✅ Live direct search (Playwright on `/people/{first}-{last}/{st}/`) | ❌ Login-gated PeopleConnect suppression SPA (`manual_account`) | `privacy@instantcheckmate.com` (Instant Checkmate, LLC) | Added in Round 21 (PR #71); live-verified (20/20 cards, clean HTTP 404 on empty); shares `family:peopleconnect` throttling with Intelius and TruthFinder |
| Advanced Background Checks | 🟡 Needs local FlareSolverr (`FLARESOLVERR_URL`) | ❌ reCAPTCHA on opt-out (`manual_captcha`) | `privacy@mtalley.zendesk.com` (Mississippi Tornado Alley, LLC) | Cloudflare 403 without FlareSolverr; fails closed with `requires_manual_verification` |
| CheckPeople | ❌ Manual only (free tier carries no match signal; VPN ASN Error 1005 detected, `blocked_manual`) | ❌ Paywalled checkout funnel (`https://checkpeople.com/opt-out`) | `support@checkpeople.com` (CheckPeople, LLC) | Fails closed with 0 PII sent; detects Cloudflare Error 1005 ASN blocks |
| InfoTracer | 🟡 Solver-wired (`#optoutform` on `members.infotracer.com/removeMyData/` when `TURNSTILE_SOLVER_URL` is set; `blocked_manual` by default) | ❌ Turnstile opt-out (`/do-not-sell-share-my-personal-information/`) | `privacy@infotracer.com` (InfoPay, Inc.) | Fails closed with 0 PII sent without solver; detects HTTP 403 `"Too many requests!!"` (`WAF_RATE_LIMITED`), AWS WAF, and `UNVERIFIED_RESULT_DOM`; invokes `onRmdTurnstileOk` callback via `solveTurnstileOnPage()` |
| PublicDataUSA | ❌ Manual only (DNS SERVFAIL, `blocked_manual`) | — | *None (undefined)* | Domain unreachable independent of network filtering |
| Whitepages | ❌ Manual only (Cloudflare 403 IP/VPN block, `blocked_manual`) | ❌ Same (`/suppression-requests`) | `privacyrequest@whitepages.com` (Whitepages, Inc.) | Fails closed with 0 PII sent; updated compliance address & URL in Round 18 |
| ClustrMaps | ❌ Offline / DNS-sinkholed (`blocked_manual`, `optOutCapability: unavailable`) | ❌ Offline | *None (undefined)* | Registered in Round 18 as fail-closed offline stub; authoritative `srv53.org` resolves `clustrmaps.com` to `127.0.0.1` |
| Radaris | ❌ No longer operating (`blocked_manual`, `optOutCapability: unavailable`) | ❌ Discontinued | *None (undefined)* | `radaris.com` was transferred by NJ Superior Court default judgment on 2026-08-27 (*Atlas Data Privacy Corp v. Radaris.com*, Daniel's Law); adapter fails closed without navigating |

## Summary

- **9 of 16 registered brokers** support live direct search via headless Chromium without FlareSolverr (`beenverified`, `instantcheckmate`, `intelius`, `peoplefinders`, `searchpeoplefree`, `spokeo`, `thatsthem`, `truthfinder`, and `usphonebook`).
- **1 broker** (`advancedbackgroundchecks`) supports live search when local `FLARESOLVERR_URL` is configured (**10/16 total live-searchable**).
- **13 of 16 registered brokers** have live-verified compliance email contacts for match-gated legal deletion letters and local reply triage in the Web UI Review modal (`clustrmaps`, `publicdatausa`, and `radaris` are intentionally `undefined`).
- **4 active manual-only brokers** (`checkpeople`, `infotracer`, `publicdatausa`, and `whitepages`) and **2 offline/transferred brokers** (`clustrmaps` and `radaris`) honestly report `requires_manual_verification` with **0 PII sent**.
- **0 of 16** brokers have completed a real verified removal submission end to end yet (issue #8).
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
