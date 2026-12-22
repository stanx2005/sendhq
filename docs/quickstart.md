# Send your first email

Create an account in the [SendHQ dashboard](https://app.sendhq.app/dashboard/). Add a sending domain, publish the DNS records you are given and wait until the dashboard shows it as verified. Create a server-side API key with the `send` scope.

## API request

Set `SENDHQ_API_KEY` in your environment. Save the message below as `message.json` and replace the sender with an address on your verified domain and the recipient with an inbox you control.

```json
{
  "from": "receipts@example.com",
  "to": "recipient@example.net",
  "subject": "Your receipt",
  "text": "Thanks for your order."
}
```

```sh
curl --fail-with-body https://app.sendhq.app/api/emails \
  -H "Authorization: Bearer $SENDHQ_API_KEY" \
  -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: receipt-order-123' \
  --data-binary @message.json
```

A new submission returns HTTP 202 and an email ID. Save it with the idempotency key. Retry an identical message with that key within 24 hours to receive its existing receipt. Reusing a key for different content returns HTTP 409. A receipt confirms acceptance into the pipeline.

Check status in the dashboard or use `GET /api/emails/{id}` with a read-scoped key. To follow delivery, bounce and complaint events automatically, configure [signed webhooks](https://sendhq.app/security/#verify-signed-webhooks-before-reading-the-event).

## Node.js

Install the [TypeScript SDK](https://www.npmjs.com/package/@send_hq/sdk) with `npm install @send_hq/sdk@1.0.0`. Example for Node.js 20 or later, with `SENDHQ_API_KEY` set on the server:

```js
import { SendHQ } from "@send_hq/sdk";

const mailer = new SendHQ({ baseUrl: "https://app.sendhq.app" });
const { id } = await mailer.send({
  from: "receipts@example.com",
  to: "recipient@example.net",
  subject: "Your receipt",
  text: "Thanks for your order.",
}, { idempotencyKey: "receipt-order-123" });
console.log(id);
```

For an isolated test that never sends mail, follow [Test without delivery](test-without-delivery.md). See the [developer docs](https://sendhq.app/docs/) and [native API specification](https://app.sendhq.app/openapi.json) for other sending options.
