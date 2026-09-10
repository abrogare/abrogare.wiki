# Broker Coverage Status

Full detail, including per-broker verification notes, lives in
[`docs/BROKER_STATUS.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/BROKER_STATUS.md)
in the repo (kept current there — this page summarizes the state as of
2026-09-10, through Round 13).

| Broker | Search | Removal | Notes |
|---|---|---|---|
| Advanced Background Checks | ✅ Working (FlareSolverr + cheerio) | ❌ reCAPTCHA on opt-out, fails closed | First broker with real, live-verified search |
| Spokeo | ✅ Working (FlareSolverr + cheerio) | ❌ Requires a per-listing broker URL `PiiProfile` can't supply, AND (Round 13, 2026-09-10) the entire `spokeo.com` domain now returns a domain-wide AWS-ELB 403 via plain curl — worse than the Round 8 finding, where only `/optout` was blocked and search still worked | Held pending a different network/IP (issue #7) |
| That's Them | ❌ Currently a flat CloudFront 403 (site-side, not our block) | ❌ Same | Turnstile-solver integration is built and live-verified against a real solver, but the live site currently blocks before the challenge is even served — re-check periodically |
| BeenVerified | ❌ Redirects to a login page before any opt-out form | ❌ Same | Account-gated, not just anti-bot. Per the 2026-09-10 scope policy (issue #11, closed), this is **deprioritized by effort, not permanently excluded** — no broker is dropped for having an unusual shape |
| CheckPeople | ✅ Reachable, no anti-bot block (corrected 2026-09-10, Round 11 — superseding the earlier "Cloudflare 403 IP-level" finding) | ❌ Free tier exposes no honest match/no-match signal short of a paid checkout; `search()` intentionally fails closed rather than guess | A real detector was implemented, then found unsound by testing against both a synthetic identity and a real common name (John Smith) — the `/results` page is structurally identical either way. Reverted to an honest fail-closed `[]`, documented in `docs/BROKER_STATUS.md` Round 11 |
| InfoTracer | ❌ Interactive "are you human?" gate | ❌ Same | Fails closed |
| Intelius | ❌ Login-gated SPA | ❌ Same | No anonymous opt-out path exists; won't create accounts — deprioritized (issue #11 policy), not excluded |
| PublicDataUSA | ❌ Domain unreachable (DNS SERVFAIL) | — | Appears dead independent of network filtering |
| Radaris | Manual only | Manual only | Requires out-of-band email confirmation (issue #9); too identity-flow-heavy to safely automate today |
| USPhonebook | ✅ Working (Playwright + cheerio, live JS interaction) | ❌ Real reCAPTCHA on opt-out, fails closed | Third broker with real search. A self-hosted reCAPTCHA v2 solver is policy-approved (image/audio puzzle-solving) but no clean, free, Playwright-automatable option was found (issue #12, backlogged) |
| Whitepages | ❌ Search route Cloudflare-blocked (IP-level, no CAPTCHA even reached) | ❌ Same | Homepage returns 200 but the actual search route is still blocked |
| ClustrMaps | Not testable | Not testable | DNS-sinkholed to `0.0.0.0` on common ad/tracker-blocking network setups (UniFi/Pi-hole style filtering) |

## Summary

- **3 of 12** brokers have real, working, live-verified search.
- **0 of 12** brokers have completed a real removal submission (issue
  #8) — every path either has no confirmed match to act on, or correctly
  refuses at an active CAPTCHA/reCAPTCHA/account-gate/paywall step.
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
