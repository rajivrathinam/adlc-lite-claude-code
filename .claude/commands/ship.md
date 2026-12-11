---
description: Run the ADLC-lite loop (spec, plan, build, verify, review, remember) for one change
argument-hint: <what you want built or changed>
---

Ship this change using the ADLC-lite loop in CLAUDE.md: **$ARGUMENTS**

Work through the steps in order. Don't skip one, and stop where a step says to wait.

1. **Spec.** Write the Goal, Limits and Proof for this change in three lines. If the request doesn't tell you one of them, ask me. Don't guess. Then choose a risk level (🟢 Green / 🟠 Amber / 🔴 Red) using the rules in CLAUDE.md, and say why in one line. **Wait for me to confirm the spec.**
2. **Plan.** Read the relevant code and propose a plan made of small, numbered units. Don't edit anything yet. **Wait for me to approve the plan.**
3. **Build.** Implement the units one at a time, inside the Limits.
4. **Verify.** After each unit, run the checks listed in CLAUDE.md, plus the Proof. If something fails, fix it before you move on.
5. **Review.** Do the review the risk level asks for:
   - 🟢 a 3-bullet summary;
   - 🟠 a reviewer subagent on the diff, then its findings and a 3-bullet summary;
   - 🔴 every changed file, with the risky lines pointed out. **Wait for "approved".**
6. **Remember.** If I corrected you, or a check caught an avoidable mistake, add one short line to `## Lessons` in CLAUDE.md. Then tell me which line you added, or that none was needed.

Finish with: the risk level, the checks you ran and their results, and anything you weren't able to verify.
