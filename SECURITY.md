# Security Policy

## Supported Branch

Security fixes target `main`.

## Reporting

Do not open public issues for secrets, token leaks, or vulnerabilities. Contact the repository owner directly, or use GitHub private vulnerability reporting if it is enabled.

## Sensitive Files

Never commit:

- `.mcp.json`
- `OPENAI_API_KEY`
- Unity service credentials
- API keys, bearer tokens, private certificates, or local account files
- Unity `Library/`, `Logs/`, and machine-specific settings

## Prototype Safety Notice

This project is not certified maritime equipment. It must not be used for real navigation, vessel control, emergency procedures, or operational decisions.
