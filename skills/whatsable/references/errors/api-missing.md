<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Whatsable API errors: missing resources

A tool that fails answers one of these codes, with its meaning and how to fix it. `insufficient_scope` and `feature_not_in_plan` are access and plan, not a fault: say what is missing. A failed send names Meta's code: read it in the WhatsApp error files.

| Code | HTTP | Meaning | How to fix | Who fixes it | Retry helps |
|---|---|---|---|---|---|
| `number_not_found` | 404 | No number with this id or phone exists in the organization, or this key may not see it. | List the numbers this key may use with GET /v1/numbers and use one of their ids. | The request or the account must change | no |
| `template_not_found` | 404 | No template with this id, or with this name and language, exists on the WhatsApp Business Accounts of this key's numbers. | List templates with GET /v1/templates and send one of their ids, or the exact name and language. | The request or the account must change | no |
| `contact_not_found` | 404 | No contact with this id exists in the organization. A WhatsApp username reaches only a contact who has already written to you. | Check the id with GET /v1/contacts, or address the person by phone number instead of username. | The request or the account must change | no |
| `conversation_not_found` | 404 | No conversation with this id exists, or it is on a number this key may not use. | Check the id, or address the person with `to` instead. A key sees only conversations on its own numbers. | The request or the account must change | no |
| `message_not_found` | 404 | No message with this id exists, or it belongs to a number this key may not see. | Check the id. A key reads only messages on its own numbers. | The request or the account must change | no |
| `label_not_found` | 404 | No label with this id or name exists in the organization. The API never creates a label as a side effect. | List labels with GET /v1/labels, or create the label first with POST /v1/labels. | The request or the account must change | no |
| `media_not_found` | 404 | No media file exists at this link, or the link expired. Media links are valid for 15 minutes. | Read the message again with GET /v1/messages/{id} for a fresh media.url, and download it straight away. | The request or the account must change | no |
| `route_not_found` | 404 | No v1 endpoint answers this method and path. | Check the method and path against the API reference at https://api.whatsable.app/v1/openapi.json. | The request or the account must change | no |
| `scheduled_message_not_found` | 404 | No scheduled message with this id exists, or it is on a number this key may not use. | Check the id with GET /v1/scheduled-messages. A key sees only scheduled messages on its own numbers. | The request or the account must change | no |
| `broadcast_not_found` | 404 | No broadcast with this id exists, or it sends from a number this key may not use. | Check the id with GET /v1/broadcasts. A key sees only broadcasts from its own numbers. | The request or the account must change | no |
| `ai_bot_not_found` | 404 | No AI bot with this id exists in the organization. | List the organization's bots with GET /v1/ai-bots and use one of their ids. | The request or the account must change | no |
| `knowledge_file_not_found` | 404 | This AI bot has no knowledge file with this id. | List the bot's knowledge files with GET /v1/ai-bots/{id}/knowledge-files and use one of their ids. | The request or the account must change | no |
| `ai_bot_file_not_found` | 404 | This AI bot has no sendable file with this id. | List the bot's files with GET /v1/ai-bots/{id}/files and use one of their ids. | The request or the account must change | no |
| `conversation_note_not_found` | 404 | This conversation has no internal note with this id. It may have been deleted already. | Read the conversation's notes with GET /v1/conversations/{id}/timeline?types=note and use one of their ids. | The request or the account must change | no |
| `contact_fact_not_found` | 404 | This contact's memory has no fact with this id. It may have been deleted already, by a person or by the AI bot. | Read the contact's facts with GET /v1/contacts/{id}/memory and use one of their ids. | The request or the account must change | no |
| `ai_bot_action_not_found` | 404 | This AI bot has no action with this id. It may have been removed, or it was never granted to this bot. | Read the bot's actions with GET /v1/ai-bots/{id}/actions and use one of their ids. | The request or the account must change | no |
| `app_connection_not_found` | 404 | The organization has no connected account with this id for this app. | Read the connected accounts with GET /v1/app-connections. Connect a new account in the dashboard, under Settings, Integrations, Apps. | The request or the account must change | no |
| `ai_bot_app_setup_not_found` | 404 | This AI bot has no app setup for this connected account. | Read the bot's app setups with GET /v1/ai-bots/{id}/app-setups and use one of their account_id values. | The request or the account must change | no |
| `inbox_embed_not_found` | 404 | No inbox embed with this id exists in the organization. | List the organization's embeds with GET /v1/inbox-embeds and use an id from that list. | The request or the account must change | no |
| `member_not_found` | 404 | No active team member with this id exists in the organization. | List the team with GET /v1/members and use a member id from it. | The request or the account must change | no |
| `client_not_found` | 404 | No client organization of this agency has this id. An id that exists but belongs to another agency gets the same answer. | Check the id with GET /v1/agency/clients. | The request or the account must change | no |
| `client_api_key_not_found` | 404 | No API key of this client organization has this id. | Check the id with GET /v1/agency/clients/{id}/api-keys, or the key is revoked: a revoked key cannot be rotated; create a new one. | The request or the account must change | no |
| `agency_webhook_not_found` | 404 | No agency webhook of this agency has this id. | Check the id with GET /v1/agency/webhooks. | The request or the account must change | no |
| `chat_form_not_found` | 404 | No website chat form with this id exists in the organization. | List the organization's forms with GET /v1/chat-forms and use one of their ids. | The request or the account must change | no |
| `ai_bot_chat_form_not_found` | 404 | This AI bot is not granted the website chat form with this id. | Read the forms the bot is granted with GET /v1/ai-bots/{id}/chat-forms and use one of their ids. | The request or the account must change | no |

Docs: https://docs.whatsable.app/api/errors
