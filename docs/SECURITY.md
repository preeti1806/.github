# Security

## Found a vulnerability?

Please don't open a public GitHub issue for security problems. Instead, email **samir@pay2day.co.uk** directly with:

- What you found
- How to reproduce it
- What the potential impact could be

You'll get a response within 2 working days.

## Secrets and credentials

- Don't commit API keys, passwords, or tokens — use environment variables instead
- Keep a `.env.example` in each repo to document what variables are needed, but never commit the actual `.env`
- If a secret is accidentally committed, rotate it straight away and let the team know — it happens, the important thing is acting quickly
