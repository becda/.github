# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in any Becda repository, API endpoint or integration, please report it responsibly to **support@becda.com** instead of opening a public issue.

- We acknowledge reports promptly and coordinate remediation before public disclosure.
- Please do **not** include real customer invoice content, tax IDs (VKN/TCKN), IBANs or live API keys in bug reports.

## Architecture & Privacy Highlights

- **No external LLM in the decision path:** Decision requests are processed deterministically on CPU and never sent to third-party AI model providers.
- **API keys:** Stored exclusively as one-way SHA-256 hashes and shown once upon creation. Read-only keys (`becda_ro_...`) are enforced server-side (403 on write endpoints).
- **Transport & Logging:** TLS with HSTS (`Strict-Transport-Security: max-age=31536000; includeSubDomains`), zero HTTP access logs, zero request-body logging.
- **Full 1-Page Security Architecture Summary:** [https://becda.com/guvenlik](https://becda.com/guvenlik)
