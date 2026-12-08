# Delegate, Then Verify

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24762229.svg)](https://doi.org/10.5281/zenodo.24762229) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE)

**A free, open framework for working safely with AI coding agents.** Written for students, vibe coders and anyone building software with an agent, including people with no security or engineering background.

AI agents now let almost anyone build software. But today's agents are not secure by default: they install code, run commands and read files with whatever access they are given, and they report success whether or not it is true. Until agents are secure by default, the people using them need a simple habit for staying in control. This framework is that habit.

It answers two questions every day:

- **How much should I let my agent decide?** You set a rung on the **Delegation Ladder** for each kind of decision, on your own or from the agent's recommendation, and change it at any time.
- **What did it actually do?** At the end of the day the agent builds a **report card** from your project's own records: what it brought in, green, yellow or red for each area, what to tighten and exactly how, and which rung each decision should sit at. Every dependency it adds goes into an **agent provenance record**.

## Quick start: five minutes a day

1. **Morning:** paste [set your rungs](prompts/1a-set-your-rungs.md), or [ask the agent to recommend rungs](prompts/1b-ask-the-agent-to-recommend.md) and accept or change them.
2. **While you build:** change any rung whenever you want: "move adding packages to rung 2."
3. **End of day:** paste the [report card prompt](prompts/2-end-of-day-report-card.md). Read the greens, yellows and reds.
4. **Before you stop:** spot-check one or two items yourself, fix every red, and adjust your rungs.

No security tools are required to start. The checks use free, public websites.

**New to security?** Start with the [one-page cheat sheet](CHEATSHEET.md), then the five-minute [beginner guides](learn/): what your agent depends on, what a vulnerability means, how to tell if a package is real, how to keep secrets safe, and what to do when the report card shows red.

## The Delegation Ladder

| Rung | The agent | What you keep | Coding example |
| --- | --- | --- | --- |
| 1. Suggest | Proposes options | Every decision and action | Names three libraries that could parse the file |
| 2. Prepare | Gets the work ready | The final say | Drafts the change and the new dependency, applies nothing |
| 3. Act with approval | Acts after a yes | A checkpoint before each consequence | Asks "Install this package, version, from npm?" and waits |
| 4. Act within boundaries | Acts inside rules you set | The rules | Installs only packages on an approved list |
| 5. Act autonomously | Decides how to reach the goal | The goal | "Fix the build," however it chooses |

**Rule of thumb:** the higher the blast radius, the lower the rung. Adding a new dependency is high blast radius by default.

## What's in this repository

| File | What it is |
| --- | --- |
| [Full framework (PDF)](docs/Delegate-Then-Verify-v1.0.pdf) | The framework, rating guide, worksheet, instructor guide and references |
| [CHEATSHEET.md](CHEATSHEET.md) | Everything on one page |
| [learn/](learn/) | Five-minute beginner guides, including step-by-step fixes |
| [prompts/](prompts/) | Copy-paste prompts for setting rungs and the end-of-day report card |
| [templates/AGENT-PROVENANCE.md](templates/AGENT-PROVENANCE.md) | The provenance record to copy into your project |
| [audit/](audit/) | Using the records as audit evidence: control mapping, auditor's checklist, evidence log and evidence pack prompt |
| [ADOPTERS.md](ADOPTERS.md) | Courses, teams and projects using the framework |

## Use it as audit evidence

Auditors ask what third-party code is in the software, who approved it, whether known vulnerabilities were fixed, and whether secrets were protected. The framework's records answer those questions for the work an agent did. [Turning the report card into audit evidence](audit/README.md) shows how to keep them so they hold up, and maps them to SOC 2, ISO/IEC 27001, the NIST SSDF and the EU Cyber Resilience Act. The report card is the index. The evidence is the project's own records, tool scans and your sign-off.

## Use it with the OpenSSF guide

The OpenSSF [Security-Focused Guide for AI Code Assistant Instructions](https://best.openssf.org/Security-Focused-Guide-for-AI-Code-Assistant-Instructions) covers how to instruct an agent to write secure code. This framework covers the other half: how much the agent may decide, and what it actually brought into your project. Put both in the same instruction file.

## For instructors

The framework includes a first-week worksheet, a grading rubric and an optional pre- and post-survey. Day 1 runs as a 45 to 60 minute lab; after that the daily check takes 10 to 15 minutes. It fits any course where students build with AI coding tools, not only security courses.

**Using it in a course?** Please [tell us](../../issues/new?template=adoption.yml). It helps the framework improve and shows where it is useful.

## Cite

Ravichandra, P. (2026). *Delegate, Then Verify: A framework for working safely with AI coding agents* (Version 1.0). Zenodo. https://doi.org/10.5281/zenodo.24762229

GitHub's "Cite this repository" button gives other citation formats.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Use it, adapt it and share it, with attribution.

The Delegation Ladder was first described in the author's book chapter *From Chatbots to Agents* (forthcoming).
