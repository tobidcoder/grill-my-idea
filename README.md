# 🔥 grill-my-idea

**Stress-test any startup idea like an investor, a customer and a CTO would, then get a scored verdict.**

A skill for Claude (Claude Code, Claude.ai and the API). One `SKILL.md`, no API keys.

## Install

**Claude Code**
```bash
npx skills add tobidcoder/grill-my-idea
```

**Manual**
```bash
git clone https://github.com/tobidcoder/grill-my-idea ~/.claude/skills/grill-my-idea
```

**Claude.ai:** download this repo as a zip and upload it under Settings → Capabilities → Skills.

## Why this one

- Works from a one-liner, so no written plan is needed
- Ends with a scorecard, your top 3 risks and next steps for the week
- Asks about local market realities (payments, power, WhatsApp, regulators)

## See it work

**You:** *Grill my idea: let Lagos landlords collect yearly rent in monthly instalments.*

**Round 1** (sample)
> **Investor:** Who carries the risk when a tenant misses month 4: you, the landlord or a lender?
> **Customer (landlord):** Why would I give up getting a year's rent upfront?
> **CTO:** How do you collect each month: card, direct debit, bank transfer? What's your failure rate?
> **Investor:** Why now? What's changed about tenants' cash flow or credit data?

**Verdict** (excerpt, sample)
```
Verdict: Real pain, but the business only works if someone else carries the default risk.
| Problem pain     | 8 | Upfront rent is a widely felt burden          |
| Business model   | 4 | Margin depends on default rates you don't have |
| Execution risk   | 3 | Collections + credit scoring + lender partner  |
Top risk #1: Defaults. Cheapest test: pilot 20 tenants with one lender partner this month.
```

## Try it

```
Grill my idea: <one line>
Grill my idea, go harder
Grill my pitch deck (attach it)
Skip to the verdict
```

## More founder skills

- ✍️ [sound-like-me](https://github.com/tobidcoder/sound-like-me): Write posts, emails and landing pages in your own voice, with zero AI slop.
- 📡 [market-pulse](https://github.com/tobidcoder/market-pulse): What people said about any topic in the last 30 days, turned into a report and content ideas. No API keys.
- 🔁 [handoff-pro](https://github.com/tobidcoder/handoff-pro): Save your AI session so the next session, agent or teammate can resume.
- ✂️ [lean-mode](https://github.com/tobidcoder/lean-mode): Shorter answers at three levels that never cut code, numbers or warnings.

If this saved you time, a ⭐ helps others find it.

## License

MIT
