# Broker Coverage Status

Full detail, including per-broker verification notes, lives in
[`docs/BROKER_STATUS.md`](https://github.com/abrogare/abrogare/blob/main/docs/BROKER_STATUS.md)
in the repo (kept current there — this page summarizes the state as of
2026-12-17, through PR #106 / Specs 013–016: **796 built-in brokers** = **47 Tier A people-search adapters** + **749 official CA/TX/OR multi-state Tier B registry entries**).

| Broker | Search | Removal / Web Opt-Out | Verified Compliance Email | Notes |
|---|---|---|---|---|
| Spokeo | ✅ Live direct search (Playwright + state/city URL routing, built-in solver / FlareSolverr fallback) | ❌ Manual email confirmation + listing URL (`manual_email`) | `privacy@spokeo.com` (Spokeo, Inc.) | Live-verified (30 candidates returned, `profileUrl` parsed) |
| Intelius | ✅ Live direct search (Playwright on `/people-search/{first}-{last}/{st}/`; clean HTTP 404 empty-page handling, PR #74) | ❌ Login-gated PeopleConnect suppression SPA (`manual_account`) | `privacy@intelius.com` (Intelius, LLC) | Live-verified (20 candidates returned); `family:peopleconnect` shared throttling + Suppression Center callout |
| USPhonebook | ✅ Live direct search (direct Playwright URL routing with state-only fallback) | ❌ Real reCAPTCHA on opt-out (`manual_captcha`) | `privacy@mtalley.zendesk.com` (Mississippi Tornado Alley, LLC) | Live-verified (10 candidates returned, `"Lives in:"` address parser fixed) |
| BeenVerified | ✅ Live direct search (Playwright on 38-state `/people/<first>-<last>/<st>/` directory + built-in solver fallback on 403; 13 omitted states attempt `/svc/optout/search/` via built-in or external solver) | ❌ Turnstile / Cloudflare Managed Challenge gated `/svc/optout/search/` (`manual_captcha`) | `privacy@beenverified.com` (BeenVerified, LLC) | Live-verified (30 candidates via built-in solver with zero external sidecars; HTTP 404 → 0 candidates; HTTP 429 → `WAF_RATE_LIMITED`) |
| That's Them | ✅ Live search out of the box (Playwright on `/name/<First>-<Last>/<City>-<ST>` + built-in `patchright` solver fallback; 2026 Tailwind DOM parser updated in PR #76) | ❌ Manual/Turnstile opt-out (`manual_captcha`) | `privacy@spokeo.com` (Spokeo, Inc.) | Live-verified clearing Sentinel Turnstile via built-in solver (3 parsed candidates in `7.67s`, zero external sidecars) |
| PeopleFinders | ✅ Live direct search (Playwright on `/people/{first}-{last}/{st}/{city}` with state-only fallback) | ❌ Manual suppression portal `/do-not-sell` (`manual_captcha`) | `customercare@peoplefinders.com` (PeopleFinders, LLC) | Added in Round 21 (PR #71); live-verified (10/10 cards with ages, cities, relatives, prior addresses, and aliases); also powers `privateeye.com` |
| SearchPeopleFREE | ✅ Live direct search (Playwright on `/find/{first}-{last}/{st}/{city}` with state-only + built-in solver fallback; benefits from VPN bypass) | ❌ Manual opt-out portal `/opt-out` (`manual_captcha`) | `support@searchpeoplefree.com` (SearchPeopleFREE) | Added in Round 21 (PR #71); live-verified (10/10 full cards); falls back to built-in solver on Cloudflare challenges |
| TruthFinder | ✅ Live direct search (Playwright on `/people-search/{first}-{last}/{st}/`) | ❌ Login-gated PeopleConnect suppression SPA (`manual_account`) | `privacy@truthfinder.com` (TruthFinder, LLC) | Added in Round 21 (PR #71); live-verified (20/20 cards, clean HTTP 404 on empty); shares `family:peopleconnect` throttling with Intelius and Instant Checkmate |
| Instant Checkmate | ✅ Live direct search (Playwright on `/people/{first}-{last}/{st}/`) | ❌ Login-gated PeopleConnect suppression SPA (`manual_account`) | `privacy@instantcheckmate.com` (Instant Checkmate, LLC) | Added in Round 21 (PR #71); live-verified (20/20 cards, clean HTTP 404 on empty); shares `family:peopleconnect` throttling with Intelius and TruthFinder |
| Advanced Background Checks | ✅ Live search out of the box via built-in `patchright` solver (or optional `FLARESOLVERR_URL`) | ❌ reCAPTCHA on opt-out (`manual_captcha`) | `privacy@mtalley.zendesk.com` (Mississippi Tornado Alley, LLC) | Live-verified clearing Cloudflare 403 via built-in solver (19 parsed candidates in `8.90s`, zero external sidecars); fails closed if solver disabled |
| CheckPeople | ❌ Manual only (free tier carries no match signal; VPN ASN Error 1005 detected, `blocked_manual`) | ❌ Paywalled checkout funnel (`https://checkpeople.com/opt-out`) | `support@checkpeople.com` (CheckPeople, LLC) | Fails closed with 0 PII sent; detects Cloudflare Error 1005 ASN blocks |
| InfoTracer | 🟡 Solver-wired (`#optoutform` on `members.infotracer.com/removeMyData/` via built-in or external Turnstile solver; `blocked_manual` if disabled) | ❌ Turnstile opt-out (`/do-not-sell-share-my-personal-information/`) | `privacy@infotracer.com` (InfoPay, Inc.) | Detects HTTP 403 `"Too many requests!!"` (`WAF_RATE_LIMITED`), AWS WAF, and `UNVERIFIED_RESULT_DOM`; invokes `onRmdTurnstileOk` callback via `solveTurnstileOnPage()` |
| PublicDataUSA | ❌ Manual only (DNS SERVFAIL, `blocked_manual`) | — | *None (undefined)* | Domain unreachable independent of network filtering |
| Whitepages | ❌ Manual only (Cloudflare 403 IP/VPN block, `blocked_manual`) | ❌ Same (`/suppression-requests`) | `privacyrequest@whitepages.com` (Whitepages, Inc.) | Fails closed with 0 PII sent; updated compliance address & URL in Round 18 |
| ClustrMaps | ❌ Offline / DNS-sinkholed (`blocked_manual`, `optOutCapability: unavailable`) | ❌ Offline | *None (undefined)* | Registered in Round 18 as fail-closed offline stub; authoritative `srv53.org` resolves `clustrmaps.com` to `127.0.0.1` |
| Radaris | ❌ No longer operating (`blocked_manual`, `optOutCapability: unavailable`) | ❌ Discontinued | *None (undefined)* | `radaris.com` was transferred by NJ Superior Court default judgment on 2026-08-27 (*Atlas Data Privacy Corp v. Radaris.com*, Daniel's Law); adapter fails closed without navigating |

## Summary (Updated 2026-12-17, PR #104 / Spec 014 + PR #103 / Spec 013)

- **796 built-in brokers total:** **47 Tier A US people-search adapters** (the 16 hand-crafted adapters detailed above plus **31 Zod-validated declarative adapters** added in Spec 014 / PR #104) + **749 official Tier B multi-state statutory registry entries** cleanly fused from California CPPA (`625`), Texas SOS Ch. 510 (`433`), and Oregon DFR (`399`) + VT 2027 hook.
- **21 of 47 Tier A adapters** support live search **out of the box** via Playwright + the built-in on-demand `patchright` solver (`addresses`, `advancedbackgroundchecks`, `allpeople`, `anywho`, `beenverified`, `cyberbackgroundchecks`, `freepeopledirectory`, `instantcheckmate`, `intelius`, `mylife`, `peoplefinders`, `searchpeoplefree`, `smartbackgroundchecks`, `spokeo`, `thatsthem`, `truthfinder`, `usapeoplesearch`, `usphonebook`, `ussearch`, `veripages`, and `zabasearch`) — no external FlareSolverr, Byparr, or Turnstile sidecars required (`FLARESOLVERR_URL` / `TURNSTILE_SOLVER_URL` / `ABROGARE_RECAPTCHA_SOLVER_URL` remain optional FOSS overrides).
- **41 of 47 Tier A adapters** and **574 of 749 Tier B entries** have verified public role-based compliance emails for match-gated legal deletion letters and local reply triage (zero personal employee emails stored in git).
- **26 remaining Tier A adapters** (manual/CAPTCHA/account-gated or offline/transferred like `clustrmaps` and `radaris`) honestly report `requires_manual_verification` with **0 PII sent**.
- **0 of 47** brokers have completed a real verified removal submission end to end on live household data yet (issue #8).
- **Scope policy (2026-09-10, issue #11, closed):** no broker is ever
  dropped permanently for having an unusual shape (account-gating,
  email-only confirmation, etc.) — those brokers are deprioritized by
  effort, not excluded from the roadmap.
- **Built-in real-browser solver (2026-12-16, Spec 003 / PR #76):** an on-demand,
  locally-run `patchright` solver is enabled by default inside Abrogare
  (reusing the container's Chromium under on-demand `Xvfb`), replacing
  separate FlareSolverr/Byparr and Turnstile sidecars for non-technical users.
  Remaining blocked brokers are IP/ASN-banned, account-gated, or behind real
  reCAPTCHA rather than solvable Turnstile challenges.
- **Opt-in, off-by-default paywall-bypass policy exists** (a payment
  paywall is treated as a different category from anti-bot — it's the
  broker's product, not an indiscriminate filter) — the mechanism is
  built but no adapter currently implements a genuine free bypass.

Every result above was actually observed against the live site, not assumed
— see `docs/BROKER_STATUS.md` for the verification method per broker.
