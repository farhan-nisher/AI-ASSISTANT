# Security Policy

## Reporting a vulnerability
Please **do not** open a public issue. Use GitHub's private vulnerability reporting ("Security" → "Report a vulnerability") with reproduction steps and impact. We aim to acknowledge within 7 days.

In scope: authentication/session bypass, cross-user data access, prompt-injection paths that execute tools without approval, sandbox escapes, SSRF, secret exposure, stored XSS.

## Practices
See [docs/security.md](docs/security.md) for the full model. Highlights:
- Secrets live only in the server environment; `.env` files are git-ignored; CI runs gitleaks.
- External, destructive and financial agent actions are gated in code, never by prompt alone.
- Untrusted code runs only in an isolated, network-less sandbox container.
- Credentials, memories and files are encrypted at rest with a dedicated key.

If you commit a secret by accident: rotate it at the provider immediately, then purge it from history (`git filter-repo`). Deleting the file is not enough.
