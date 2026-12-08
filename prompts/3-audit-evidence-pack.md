# Audit evidence pack

Paste this before a release, or at the end of an audit period, to gather the records into one index for an auditor. The agent only gathers and lists. You check the index against the records, and you sign off.

See [Turning the report card into audit evidence](../audit/README.md) for why each piece matters.

```markdown
Build an audit evidence pack for <period or release>. Gather evidence from the project's records and from tools. Do not summarize from memory.

1. SBOM: generate a software bill of materials for this release with the standard tool for this ecosystem (for example `npm sbom` or Syft) in SPDX or CycloneDX format. Save it to audit/sbom/.
2. Vulnerability scan: run OSV-Scanner (or the tool I name) on the lockfiles. Save the raw output to audit/scans/.
3. Secret scan: run Gitleaks (or the tool I name) on the repository and its history. Save the raw output to audit/scans/. Do not print any secret values.
4. Dependency changes: list every dependency added, removed or changed in this period from the lockfile diff in git. For each, show whether it has a row in AGENT-PROVENANCE.md with a rung, an approver and a date.
5. Report cards and sign-offs: list every report card in audit/report-cards/ for this period, and whether each has a signed-off row in AUDIT-EVIDENCE-LOG.md.
6. Findings: list every high or critical vulnerability, every secret finding, every dependency without an approver, every session without a sign-off, and every action above its rung, with what was done about it.

Save the index to audit/packs/<period>.md. For every item, link the file or commit that proves it. Mark anything you cannot back up with evidence as "no evidence". Do not change, delete or fix any record while building the pack. List gaps for me to resolve.
```

## Then check it yourself

- Open the SBOM and the raw scan files. Make sure they came from the tools, not from the agent's text.
- Pick two dependencies from the lockfile diff and trace each one to its provenance row and approval.
- Resolve every gap, then add the release row to the [evidence log](../templates/AUDIT-EVIDENCE-LOG.md) and sign it.
