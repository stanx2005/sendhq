# SendHQ

SendHQ is a hosted transactional email API for apps and AI agents.

[Start a trial](https://app.sendhq.app/dashboard/) · [API docs](https://sendhq.app/docs/) · [OpenAPI](https://app.sendhq.app/openapi.json) · [Pricing](https://sendhq.app/pricing/) · [Node SDK on npm](https://www.npmjs.com/package/@send_hq/sdk) · [MCP on Glama](https://glama.ai/mcp/connectors/app.sendhq/sendhq)

![A request goes through SendHQ to the delivery provider, with events returned to your application.](assets/sendhq-workflow.svg)

## What you can do

- **Send email over HTTPS.** Use idempotency keys for retries, schedule a send for a future time, or send to up to 50 recipients in one request. Reusable templates escape variable values in HTML. The native API supports up to five attachments totaling 512 KiB of decoded data for a single recipient, using a Resend-verified sender.
- **Track delivery.** Read delivery, bounce and complaint events and opt in to open and click tracking per HTML email. Permanent bounces and complaints trigger account-level suppression. Bounce protection can pause new sends, and newly verified sending domains start with a warm-up budget.
- **Receive email in agent inboxes.** Create an address on `in.sendhq.app` or use an operator-enabled custom domain. Read plain-text messages in the dashboard or over the API, or subscribe to signed `email.received` events.
- **Move an existing Resend integration.** Point the official Resend SDK at `https://app.sendhq.app/compat/resend` and supply a SendHQ key for supported single-recipient sends, reads and lists. Check the [compatibility matrix](docs/migrate-from-resend.md).
- **Test without delivery.** Sandbox `test_` keys exercise the queue and deterministic webhook fixtures without delivering messages or consuming sending allowance.
- **Submit over SMTP when enabled.** The opt-in beta uses implicit TLS. Ask support about availability and listener details.
- **Connect an agent with MCP.** Scoped keys can send messages, check delivery, list recent messages and templates, check account balance, and diagnose sending-domain DNS. Tool discovery depends on the key’s scopes.
- **Manage webhook delivery.** Use signed V2 webhooks, test events, delivery history and replay for eligible deliveries. Scope API keys to the operations their workload needs.

## Pricing

| Plan | USD | Included sending allowance |
| --- | ---: | --- |
| Trial | $0 for 7 days | 2,000 emails per UTC day, no card |
| Pro | $7/month | 25,000 emails per UTC month |
| Scale | $20/month | 100,000 emails per UTC month |
| Volume | [Get a quote](mailto:contact@sendhq.app) | Custom allowance |

Metered Pro and Scale subscriptions are charged $0.50 per started 1,000 extra sends. See [pricing and allowances](https://sendhq.app/pricing/) for terms.

## Quickstart

In the [dashboard](https://app.sendhq.app/dashboard/), verify a sending domain and create a send-scoped API key. Keep the key server-side. Replace the example sender and recipient before running either example.

```sh
curl --fail-with-body https://app.sendhq.app/api/emails \
  -H "Authorization: Bearer $SENDHQ_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: order-123-receipt' \
  --data '{"from":"receipts@example.com","to":"recipient@example.net","subject":"Your receipt","text":"Thanks for your order."}'
```

Install the [Node SDK from npm](https://www.npmjs.com/package/@send_hq/sdk) with `npm install @send_hq/sdk@1.0.0`. It uses the same API and returns the accepted message ID.

```js
import { SendHQ } from "@send_hq/sdk";

const sendhq = new SendHQ({ baseUrl: "https://app.sendhq.app" });
const { id } = await sendhq.send({
  from: "receipts@example.com",
  to: "recipient@example.net",
  subject: "Your receipt",
  text: "Thanks for your order.",
}, { idempotencyKey: "order-123-receipt" });

console.log(id);
```

Use one idempotency key per logical message and reuse it with the same payload on a retry. An accepted receipt means the message was queued. Check delivery in the dashboard or with a read-scoped key.

## Guides

- [Send your first email](docs/quickstart.md)
- [Migrate a Resend integration](docs/migrate-from-resend.md)
- [Test without delivery](docs/test-without-delivery.md)
- [Submit through SMTP](docs/smtp-submission.md)
- [Receive email in agent inboxes](docs/inboxes.md)

| Sending domain DNS | Delivery history |
| --- | --- |
| ![DKIM, SPF and DMARC records for a sending domain.](assets/sendhq-email-dns.svg) | ![The queued, submitted and delivery outcome events in an email timeline.](assets/sendhq-delivery-events.svg) |

![An MCP sending key has the send scope, and an optional read scope grants account read operations.](assets/sendhq-mcp-scopes.svg)

## Repositories

| Repository | Contents |
| --- | --- |
| [sendhq](https://github.com/stanx2005/sendhq) | Product documentation and release notes |
| [sendhq-mcp](https://github.com/stanx2005/sendhq-mcp) | MCP connection setup and examples |
| [sendhq-sdk-node](https://github.com/stanx2005/sendhq-sdk-node) | TypeScript SDK source (1.1.0) |
| [sendhq-cli](https://github.com/stanx2005/sendhq-cli) | CLI source (0.2.0) |
| [sendhq-sdk-python](https://github.com/stanx2005/sendhq-sdk-python) | Python SDK source (0.2.0) |
| [sendhq-sdk-php](https://github.com/stanx2005/sendhq-sdk-php) | PHP SDK source (0.2.0) |
| [@send_hq/sdk on npm](https://www.npmjs.com/package/@send_hq/sdk) | Published Node.js package (1.0.0) |

See the [changelog](CHANGELOG.md) and [security policy](SECURITY.md). The content and documentation in this repository are [MIT licensed](LICENSE). The hosted SendHQ service is proprietary. The MCP examples carry the license in their own repository.
