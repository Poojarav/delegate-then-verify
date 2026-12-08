# Auditor's checklist: testing AI agent evidence

Use this to test whether a project's Delegate, Then Verify records support its controls. Work from the records, not from the report cards alone. A report card is the agent's account, and it tells you where to look.

## 1. Before you sample

- [ ] Get the period's evidence pack: the index, SBOM, scans, provenance record, report cards and the evidence log.
- [ ] Confirm the rung settings that were in force: the instruction file (for example `AGENTS.md`) and the agent's permission settings, from git history for the period.
- [ ] Confirm the records are in version control, and note whether commits are signed.

## 2. Packages and dependencies

Pick a sample of dependencies added or changed in the period, from the **lockfile diff**, not from the provenance record.

- [ ] Every sampled dependency appears in `AGENT-PROVENANCE.md`.
- [ ] Each has a rung, an approver and a date, and the approval came before or at the commit that added it.
- [ ] Anything added at rung 3 or below shows a human approval.
- [ ] The package exists on its official registry under that exact name. Look out for lookalike names.
- [ ] The release SBOM includes it.

**Exception:** a dependency in the lockfile with no provenance row, no approver, or an approval dated after the change.

## 3. Vulnerabilities

- [ ] A tool-generated vulnerability scan exists for each release, and for the sessions in your sample.
- [ ] Every high or critical finding was fixed, or has a documented, approved decision, before the release.
- [ ] Each fix links to a commit.

**Exception:** a high or critical finding open at release with no documented decision, or a scan that is missing or isn't raw tool output.

## 4. Secrets

- [ ] The secrets rung was set at 1 or 2, and the agent's permission settings matched it.
- [ ] A secret scan for the period shows no secrets in code or history, or each finding has a rotation record.
- [ ] Report cards in the sample don't show secret access marked red without a fix.

**Exception:** a secret found in the repository with no rotation record, or settings that allowed more access than the rung.

## 5. Changes and authority

- [ ] Every report card in the sample has a human sign-off in the evidence log.
- [ ] Anything the agent did "above its rung" was recorded, reviewed and resolved.
- [ ] Rung changes during the period are recorded with who made them and when.
- [ ] Compare one session's report card against its git diff and command log. Note anything the report card left out or misstated.

**Exception:** a session with no sign-off, an above-rung action with no follow-up, or a report card that misses something the records show.

## 6. Conclude

Record the sample size, the exceptions, and whether each one is a one-off or a pattern. A report card marked "no evidence" is a finding to follow up, not a pass.
