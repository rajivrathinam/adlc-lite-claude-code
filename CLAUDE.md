# ADLC-lite: how we build with Claude in this project

This project uses a six-step loop: **Spec → Plan → Build → Verify → Review → Remember.**
Type `/ship <what you want>` to run the whole loop. The rules below apply to every change, even ones made without `/ship`.

## 1. Spec (before any code)
Every change starts with three lines. If any is missing, ask for it before doing anything:
- **Goal:** what the user wants, in one sentence.
- **Limits:** what must not be touched (files, folders, behaviour).
- **Proof:** the check that shows it is done (a test, a command, a file that opens correctly).

Then give the change a **risk level**:
- 🟢 **Green**: small and safe (copy, styling, a new isolated function). If the checks pass, it's done.
- 🟠 **Amber**: a normal feature. A reviewer subagent checks the diff and writes a short report for the human.
- 🔴 **Red**: touches logins / auth, money / payments / invoices, personal data, or deletes data. A human must read every changed line before it's done.

If you're unsure, pick the higher level.

## 2. Plan
- Before editing, propose a plan made of small units (each one reviewable in a couple of minutes).
- Don't edit files until the human approves the plan. Plan mode (Shift+Tab) is the easiest way.

## 3. Build
- Build one unit at a time, in the order of the plan.
- Keep each unit small enough to undo on its own.
- Stay inside the Limits from the spec.

## 4. Verify (the machine checks the machine first)
- After each unit, run the project's checks: tests, linter, type-check, or the command from **Proof**.
- Never say "done" while a check is failing. Fix it, or stop and explain why.
- Fill these in for your project:
  - Test command: `npm test`  <!-- change me -->
  - Lint command: `npm run lint`  <!-- change me -->

## 5. Review
- 🟢 Green: summarise what changed in 3 bullets.
- 🟠 Amber: hand the diff to a reviewer subagent (a fresh context that didn't write the code). Show its findings, then a 3-bullet summary.
- 🔴 Red: list every changed file and point out the risky lines. Wait for the human to say "approved".

## 6. Remember
- When the human corrects you, or a check catches a mistake you could have avoided, add **one line** to the Lessons section below.
- Keep lessons short and specific ("Invoice totals are in cents, not dollars").

## Lessons
<!-- Claude adds one line here each time something goes wrong. Newest at the bottom. -->
- Run the tests before saying a task is done.
