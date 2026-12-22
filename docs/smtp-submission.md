# SMTP submission beta

Use this setup when SendHQ has enabled SMTP submission for your deployment and supplied a listener hostname. The native HTTPS API is available at `https://app.sendhq.app/api/emails`.

| Setting | Value |
| --- | --- |
| Host | Hostname supplied by SendHQ |
| Port | 465 by default |
| Connection | Implicit TLS, with certificate validation |
| Username | Any nonempty value, such as `sendhq` |
| Password | A live SendHQ API key with `send` scope |

Use a verified From mailbox and put the same mailbox in the envelope sender. The listener accepts up to ten distinct envelope recipients and 256 KiB per message, including text, HTML and text/HTML multipart alternatives. Use the native HTTP API for supported attachments. Sandbox keys work over the native HTTP API. SMTP success means the message was queued. Check delivery in the dashboard.

```python
import os
import smtplib
import ssl
from email.message import EmailMessage

message = EmailMessage()
message["From"] = os.environ["SENDHQ_FROM"]
message["To"] = os.environ["SENDHQ_TO"]
message["Subject"] = "SMTP submission check"
message["X-SendHQ-Idempotency-Key"] = "smtp-check-001"
message.set_content("A controlled SMTP submission.")

with smtplib.SMTP_SSL(os.environ["SENDHQ_SMTP_HOST"], 465,
                      context=ssl.create_default_context()) as smtp:
    smtp.login("sendhq", os.environ["SENDHQ_API_KEY"])
    smtp.send_message(message)
```

Use an inbox you control for a test. Keep the key in server-side secret storage. Repeat the same message and idempotency key for an identical retry. Ask [support](mailto:contact@sendhq.app) for beta availability.
