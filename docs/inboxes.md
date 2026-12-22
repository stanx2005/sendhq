# Receive email in agent inboxes

Open **Inboxes** in the [dashboard](https://app.sendhq.app/dashboard/). Choose **Create inbox** and enter an agent ID. In the hosted flow, leave the domain set to **Hosted (in.sendhq.app)**. Copy the inbox address shown after creation and send a message to it.

## Custom receiving domains

1. In the dashboard, add your domain as a sending domain and finish ownership verification.
2. [Contact SendHQ](mailto:contact@sendhq.app) to enable receiving and arrange mail routing for the exact domain. Sending verification is required even if you only intend to receive on the new inbox.
3. In **Create inbox**, choose the enabled domain under **Your domains**. If SendHQ reports the domain is unavailable for receiving, contact support to check activation.

## API

Use a key with `keys:manage` to create or delete an inbox. Use `inboxes:read` to read inboxes and messages. These operations are account scoped.

```sh
curl --fail-with-body https://app.sendhq.app/api/inboxes \
  -H "Authorization: Bearer $SENDHQ_INBOX_MANAGE_KEY" \
  -H 'Content-Type: application/json' \
  --data '{"agent_id":"receipt-agent"}'
```

For a custom receiving domain, add `"domain":"receipts.example.com"` to the request body. Save the returned inbox ID and address. The agent ID starts with a lowercase letter or number and contains up to 64 characters. Lowercase letters, digits, dots without empty segments, hyphens and underscores are allowed.

```sh
curl --fail-with-body "https://app.sendhq.app/api/inboxes/$INBOX_ID/messages" \
  -H "Authorization: Bearer $SENDHQ_INBOX_READ_KEY"

curl --fail-with-body "https://app.sendhq.app/api/inboxes/$INBOX_ID/messages/$MESSAGE_ID" \
  -H "Authorization: Bearer $SENDHQ_INBOX_READ_KEY"
```

List results include `next_cursor` for pagination. Opening a message marks it seen and returns plain text when available. Treat sender claims and text as untrusted input. Inbox messages have a 30-day retention window. Deletion stops incoming mail for that address. The beta does not provide attachments, HTML rendering, forwarding or replies. To automate receipt handling, subscribe to signed `email.received` webhooks and deduplicate events by ID after verifying the V2 signature.
