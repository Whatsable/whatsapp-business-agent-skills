<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Webhooks

A webhook sends each new WhatsApp message to a URL as it happens: message.received for a message a customer sends, message.sent for one the business sends. Each delivery carries the message as get_message reads it, with its text and the customer's number. A webhook for messages of another channel is added in Whatsable, under Settings > Webhooks.

Webhooks need a plan that includes them: Pro, Agency or the free trial. On another plan the webhook tools are refused.

A webhook created here signs each delivery. The X-Notifyer-Signature-256 header holds sha256= and an HMAC-SHA256, keyed with the webhook's signing secret, of the X-Notifyer-Timestamp header, a dot and the raw body. The secret is shown once, when the webhook is created; a lost one means deleting the webhook and creating it again. A webhook made in the Whatsable console signs only when its Sign requests switch was on.

A photo, video, audio or document comes as a link valid for 24 hours, so an app that downloads it a step later still can.

A pause can hold message.received while the team is answering: set in minutes, it skips the messages of a chat where a person replied within that time.

Outside the answer that created it, a webhook's URL is shown masked, because a URL can itself grant access. The person can see and remove every webhook of the organization signed in to Whatsable, under Settings > Webhooks, including those the Make, Zapier and n8n apps created.

Docs: https://docs.whatsable.app/mcp/concepts#how-webhooks-work
