# Turning the report card into audit evidence

Auditors ask the same questions about every piece of software. What's in it? Who approved it? Does it have known vulnerabilities? Are secrets protected? When an AI agent writes part of the code, those questions get harder to answer, because the agent installs packages, runs commands and reads files on its own.

Delegate, Then Verify already produces records that answer these questions. This guide shows how to keep them so they hold up as **audit evidence**, and which common controls they can support.

## The one rule: the report card is an index, not the evidence

The report card is the agent's account of its own work. An auditor will not accept a summary written by the thing being audited. The evidence is:

- **The project's own records:** the git history, lockfiles, SBOMs and command logs.
- **Independent scan results:** vulnerability and secret scans run by a tool, not described by the agent.
- **Human decisions:** the rungs you set, the approvals you gave, and your sign-off after spot-checking.

The report card points to all of these: every row cites a file and line, a command or a scan result. That makes it a useful **index** for an auditor. It also makes gaps visible: anything the agent couldn't back up with evidence is marked "no evidence".

## What auditors care about, and where the evidence lives

| Area | What an auditor asks | Delegate, Then Verify evidence | Where it lives |
| --- | --- | --- | --- |
| **Packages and dependencies** | What third-party code is in the product? Who approved each addition, and was it checked first? | Lockfile diffs; the [provenance record](../templates/AGENT-PROVENANCE.md), with the rung and approver for every dependency; an SBOM for each release | Git history, `AGENT-PROVENANCE.md`, `audit/sbom/` |
| **Vulnerabilities** | Were known vulnerabilities found and fixed before release? | Vulnerability scan results for each session and release; red items and the commits that fixed them | `audit/scans/`, the [evidence log](../templates/AUDIT-EVIDENCE-LOG.md) |
| **Secrets** | Could the agent reach credentials? Did any secret end up in code, logs or chat? | The secrets rung (default: rung 1); the agent's permission settings; secret scan results; rotation records for anything exposed | The instruction file, agent settings, `audit/scans/`, the evidence log |
| **Changes and authority** | Were changes authorized, reviewed and approved? Did the agent act beyond what it was allowed to do? | The rung settings in force, committed with the code; the "above its rung" section of each report card; human sign-off | `AGENTS.md` (or similar) in git, `audit/report-cards/`, the evidence log |

## Controls this evidence can support

These are mappings to commonly used frameworks, showing where the evidence is relevant. They don't mean that using Delegate, Then Verify meets a control. Your auditor decides what's sufficient for your scope.

| Area | SOC 2 (2017 Trust Services Criteria) | ISO/IEC 27001:2022 Annex A | NIST SSDF (SP 800-218 v1.1) | EU Cyber Resilience Act |
| --- | --- | --- | --- | --- |
| Packages and dependencies | CC8.1 change management | 5.21 ICT supply chain; 8.32 change management | PW.4.1 acquire and maintain well-secured components; PS.3.2 provenance data for all components (for example, an SBOM) | Annex I, Part II (1): identify and document components, including an SBOM; Article 13(5): due diligence on third-party components |
| Vulnerabilities | CC7.1 detection of new vulnerabilities | 8.8 management of technical vulnerabilities | PW.4.4 verify third-party components; RV.1.1 identify vulnerabilities on an ongoing basis | Annex I, Part I (2)(a): no known exploitable vulnerabilities; Annex I, Part II |
| Secrets | CC6.1 logical access | 5.17 authentication information | PO.5.1 secure the development environments | Annex I, Part I: protection against unauthorized access |
| Changes and authority | CC8.1 (authorizes, approves, documents changes) | 8.32 change management | PS.3.1 archive the files and supporting data for each release | Annex VII: technical documentation |

## How to keep records an auditor will trust

An auditor judges evidence on whether it's **relevant, complete, reliable and attributable**. Five habits get you there:

1. **Commit the report card.** Save each one to `audit/report-cards/YYYY-MM-DD.md` in the same repository as the code. The [report card prompt](../prompts/2-end-of-day-report-card.md) does this for you.
2. **Run the scans with a tool, not the agent's word.** Keep the raw output in `audit/scans/`. Free options: [OSV-Scanner](https://google.github.io/osv-scanner/) for vulnerabilities and [Gitleaks](https://github.com/gitleaks/gitleaks) for secrets.
3. **Make approvals attributable.** Record who approved each dependency and each rung change, and when. Signed commits make this hard to dispute.
4. **Sign off as a person.** After your spot-check, add a line to the [evidence log](../templates/AUDIT-EVIDENCE-LOG.md): what you checked, what you found and what you fixed. This is the independent review the agent can't provide.
5. **Package it at each release.** Use the [evidence pack prompt](../prompts/3-audit-evidence-pack.md) to gather the SBOM, scans, provenance record, report cards and sign-offs for the period into one index. Then check the index yourself.

Keep the records for as long as your audit scope or regulation requires. Under the CRA, the technical documentation has its own retention period.

## For auditors and GRC students

The [auditor's checklist](AUDITOR-CHECKLIST.md) shows how to test this evidence: what to sample, what to compare, and what counts as an exception. It also works as a class exercise. One student runs an agent session, and another audits it using only the records.
