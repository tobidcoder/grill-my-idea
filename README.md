<p align="center">
  <img src="assets/banner.png" alt="grill-my-idea: an investor, a customer and a CTO question your idea, then score it" width="100%">
</p>

<h1 align="center">🔥 grill-my-idea</h1>

<p align="center">
  <b>An investor, a customer and a CTO question your idea, then give you a scorecard and your top 3 risks.</b><br>
  Free, open source, one line to install. Works with Claude, Codex, Cursor, OpenCode, Antigravity and more.
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#use-cases">Use cases</a> ·
  <a href="#modes">Modes</a> ·
  <a href="examples/rent-instalments.md">Full example</a> ·
  <a href="#faq">FAQ</a>
</p>

---

## Why this exists

Most ideas don't die because they were bad. They die because nobody asked the hard question early enough.

If you have a co-founder, a mentor or an investor who will sit with you and poke holes, you are lucky. Most founders are building alone, late at night, with friends who say "it's a great idea". This skill gives you the hard questions before the market does, and it is kind about it.

## See it work

<p align="center"><img src="assets/demo.png" alt="Example: the panel grills a rent-instalments idea and gives a verdict" width="100%"></p>

**You:** Grill my idea: let Lagos landlords collect yearly rent in monthly instalments.

> **Investor:** Who carries the loss when a tenant misses month 4: you, the landlord or a lender?
> **Customer (landlord):** Why would I give up getting a full year's rent upfront?
> **CTO:** How do you collect each month: card, direct debit or bank transfer? What's your failure rate?

```
Verdict: Real pain, but it only works if someone else carries the default risk.
| Problem pain     | 8 | Paying a year upfront is a widely felt burden   |
| Business model   | 4 | Margin depends on default rates you don't have  |
| Execution risk   | 3 | Collections + credit scoring + a lender partner |
Top risk #1: Defaults. Cheapest test: 20 tenants, one lender partner, this month.
```

👉 Read the [full example session](examples/rent-instalments.md), from the first question to the 7-day plan.

## Install

**One line (Mac, Linux, WSL).** Installs into every AI tool it finds on your computer:

```bash
curl -fsSL https://raw.githubusercontent.com/tobidcoder/grill-my-idea/main/install.sh | bash
```

**Windows (PowerShell):**

```powershell
irm https://raw.githubusercontent.com/tobidcoder/grill-my-idea/main/install.ps1 | iex
```

**With the skills CLI** (works with 40+ AI coding tools):

```bash
npx skills add tobidcoder/grill-my-idea
```

Restart your AI tool after installing.

<details>
<summary><b>Install by hand, tool by tool</b></summary>

Download the skill folder once:

```bash
git clone https://github.com/tobidcoder/grill-my-idea /tmp/grill-my-idea
```

Then copy `skills/grill-my-idea` into your tool's skills folder:

| Tool | For all your projects | For one project |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Codex | `~/.codex/skills/` or `~/.agents/skills/` | `.agents/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` or `.agents/skills/` |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` |
| Antigravity | `~/.gemini/config/skills/` | `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` | `.agents/skills/` |
| GitHub Copilot | `~/.copilot/skills/` | `.agents/skills/` |
| Windsurf | `~/.codeium/windsurf/skills/` | `.windsurf/skills/` |

Example for Claude Code:

```bash
mkdir -p ~/.claude/skills && cp -R /tmp/grill-my-idea/skills/grill-my-idea ~/.claude/skills/
```

**Claude.ai (web and desktop):** download [grill-my-idea.zip](https://github.com/tobidcoder/grill-my-idea/releases/latest/download/grill-my-idea.zip) and upload it under **Settings → Capabilities → Skills**.

**ChatGPT, Gemini or any other chat AI:** open [`skills/grill-my-idea/SKILL.md`](skills/grill-my-idea/SKILL.md), copy all of it, and paste it into a Project's instructions (or the start of a chat). Then say "Grill my idea: …".

</details>

## How to use it

You don't need a command. Just ask:

```
Grill my idea: <one line>
```

| Tool | You can also type |
|---|---|
| Claude Code | `/grill-my-idea` |
| Codex | `$grill-my-idea` |
| Cursor, OpenCode, Antigravity, Gemini CLI | "use grill-my-idea" |

## Use cases

- 💡 **Before you build:** test a new startup idea in 15 minutes, not 6 months.
- 🎤 **Before you pitch:** find the question an investor will ask that you can't answer yet.
- 📊 **Before you send your deck:** attach it and let the panel flag every number with no source.
- 🧩 **Before you add a feature:** check whether customers will actually use it ("feature" mode).
- 💰 **Before you change your price:** let the customer voice push back on the new number.
- 🌍 **Before you enter a new market:** grill your plan with local questions on payments, power, trust and regulators.
- 🧾 **Before a grant or accelerator application:** answer the hard questions on paper first.
- 🤝 **Before you hire or partner:** grill the plan with a "Your future employee" or "Channel partner" voice.
- 🔁 **A week later:** "grill me again" to see which scores moved after your tests.
- 🧑‍🏫 **In a class or incubator:** run it live with a cohort, one idea per student.
- 🛠️ **Side projects:** decide which of three ideas deserves your weekend.

## Modes

| Say | You get |
|---|---|
| "Grill my idea: …" | Full grill: up to 3 setup questions, 2 to 4 rounds, scored verdict |
| "Quick grill: …" | One round of 5 questions, then the verdict |
| "Grill my deck" (attach it) | Grills the claims in your deck and flags unsupported numbers |
| "Should we build this feature: …" | Customer, product lead and engineer score the feature |
| "Go harder" | The questions a hostile investor would ask, without the insults |
| "Skip to the verdict" | Scores with what it has and marks every unknown |
| "Grill me again" | Compares with your last report: what moved and why |

## What you get at the end

- A **verdict** in one line a friend would say out loud
- A **scorecard** across 7 areas, scored on evidence, not vibes
- Your **top 3 risks**, each with the cheapest test to run this week and a pass line
- **What's genuinely strong**, so you know what to protect
- A **7-day plan** and the one question to answer first

If your AI tool can write files, it offers to save the report in `grill-reports/` so "grill me again" can compare next time.

## FAQ

**Is it free?** Yes. MIT licensed. No account, no API key, no tracking.

**Does it send my idea anywhere?** No. The skill is a text file of instructions. Your idea stays in your normal AI chat.

**Will it be mean?** It's direct, not cruel. It grills the idea, never the person, and ends with what to do in the next 24 hours.

**Does it make up market sizes?** No. It's told never to invent numbers. It says "check this" or searches and cites when your tool can search.

**I'm not in the US. Does it understand my market?** It asks about local payments, currency, power, trust and regulators when your market is outside the US and EU.

**Do I need to know how to code?** No. If you use Claude.ai or ChatGPT, use the upload or paste option above.

## More free founder skills

- ✍️ [sound-like-me](https://github.com/tobidcoder/sound-like-me): posts and emails in your own voice, none of the AI tone.
- 📡 [market-pulse](https://github.com/tobidcoder/market-pulse): what people said about any topic in the last 30 days. No API keys.
- 🔁 [handoff-pro](https://github.com/tobidcoder/handoff-pro): never lose a long AI session again.
- ✂️ [lean-mode](https://github.com/tobidcoder/lean-mode): shorter answers that never cut code, numbers or warnings.

## Help it reach more founders

If it saved you from building the wrong thing, a ⭐ helps other founders find it. Sharing it with one founder friend helps even more.

Found a bug or want a new panel role? [Open an issue](https://github.com/tobidcoder/grill-my-idea/issues).

## License

[MIT](LICENSE) · Made by [Tobiloba Odejinmi](https://tobilobaodejinmi.com)
