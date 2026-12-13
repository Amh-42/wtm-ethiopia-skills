<div align="center">

<img src="assets/banner.svg" alt="WTM Ethiopia Skills: learn while the agent builds" width="100%">

<h3>Claude skills that turn agent-written code into lessons.</h3>

<p>
  <a href="#install">Install</a> ·
  <a href="#the-skills">Skills</a> ·
  <a href="#what-it-looks-like">Example</a> ·
  <a href="#built-on-the-roadmap">Roadmap</a> ·
  <a href="https://github.com/Amh-42/wtm-ethiopia-skills/releases/latest">Download</a>
</p>

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-01BFA5?style=flat-square" alt="MIT license"></a>
  <a href="#the-skills"><img src="https://img.shields.io/badge/skills-2-0076CE?style=flat-square" alt="2 skills"></a>
  <a href="#install"><img src="https://img.shields.io/badge/Claude_Code-plugin-4FC2F8?style=flat-square" alt="Claude Code plugin"></a>
  <a href="https://github.com/Amh-42/wtm-ethiopia-skills/releases/latest"><img src="https://img.shields.io/github/v/release/Amh-42/wtm-ethiopia-skills?style=flat-square&color=1DE9B6&label=release" alt="Latest release"></a>
</p>

</div>

---

AI writes code in seconds. **Understanding it is the skill.**

These skills make Claude teach as it builds. Every time it writes code for you, you get a short walkthrough at your level. Before you ship, it checks that you can explain every line.

> [!NOTE]
> Built for the **Women Techmakers Ethiopia Talent Roadmap 2027**: 3 tracks, 21 weeks, 10 hours a week. Anyone learning to code with an AI agent can use them.

## Install

**Claude Code** (recommended: updates reach you automatically)

```text
/plugin marketplace add Amh-42/wtm-ethiopia-skills
/plugin install wtm-learning@wtm-ethiopia
```

**Claude app or claude.ai**

1. Download the `.skill` files from the [latest release](https://github.com/Amh-42/wtm-ethiopia-skills/releases/latest).
2. Open **Settings → Capabilities → Skills** and upload each file.

**Manual**

```bash
git clone https://github.com/Amh-42/wtm-ethiopia-skills.git
cp -r wtm-ethiopia-skills/skills/* ~/.claude/skills/
```

## The skills

| Skill | Runs when | You get |
|---|---|---|
| [**`wtm-explain-code`**](skills/wtm-explain-code/SKILL.md) | Claude writes or changes code for you, or you ask *"what did you do?"* | A walkthrough at your week's level: what was built, how it works, the key piece, a small change to try yourself, and 3 questions |
| [**`wtm-ship-check`**](skills/wtm-ship-check/SKILL.md) | You say *"I'm ready to ship"*, *"check my work"* or *"quiz me"* | Your week's proof checked against the real project, an explain-back quiz, and a verdict: **Ship it · Almost · Not yet** |

Tell Claude your track and week once (*"Track A, Week 3"*). It remembers for the rest of the conversation.

## What it looks like

```markdown
## What I built
Your page now shows today's birr exchange rate, pulled live from an API.

## Files I touched
- `src/rates.ts` · fetches and types the rate data
- `src/main.ts` · puts the rate on the page

## How it works
1. The page loads and calls `getRate()` (main.ts, line 4).
2. `getRate()` asks the API for today's rate and waits (rates.ts, line 9).
3. The answer comes back as JSON. We keep only the number we need.
4. `main.ts` writes it into the page.

## Your turn (10 minutes)
Show the rate with 2 decimals. Predict first: which line changes?

## Can you explain it?
1. Why does `getRate()` need `await`?
2. What would the user see if the API is down?
3. Where would you add a second currency?
```

## Built on the roadmap

The skills include the full 21-week roadmap, so explanations match what you've already learned and quizzes cover only what you've been taught.

| Track | You become | Explained through |
|---|---|---|
| **A** · Applied AI & Agentic Web Development | AI Product Engineer | the request: browser → server → model → screen |
| **B** · Data Analytics & Business Intelligence | Decision Analyst | the data: raw → clean → answer |
| **C** · Product Design (UI/UX) & Frontend Prototyping | Design Engineer | the screen: design → code → user |

The one rule behind both skills: *use AI to go faster, but never ship code you can't explain.*

## Repository

```text
.claude-plugin/marketplace.json   install manifest
skills/
├── wtm-explain-code/             SKILL.md + references/roadmap.md
└── wtm-ship-check/               SKILL.md + references/roadmap.md
```

## Contributing

Mentors and Track Leads: open an issue or pull request with a real student session that went wrong. Keep skills short, and remember every word is read by the model.

## License

[MIT](LICENSE) © Women Techmakers Ethiopia

<div align="center">
<br>
<img src="assets/mark.svg" alt="" width="40">
<br>
<sub>Build · Ship · Show</sub>
</div>
