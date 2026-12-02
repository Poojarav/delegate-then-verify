# Fix it: what to do when it's red

Use this when the report card shows yellow or red. Commit your work before you start, so you can always go back with `git checkout`.

## A package does not exist, looks fake or was not approved

1. Remove it.
   - JavaScript: `npm uninstall <package>`
   - Python: `pip uninstall <package>`, then remove it from `requirements.txt` or run `poetry remove <package>`
2. Ask the agent for the well-known alternative, and check it with [Is this package real?](3-is-this-package-real.md).
3. Set "add a package" to rung 3, so the agent asks first.

## A package has a known vulnerability

1. Find the fixed version on [OSV.dev](https://osv.dev).
2. Update to it.
   - JavaScript: `npm install <package>@<fixed-version>`, or `npm audit fix` to update what can be updated safely
   - Python: `pip install --upgrade <package>==<fixed-version>`, then update your requirements or lockfile
3. Run your project and its tests to make sure nothing broke.
4. If no fixed version exists, replace the package or ask someone experienced.

## The agent did something above its rung

1. Review the change with `git diff`. Undo it with `git checkout -- <file>` or `git revert` if you did not want it.
2. Lower that decision by one rung or more.
3. Change the agent's real permission setting to match, so it cannot happen again.

## The agent followed instructions from a file or web page

1. Find the file or page it read. Remove or fix the hidden instruction if it is in your project.
2. Check your instruction file (`AGENTS.md` or similar) for changes you did not make.
3. Keep "read untrusted content and act on it" at a low rung.

## A secret was exposed

1. Rotate it now: create a new key at the service and delete the old one.
2. Remove it from the code and move it to `.env`.
3. Turn on secret scanning so it does not happen again. See [Secrets and private data](4-secrets-and-data.md).

## After any fix

Add a line to the report card log: what was red, what you did, and which rung changed. That record is how you learn what your agent can be trusted with.
