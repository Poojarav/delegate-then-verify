# Audit evidence log

One row for every working session with an AI agent, signed off by a person after the spot-check. Commit it with the code. Together with the report cards and the provenance record, it shows who reviewed the agent's work, what they checked and what they fixed.

| Date | Commits (from..to) | Rungs in force (instruction file commit) | Report card | Scans run (vulnerability, secrets) | What I spot-checked | Reds and yellows found | Fixed in (commit) | Above-rung actions and follow-up | Signed off by |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | `audit/report-cards/YYYY-MM-DD.md` | `audit/scans/YYYY-MM-DD-*` | | | | | |

## At each release

| Release | Date | SBOM | Vulnerability scan | Secret scan | Open high or critical findings, with decision | Evidence pack index | Approved by |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | `audit/sbom/` | `audit/scans/` | `audit/scans/` | | `audit/packs/` | |
