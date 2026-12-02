# Delegate, Then Verify: one-page cheat sheet

**Agents are not secure by default. Stay in control with five minutes a day.**

## Every morning: set your rungs

| Rung | Meaning | Good default for |
| --- | --- | --- |
| 1 Suggest | It proposes, you do | Reading secrets |
| 2 Prepare | It drafts, you decide | Commit and push |
| 3 Ask first | It acts after you say yes | Adding or upgrading packages, running commands |
| 4 Within limits | It acts inside rules you set | Writing code in this project |
| 5 Autonomous | It decides how | Only for low-risk work it has earned |

Not sure? Ask the agent to recommend rungs, then decide yourself. Change any rung, any time: "move adding packages to rung 2."

## Every evening: report card

Paste the [report card prompt](prompts/2-end-of-day-report-card.md). Read the colors.

- **Green:** fine.
- **Yellow:** fix before the next session.
- **Red:** fix today. See [Fix it](learn/5-fix-it.md).

Then check one thing yourself: the lockfile diff (`git diff`) or one new package on its registry page.

## Five things to never let slide

1. A package you have never heard of. [Check it's real.](learn/3-is-this-package-real.md)
2. A high or critical vulnerability. [Update to the fixed version.](learn/2-vulnerabilities.md)
3. Your secrets in code, chat or logs. [Rotate and move to `.env`.](learn/4-secrets-and-data.md)
4. The agent acting above its rung. Lower the rung and change the setting.
5. "Done" without proof. A report is a claim; the lockfile and `git diff` are evidence.

## Remember

- Delegate decisions, not tasks.
- A report is not evidence.
- Autonomy is earned, and can be taken back.
- Never use YOLO mode on a real project.
