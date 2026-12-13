<div align="center">

<img src="assets/banner.svg" alt="WTM Ethiopia Skills: learn while the agent builds" width="100%">

<h3>Agent skills that turn AI coding into real learning.</h3>

<p>
  <a href="#install">Install</a> ·
  <a href="#the-skills">Skills</a> ·
  <a href="#learning-mode-starter">Starter</a> ·
  <a href="#what-it-looks-like">Example</a> ·
  <a href="#built-on-the-roadmap">Roadmap</a> ·
  <a href="https://github.com/Amh-42/wtm-ethiopia-skills/releases/latest">Download</a>
</p>

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-01BFA5?style=flat-square" alt="MIT license"></a>
  <a href="#the-skills"><img src="https://img.shields.io/badge/skills-4-0076CE?style=flat-square" alt="4 skills"></a>
  <a href="#install"><img src="https://img.shields.io/badge/works_in-Claude_·_Antigravity_·_Codex_·_Cursor-4FC2F8?style=flat-square" alt="Works in Claude, Antigravity, Codex and Cursor"></a>
  <a href="https://github.com/Amh-42/wtm-ethiopia-skills/releases/latest"><img src="https://img.shields.io/github/v/release/Amh-42/wtm-ethiopia-skills?style=flat-square&color=1DE9B6&label=release" alt="Latest release"></a>
</p>

</div>

---

AI writes code in seconds. **Understanding it is the skill.**

These skills make your coding agent teach while it builds. You write the important lines. It explains the rest at your level. Before you ship, it checks you can explain everything. Then it helps you show your work.

> [!NOTE]
> Built for the **Women Techmakers Ethiopia Talent Roadmap 2027**: 3 tracks, 21 weeks, 10 hours a week. Anyone learning to code with an AI agent can use them.

## Install

**Any agent, one command** ([Agent Skills](https://agentskills.io) format)

```bash
npx skills add Amh-42/wtm-ethiopia-skills
```

<details>
<summary><b>Claude Code</b>: plugin, with automatic updates</summary>

```text
/plugin marketplace add Amh-42/wtm-ethiopia-skills
/plugin install wtm-learning@wtm-ethiopia
```
</details>

<details>
<summary><b>Antigravity</b></summary>

```bash
git clone https://github.com/Amh-42/wtm-ethiopia-skills.git
# this project only
mkdir -p .agents/skills && cp -r wtm-ethiopia-skills/skills/* .agents/skills/
# or every project
mkdir -p ~/.gemini/config/skills && cp -r wtm-ethiopia-skills/skills/* ~/.gemini/config/skills/
```
</details>

<details>
<summary><b>Claude app or claude.ai</b></summary>

Download the `.skill` files from the [latest release](https://github.com/Amh-42/wtm-ethiopia-skills/releases/latest), then upload each one in **Settings → Capabilities → Skills**.
</details>

<details>
<summary><b>Codex, Cursor and others</b></summary>

Use `npx skills add` above, or copy the folders in `skills/` into your agent's skills folder.
</details>

## The skills

One for each step of your week: **build → understand → ship → show.**

| | Skill | Runs when | You get |
|:-:|---|---|---|
| 🛠️ | [**`wtm-pair`**](skills/wtm-pair/SKILL.md) | You build something for your weekly project | The agent sets up the frame. You write the key parts (`YOUR TURN` + a hint). You get more ownership each week. |
| 🔎 | [**`wtm-explain-code`**](skills/wtm-explain-code/SKILL.md) | The agent writes code, or you ask *"what did you do?"* | A walkthrough at your week's level: what was built, how it works, the key piece, a change to try, 3 questions. |
| ✅ | [**`wtm-ship-check`**](skills/wtm-ship-check/SKILL.md) | *"I'm ready to ship"*, *"check my work"* | Your week's proof checked against the real project, an explain-back quiz, and a verdict: **Ship it · Almost · Not yet**. |
| 🎤 | [**`wtm-show`**](skills/wtm-show/SKILL.md) | Demo Day, weekly post, portfolio | Demo scripts (3 / 5 / 7 min), posts, case studies and CV bullets, built from your real numbers only. |

## Learning mode starter

Drop two files in your project so **every** agent knows your track, your week and how to teach you:

```bash
curl -O https://raw.githubusercontent.com/Amh-42/wtm-ethiopia-skills/main/templates/AGENTS.md
curl -O https://raw.githubusercontent.com/Amh-42/wtm-ethiopia-skills/main/templates/CLAUDE.md
```

Edit the **Track** and **Week** lines in [`AGENTS.md`](templates/AGENTS.md) every Monday. Antigravity, Codex and Cursor read `AGENTS.md` directly. The one-line `CLAUDE.md` imports it for Claude Code.

## What it looks like

```markdown
## What I built
Your page now shows today's birr exchange rate, pulled live from an API.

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

Every skill includes the full 21-week roadmap. Explanations match what you've already learned, quizzes cover only what you've been taught, and you get more ownership as the weeks go on.

| Track | You become | Explained through |
|---|---|---|
| **A** · Applied AI & Agentic Web Development | AI Product Engineer | the request: browser → server → model → screen |
| **B** · Data Analytics & Business Intelligence | Decision Analyst | the data: raw → clean → answer |
| **C** · Product Design (UI/UX) & Frontend Prototyping | Design Engineer | the screen: design → code → user |

The one rule behind every skill: *use AI to go faster, but never ship code you can't explain.*

## Repository

```text
skills/                           one folder per skill: SKILL.md + references/roadmap.md
├── wtm-pair/
├── wtm-explain-code/
├── wtm-ship-check/
└── wtm-show/
templates/                        AGENTS.md + CLAUDE.md learning-mode starter
.claude-plugin/marketplace.json   Claude Code plugin manifest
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
