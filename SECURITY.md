# Security Policy

## Reporting a vulnerability

Do **not** open a public GitHub issue for security vulnerabilities.

Report privately to: **samir@pay2day.co.uk**

Include:
- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Any suggested fix

You will receive a response within 2 business days.

## Supported versions

| Branch | Receives security fixes |
|---|---|
| `main` | Yes |
| `dev` | Yes |
| Older branches | No |

## Secrets and credentials

- Never commit API keys, passwords, or tokens — use environment variables
- If a secret is accidentally committed, rotate it immediately and notify the team
- Use `.env` files locally; never push them (ensure `.env` is in `.gitignore`)
