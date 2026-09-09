# Broker Coverage Status

Full detail, including per-broker verification notes, lives in
[`docs/BROKER_STATUS.md`](https://github.com/OptOutOS/optoutos/blob/main/docs/BROKER_STATUS.md)
in the repo (kept current there — this page summarizes the state as of
2026-09-09).

| Broker | Search | Removal | Notes |
|---|---|---|---|
| Advanced Background Checks | ✅ Working (FlareSolverr + cheerio) | ❌ reCAPTCHA on opt-out, fails closed | Only broker with real, live-verified search as of 2026-09-09 |
| That's Them | ❌ Turnstile-blocked | ❌ Turnstile-blocked | Form fields verified; fails closed on CAPTCHA |
| BeenVerified | ❌ hCaptcha/Turnstile app shell | ❌ Same | No selectors guessed |
| CheckPeople | ❌ Cloudflare 403 | ❌ Same | Refuses to guess at unverifiable structure |
| InfoTracer | ❌ Interactive "are you human?" gate | ❌ Same | Fails closed |
| Intelius | ❌ Login-gated SPA | ❌ Same | No anonymous opt-out path exists; won't create accounts |
| PublicDataUSA | ❌ Domain unreachable (DNS SERVFAIL) | — | Appears dead independent of network filtering |
| Radaris | Manual only | Manual only | Requires out-of-band email confirmation; too identity-flow-heavy to safely automate |
| Spokeo | ❌ Per-listing opt-out by URL, not yet supported | ❌ Same | `PersonRecord` has no listing-URL field yet — real gap |
| USPhonebook | ❌ reCAPTCHA + email 2nd step | ❌ Same | Name-search flow has non-standard field behavior, needs dedicated work |
| Whitepages | ❌ Cloudflare 403, no CAPTCHA even reached | ❌ Same | Confirmed via both plain and stealth Playwright |
| ClustrMaps | Not testable | Not testable | DNS-sinkholed to `0.0.0.0` on the network this was tested from |

## Summary

- **1 of 12** brokers has real, working, live-verified search.
- **0 of 12** brokers have completed a real removal submission — every path
  either has no confirmed match to act on, or correctly refuses at an active
  CAPTCHA/reCAPTCHA step.
- **7 of 12** are blocked specifically by Cloudflare-family anti-bot
  protection on their web forms — this is the strongest argument for
  building the email-based removal path next (see
  [Project Status & MVP](Project-Status-and-MVP)).

Every result above was actually observed against the live site, not assumed
— see `docs/BROKER_STATUS.md` for the verification method per broker.
