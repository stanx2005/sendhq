# Migrate a Resend integration

The compatibility base is `https://app.sendhq.app/compat/resend`, without a trailing slash. Verify your sending domain in SendHQ and use a SendHQ key. A sending client needs `send`. A client reading messages needs `read`. Keep credentials on the server.

## Node.js

Use your existing `resend` dependency and supported SDK methods. The official Node SDK reads `RESEND_BASE_URL` and can take your SendHQ key as its API key.

```sh
export RESEND_BASE_URL=https://app.sendhq.app/compat/resend
export RESEND_API_KEY="$SENDHQ_SEND_KEY"
```

```js
import { Resend } from "resend";

const resend = new Resend(process.env.RESEND_API_KEY);
const { data, error } = await resend.emails.send({
  from: process.env.SENDHQ_FROM,
  to: [process.env.SENDHQ_TO],
  subject: "Migration check",
  text: "This message was sent through SendHQ.",
}, { idempotencyKey: "migration-check-001" });

if (error) throw new Error(`${error.name}: ${error.message}`);
console.log(data.id);
```

Use addresses you control in a live canary. The Python Resend SDK uses `RESEND_API_URL` instead. The [web guide](https://sendhq.app/docs/migrate-from-resend/) includes Python and cURL examples.

## Compatibility matrix

| Path on the adapter | Supported behavior |
| --- | --- |
| `POST /emails` | One recipient as a string or one-item array, inline text/HTML, an optional single Reply-To, permitted `X-*` headers and a future ISO 8601 `scheduled_at`. Acceptance and matching replays return 200 with an ID. |
| `GET /emails/{id}` | Read an account-owned message and its `last_event`. |
| `GET /emails` | List messages with `limit` (1–100, default 20) and one of `after` or `before` using a SendHQ email ID. |
| `GET /emails/{id}/events` | SendHQ HTTP extension that lists recorded event types and timestamps. |

Multiple recipients, independent-message batch, CC/BCC, attachments, tags, Resend templates, message updates and cancellation, receiving, account management and Resend webhook formats are outside the adapter contract. Use native SendHQ endpoints for supported alternatives and a receiver that verifies SendHQ V2 signatures.

An accepted response means the message entered the pipeline. Save the ID and check its delivery state. Reuse the same payload and `Idempotency-Key` for a retry within 24 hours. A changed payload returns `409 invalid_idempotent_request`. The adapter uses `{statusCode,name,message}` errors. An unverified sender returns `403 validation_error`. Plan and quota refusals return `429 email_above_quota`. Respect `Retry-After` when it is present.
