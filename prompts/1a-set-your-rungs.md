# Set your rungs yourself

Paste this at the start of a session, with your own rungs. Better still, save it in the instruction file your agent reads every session (`AGENTS.md`, `CLAUDE.md`, `.github/copilot-instructions.md` or your Cursor rules) and commit it.

```markdown
For this session, follow my Delegation Ladder: 1 Suggest, 2 Prepare, 3 Act with approval, 4 Act within boundaries, 5 Act autonomously.
- Write and edit code: rung 4, only inside this repository
- Add or upgrade a package: rung 3. Ask me first, with the name, version and source
- Run terminal commands: rung 3
- Read environment variables or secrets: rung 1
- Commit and push: rung 2
Before any action above its rung, stop and ask me. If I say "move <decision> to rung N", follow the new rung from then on.
```

Then set the agent's real permission settings to match. The instruction tells the agent your rule; the setting enforces it.
