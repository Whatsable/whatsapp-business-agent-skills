<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Webhooks

Send new messages to an app as they happen.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `create_webhook` | Create Webhook | webhooks:manage |  |  | yes |
| `list_webhooks` | List Webhooks | webhooks:manage |  |  | yes |
| `get_webhook` | Get Webhook | webhooks:manage |  |  | yes |
| `update_webhook` | Update Webhook | webhooks:manage |  |  | yes |
| `test_webhook` | Test Webhook | webhooks:manage |  |  | yes |
| `delete_webhook` | Delete Webhook | webhooks:manage |  |  | yes |

## `create_webhook`

Send every new matching WhatsApp message, with its text and the customer's number, to a URL outside Whatsable. The owners and admins get a notice naming this connection. The answer holds the signing secret, shown only this once.

Acts once per call.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `url` | string | yes | Public HTTPS. One URL holds one webhook. |
| `events` | array of "message.received" or "message.sent" | yes |  |
| `number_id` | value |  | Absent or null: every number, which needs a connection on every number; otherwise name one. |
| `pause_after_human_reply_minutes` | value |  | Hold `message.received` while a person replied in that chat within this many minutes. |

## `list_webhooks`

List the webhooks this connection can see, newest first, whoever made them. URLs are masked.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `limit` | integer |  |  |
| `cursor` | string |  |  |

## `get_webhook`

Read one webhook: events, number, format, status and why a disabled one stopped. The URL is masked.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The webhook subscription id. |

## `update_webhook`

Change a webhook's events, number, status or pause; fields left out are kept. The URL cannot be changed: create another and delete this one.

Changes or deletes data: it cannot be undone.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The webhook subscription id. |
| `events` | array of "message.received" or "message.sent" |  | Replaces the message events. |
| `status` | "active" or "disabled" |  | `active` resumes it and starts the failure count over. |
| `pause_after_human_reply_minutes` | value |  | Minutes; null removes the pause. |
| `number_id` | value |  | Absent: unchanged. Null: every number, which needs a connection on every number; otherwise name one. |

## `test_webhook`

Send one test request to a webhook's URL and report the HTTP status it answered, or why there was none.

Acts once per call.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The webhook subscription id. |

## `delete_webhook`

Delete a webhook and its delivery log; it cannot be undone. One a Make, Zapier or n8n scenario made stops that trigger.

Changes or deletes data: it cannot be undone.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The webhook subscription id. |

Docs: https://docs.whatsable.app/mcp#webhooks
