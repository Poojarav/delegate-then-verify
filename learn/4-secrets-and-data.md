# Secrets and private data

**A secret is anything that proves who you are to a service:** API keys, passwords, tokens, database connection strings. Anyone who has your secret can act as you, and spend your money.

## How beginners leak secrets

- Pasting an API key into the code, then pushing it to a public repository.
- Pasting a key into a chat with an AI tool.
- Letting an agent read the `.env` file where keys are kept, then copy them into code, logs or messages.
- Committing the `.env` file itself.

## Simple habits

1. **Keep secrets in a `.env` file, and add `.env` to `.gitignore`** so it is never committed.
2. **Keep the agent away from it.** Add `.env` to your agent's ignore or deny list, and keep "read secrets" at rung 1.
3. **Use test keys** with low limits while you build, never your real production keys.
4. **Turn on secret scanning.** On GitHub, enable push protection in your repository settings so pushes containing secrets are blocked.
5. **If a secret leaks, rotate it.** Go to the service, create a new key and delete the old one. Deleting the commit is not enough: assume anyone may already have copied it.

## Private data

If your project handles other people's information (names, emails, messages, health or payment details), be careful about where it goes. Ask the report card which outside services receive data. Do not send personal data to a service just because the agent chose it.
