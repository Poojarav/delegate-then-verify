# What a vulnerability means

**A vulnerability is a known weakness in a specific version of a package that an attacker could use.** It does not mean you have been attacked. It means a door is known to be unlocked, and you should decide whether to lock it.

## The words

- **CVE:** a public ID for one vulnerability, such as `CVE-2026-12345`. It lets everyone talk about the same problem.
- **Advisory:** a write-up of a vulnerability: which package, which versions are affected, and which version fixes it.
- **Affected versions / fixed version:** the most useful part of any advisory. If a fixed version exists, updating to it usually solves the problem.
- **Severity (CVSS score):** a number from 0 to 10 describing how bad the weakness could be in general.

| Score | Severity | What to do |
| --- | --- | --- |
| 9.0 to 10.0 | Critical | Fix today |
| 7.0 to 8.9 | High | Fix today, or before you share or deploy |
| 4.0 to 6.9 | Medium | Fix before your next session |
| 0.1 to 3.9 | Low | Fix when you update anyway |

- **Known exploited:** some vulnerabilities are being used by attackers right now. The US CISA publishes a list called the Known Exploited Vulnerabilities (KEV) catalog. If a vulnerability is on it, treat it as urgent whatever its score.

## How to check

1. Go to [OSV.dev](https://osv.dev) and search for the package name.
2. Find your version in the advisory's *affected* range.
3. Note the *fixed* version.
4. Or let a tool check the whole project: `npm audit` (JavaScript), `pip-audit` (Python) or `osv-scanner` (many languages).

## What a score does not tell you

The score describes the weakness in general, not in your project. A critical vulnerability in a feature you never use may matter less than a medium one in your login code. When you are new to this, keep it simple: **update when a fixed version exists**, and ask for help when it does not.
