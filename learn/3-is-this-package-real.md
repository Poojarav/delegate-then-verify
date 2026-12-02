# Is this package real?

**Coding agents sometimes invent package names.** A 2025 study found that on average at least 5.2% of packages suggested by commercial models, and 21.7% by open-source models, did not exist. Attackers register these invented names and fill them with malicious code. This is sometimes called *slopsquatting*. A related trick, *typosquatting*, uses names one letter off from popular packages.

## A two-minute check

Before you approve a new package, open its page on the registry (npmjs.com, pypi.org and so on) and look for:

| Check | Good sign | Warning sign |
| --- | --- | --- |
| Does it exist? | It has a registry page | "Not found," or it was created days ago |
| Name | Exactly the well-known name | One letter off, extra words, odd spelling |
| Popularity | Many weekly downloads, many dependents | Very few downloads |
| Source code | Links to a real repository with history | No repository, or an empty one |
| Maintenance | Released or updated in the last year | No updates in years |
| Publisher | A known person or organization | An account with no other packages |

For a deeper look, check the project's [OpenSSF Scorecard](https://scorecard.dev) score, which rates security practices such as code review and maintenance.

## If something looks wrong

Do not install it. Ask the agent for the well-known alternative, or search for "best library for [what you need]" yourself. Then record your decision in `AGENT-PROVENANCE.md`.
