# Changelog

## 1.1

**Audit evidence.** Use the framework's records as evidence for auditors on packages and dependencies, vulnerabilities, secrets, and changes made by AI agents.

- [Turning the report card into audit evidence](audit/README.md): what counts as evidence (the project's records, tool scans and human sign-off, with the report card as the index), and a mapping to SOC 2, ISO/IEC 27001:2022, NIST SSDF and the EU Cyber Resilience Act.
- [Auditor's checklist](audit/AUDITOR-CHECKLIST.md): what to sample, what to compare and what counts as an exception. Also works as a GRC class exercise.
- [Audit evidence log](templates/AUDIT-EVIDENCE-LOG.md): a per-session sign-off and a per-release record.
- [Evidence pack prompt](prompts/3-audit-evidence-pack.md): gathers the SBOM, scans, provenance, report cards and sign-offs for a period into one index.
- The report card prompt now saves each report card to `audit/report-cards/`.
- The provenance record adds the vulnerability check and the commit for each dependency.
- The full framework PDF is unchanged (version 1.0).

## 1.0

First release: the Delegation Ladder, the end-of-day report card, the agent provenance record, beginner guides and a one-page cheat sheet.
