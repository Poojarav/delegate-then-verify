# What your agent depends on

**Almost all of your software is code you did not write.** When your agent says "I'll use a library for that," it is bringing someone else's code into your project. That code runs with the same access as yours.

## The words

- **Package (or library):** a bundle of code someone published so others can reuse it, such as a library for reading CSV files.
- **Registry:** the public store packages come from. npm for JavaScript, PyPI for Python, crates.io for Rust, and so on. Anyone can publish to most registries.
- **Dependency:** a package your project uses.
- **Direct dependency:** one your project (or your agent) asked for by name.
- **Transitive dependency:** one that a dependency pulls in on its own. You asked for one package; it brought twenty more.
- **Manifest:** the file listing your direct dependencies, such as `package.json` or `requirements.txt`.
- **Lockfile:** the file recording the *exact* version of every dependency, direct and transitive, such as `package-lock.json`, `poetry.lock` or `go.sum`. It is the most honest record of what is actually in your project.
- **SBOM (software bill of materials):** a list of every component in a piece of software, like an ingredients label.

## Why it matters

Every dependency is a decision to trust its authors, its maintainers and everyone with access to its account. Most are trustworthy. But a single bad, abandoned or fake package can put malicious code inside your project, and an agent can add one in seconds, in the middle of a hundred other steps.

## Try it

1. Open your lockfile and count the packages in it. Compare that with how many you asked for.
2. Look up one package on [deps.dev](https://deps.dev) to see its full dependency tree.
3. After a session with your agent, run `git diff` on your lockfile. Every added line is something new in your project.

**Rule of thumb:** treat "add a new package" as one of the biggest decisions your agent makes. Keep it at rung 3 (ask me first) until you trust what it picks.
