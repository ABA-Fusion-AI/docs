---
node_id: nodemailer
title: Nodemailer
description: Send plain-text or HTML email through an SMTP server.
category: Communication / Email
language: en
last_updated: "2026-12-01"
author: Fusion Team
tags: [email, smtp, nodemailer]
related_nodes: [smtp]
---

<!-- SECTION: overview -->
# Nodemailer

Send an email through your SMTP provider when a workflow reaches this action. Use it to deliver a report, notify a team, or reply to an earlier message.
<!-- /SECTION: overview -->

<!-- SECTION: configuration -->
## Configuration

| Field | How to use it |
| --- | --- |
| `host`, `port` | Enter the SMTP hostname and an optional integer port from 1 to 65535. The default port is 465 with implicit TLS and 587 otherwise. |
| `secure` | Enable for TLS from the start of the connection. Port 465 enables this by default. |
| `ignoreTLS` | Defaults to false so the connection can upgrade using STARTTLS. Enabling this on a connection that starts without TLS leaves it unencrypted. |
| `authEnabled`, `user`, `pass` | Authentication is enabled by default and requires a username and password. Disable it for a relay that accepts unauthenticated mail. |
| `from` | Enter the sender address, optionally with a display name such as `Reports <reports@example.com>`. |
| `to`, `cc`, `bcc` | Add one address per list item. Supply at least one recipient across the three lists. Use Bcc for private copies. |
| `subject`, `text`, `html` | Set the subject and message body. Supply both body fields to send plain-text and HTML versions together. |
| `inReplyTo` | For replies, enter the original email’s Message-ID, including its angle brackets. |
<!-- /SECTION: configuration -->

<!-- SECTION: inputs-outputs -->
## Inputs and outputs

An incoming workflow event triggers one send. The success output contains `success`, `messageId`, the SMTP server’s `response`, and the `accepted` and `rejected` recipient lists. Check both lists when sending to multiple recipients. A send failure follows the error output.
<!-- /SECTION: inputs-outputs -->

<!-- SECTION: workflow-example -->
## Send a test email

Set your SMTP connection, sender and recipient on Nodemailer. Enter a subject and plain-text body, then run the manual trigger. Inspect the success output for the recipient address in `accepted`.

```fusion-workflow
src: example.workflow.json
title: Send a test email
```
<!-- /SECTION: workflow-example -->

<!-- SECTION: related -->
## Related

- [SMTP Send Email](/docs/smtp)
<!-- /SECTION: related -->
