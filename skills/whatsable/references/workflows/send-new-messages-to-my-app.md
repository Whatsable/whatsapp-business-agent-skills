<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Send new messages to my app

**Goal:** Send each new message to an app as it happens.

**People ask:** "Send our new WhatsApp messages to my CRM." · "Is my webhook still working?" · "Stop sending our messages to the old CRM."

**Access needed:** Full access. Read only can run steps 1 to 2. Send and read can run steps 1 to 2.

**Tools:** `list_numbers`, `create_webhook`, `test_webhook`, `list_webhooks`, `get_webhook`, `update_webhook`, `delete_webhook`

## Steps

1. Confirm the URL with the person: every matching message, with its text and the customer's number, will be sent there. Ask which messages they want: message.received for those customers send, message.sent for those the business sends, or both.
2. Ask whether it is for one number or every number; list_numbers shows them. Every number, now and later, needs a connection on every number.
3. Create it with create_webhook. Give the person the signing secret from the answer: it is shown only this once, and their app uses it to check that each delivery came from Whatsable.
4. Check it with test_webhook, which sends one test request, signed like the deliveries, and reports the status the URL answered.
5. Later, list_webhooks and get_webhook show each webhook and whether it is active; a disabled one says why. update_webhook changes its messages, number, pause or status, but not its URL.
6. To move a webhook to a new URL or stop it for good, create the new one if needed, then confirm with the person and remove the old one with delete_webhook.

Docs: https://docs.whatsable.app/mcp/workflows#send-new-messages-to-my-app
