# Security Policy

Bloodbox is pre-alpha software. Do not use it in production.

## Reporting a vulnerability

Report security issues privately through GitHub's security advisories for this repository. Do not open a public issue for vulnerabilities. Include the affected version, a minimal reproduction, and impact.

## Data handling

Tapes can contain sensitive data even when redaction is enabled. Use synthetic data in tests and fixtures. Never commit real tapes or secrets; `.gitignore` excludes `.blood/`, `*.tape.jsonl`, and `tapes/`.

Cryptography and TLS in Blood are not audited. Bloodbox v0.1 does not implement custom encryption; it relies on redaction and restrictive file permissions.
