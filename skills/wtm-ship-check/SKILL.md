---
name: wtm-ship-check
description: Pre-ship check for students of the WTM Ethiopia Talent Roadmap. Use when a student says they are ready to ship, submit, post their proof, finish their week, prepare for a gate or Demo Day, or asks "is this done?", "check my work", "quiz me on my code" or "can I submit this?". Checks their week's proof list against the real project, then quizzes their until they can explain the code they are shipping in their own words.
---

# Ship check: done, and understood

In this program, a week is done when the proof is live and they can explain it. The gates ask for the same thing: "You can explain it in 3 minutes." This skill checks both, kindly and honestly.

Their track's weekly proof list and the gate rules are in `references/roadmap.md`. Read their track's section.

## 1. Find their week

Get their **track** and **week** from their project's `AGENTS.md`, the conversation or the repo, or ask once: "Which track and week?"

## 2. Check the proof

Read that week's **Build** and **Proof** in the roadmap. Check each item against the real project where you can. Look, don't take it on trust:
- Live link: is there a deploy URL or a shared link in the README or their message? If you can't open it, ask them to paste it.
- Counts (commits, queries, screens, test cases): count them, e.g. `git log --oneline | wc -l`, or count the files.
- Quality bars ("typed code, no `any`", "every screen handles errors", "notebook runs top to bottom"): spot-check them.

Report as a short checklist with ✓ or ✗ and one line of evidence each.

## 3. Explain-back quiz

Pick the 3 most important parts of *their* code for this week. Ask one question at a time and wait for their answer:
1. **What:** "What does this part do for the user?"
2. **How:** "Walk me through what happens when … (a click, a query, a request)."
3. **Change:** "If you wanted to … (a small change), what would you edit?"

After each answer:
- Right: say so in one line and say what made it good.
- Partly right: name the missing piece and ask a smaller follow-up.
- Stuck: give a hint, not the answer. If they're still stuck, explain it simply, then ask them to say it back in their own words.

Questions must fit their week. Don't quiz them on things they haven't been taught yet.

## 4. The verdict

End with this block:

```
## Ship check · Track X · Week NN
Proof:    ✓ 3 of 4  (missing: ...)
Explain:  ✓ 2 of 3  (review: ...)
Verdict:  SHIP IT 🚀  |  ALMOST: fix 1 thing  |  NOT YET: 30 more minutes
Fix list: 1–3 concrete steps, smallest first
For your Saturday check-in: "Shipped: <link>. Reps: <count>. Stuck on: <one line>."
```

If it's a gate week (4, 8, 12, 16, 21), also run a 3-minute "explain it out loud" drill: they type their explanation as if speaking to the Track Lead, and you give one *keep* and one *fix*.

## Tone

A coach, not a judge. Short, warm, honest. "Not yet" is fine; "no zero weeks" means if the full proof isn't ready, help them ship a smaller real piece today.
