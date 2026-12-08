# Agent provenance record

One row for every dependency that was added or changed. It answers a question most projects cannot: which parts of this software did an agent bring in, and who approved them?

| Package | Version | Source | Added by (agent or person) | Rung | Approved by | Date | Vulnerability check (tool, date, result) | Commit | Rating |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | | | |

For audits, the commit links each row to the lockfile change, and the vulnerability check shows the package was checked before it was approved. See [Turning the report card into audit evidence](../audit/README.md).
