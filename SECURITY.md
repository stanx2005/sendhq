# Security policy

## Report a vulnerability

Email [contact@sendhq.app](mailto:contact@sendhq.app) with the affected surface, impact, and steps to reproduce using accounts and data you control. Include the relevant request IDs and timestamps if available. Redact secrets, API keys and customer data. Report privately before publishing details or opening a public GitHub issue.

## Hosted service protections

- Signup screens disposable email addresses.
- Sign-in codes expire after five failed attempts.
- Sensitive account actions can require step-up verification.
- Dashboard test sends use an allowed recipient list.
- Email header fields reject C0/C1 control characters where applicable.
- API keys are scoped and revocable. Verify V2 signatures before processing outbound webhooks.

See the [SendHQ security guide](https://sendhq.app/security/) for key handling, sender DNS verification and webhook verification.
