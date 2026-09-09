# Broker Coverage Status

Full detail, including per-broker verification notes, lives in
[`docs/BROKER_STATUS.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/BROKER_STATUS.md)
in the repo (kept current there — this page summarizes the state as of
2026-09-09, Round 6).

| Broker | Search | Removal | Notes |
|---|---|---|---|
| Advanced Background Checks | ✅ Working (FlareSolverr + cheerio) | ❌ reCAPTCHA on opt-out, fails closed | First broker with real, live-verified search |
| Spokeo | ✅ Working (FlareSolverr + cheerio) | ❌ Requires a per-listing broker URL `PiiProfile` can't supply | Second broker with real search (added 2026-09-09) |
| That's Them | ❌ Currently a flat CloudFront 403 (site-side, not our block) | ❌ Same | Turnstile-solver integration is built and live-verified against a real solver, but the live site currently blocks before the challenge is even served — re-check periodically |
| BeenVerified | ❌ Now redirects to a login page before any opt-out form | ❌ Same | New finding 2026-09-09: account-gated, not just anti-bot. Creating third-party accounts is out of scope — not a solver problem |
| CheckPeople | ❌ Cloudflare 403 (IP-level) | ❌ Same | Re-confirmed 2026-09-09; a CAPTCHA solver wouldn't help an IP ban |
| InfoTracer | ❌ Interactive "are you human?" gate | ❌ Same | Fails closed |
| Intelius | ❌ Login-gated SPA | ❌ Same | No anonymous opt-out path exists; won't create accounts |
| PublicDataUSA | ❌ Domain unreachable (DNS SERVFAIL) | — | Appears dead independent of network filtering |
| Radaris | Manual only | Manual only | Requires out-of-band email confirmation; too identity-flow-heavy to safely automate |
| USPhonebook | ❌ reCAPTCHA + email 2nd step | ❌ Same | Name-search flow has non-standard field behavior, needs dedicated work — next in line for the FlareSolverr+cheerio pattern |
| Whitepages | ❌ Search route Cloudflare-blocked (IP-level, no CAPTCHA even reached) | ❌ Same | Homepage now returns 200 but the actual search route is still blocked — re-confirmed 2026-09-09, not resolved |
| ClustrMaps | Not testable | Not testable | DNS-sinkholed to `0.0.0.0` on the network this was tested from |

## Summary

- **2 of 12** brokers have real, working, live-verified search.
- **0 of 12** brokers have completed a real removal submission — every path
  either has no confirmed match to act on, or correctly refuses at an
  active CAPTCHA/reCAPTCHA/account-gate step.
- A real-browser, locally-run Turnstile/CAPTCHA solver (EzSolver-compatible)
  is now built and live-verified — but a live re-survey found most of the
  remaining blocked brokers are actually IP-banned or account-gated, not
  simply Turnstile-gated, so the solver alone won't unlock most of them.
  That's Them (the one broker with a confirmed clean Turnstile integration
  point) currently returns a CloudFront 403 before its Turnstile challenge
  is even served — a live proof against a real broker page is still
  pending a broker whose gate stays reachable.

Every result above was actually observed against the live site, not assumed
— see `docs/BROKER_STATUS.md` for the verification method per broker.
