# Test email without delivery

Create a sandbox key in the [dashboard](https://app.sendhq.app/dashboard/). A `test_` key uses the native email API and an isolated queue, with no external delivery or sending allowance consumption. Use `send` to submit fixtures and `read` to inspect them.

```sh
curl --fail-with-body https://app.sendhq.app/api/emails \
  -H "Authorization: Bearer $SENDHQ_SANDBOX_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: fixture-success-001' \
  --data '{"from":"test@example.test","to":"success@example.test","subject":"Fixture","text":"No external delivery."}'
```

| Reserved recipient | Expected webhook |
| --- | --- |
| `success@example.test` | `email.delivered` |
| `bounce@example.test` | `email.bounced` |
| `complaint@example.test` | `email.complained` |
| `suppressed@example.test` | `email.suppressed` |

Use `GET /api/emails/{id}` to read the processed fixture and its `sandbox` status. Sandbox sends take one reserved recipient and an inline text or HTML body. Templates, tracking, bulk sends and attachments are unavailable in this workflow.

For fixture webhooks, use a webhook-management key to register a public HTTPS endpoint in sandbox mode (`{"url":"https://example.net/fixtures","mode":"sandbox"}`). Live endpoints receive live events. Fixture event data includes `sandbox: true` and an `outcome`. Verify V2 signatures against the raw bytes, exact request path and query, and timestamp before parsing. Deduplicate by event ID. The [web guide](https://sendhq.app/docs/test-without-delivery/) includes a verification example.
