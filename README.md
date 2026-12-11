# ADLC-lite for Claude Code

This is a free template from **The Tech Space** video *ADLC vs SDLC: What Changes When AI Writes the Code*.

It gives Claude Code a six-step loop: **Spec → Plan → Build → Verify → Review → Remember**. Three risk levels decide how much a human needs to review.

## Install
1. Copy `CLAUDE.md` into the root of your project. If you already have a CLAUDE.md, paste this one's sections into yours.
2. Copy `.claude/commands/ship.md` into your project's `.claude/commands/` folder.
3. In `CLAUDE.md`, change the test and lint commands under **Verify** to match your project.

## Use
```
/ship add a button that exports this month's invoices to CSV
```
Claude then:
- asks for the spec (goal, limits, proof);
- picks a risk level;
- plans in small units and waits for your approval;
- builds, then runs your checks;
- reviews the change at the depth the risk level needs;
- adds a lesson to CLAUDE.md when something went wrong.

## When to skip it
For a weekend project, ask three questions:
- Will anyone else touch the code?
- Does it handle money or personal data?
- Will it still be running next month?

If all three answers are no, just write a short spec, build, and run the tests.

MIT licence. Use it, change it, share it.
