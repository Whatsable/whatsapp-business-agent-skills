<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Plans and features

What each plan includes, from the plan rules the app and the API enforce. Prices are not listed here: they change, and the plans page has them. Read the account's own plan with `get_account` or `get_setup_status`; a tool call outside the plan answers `feature_not_in_plan`.

| Feature | What it does | Plus | Pro | Agency | 14-day trial | Free plan |
|---|---|---|---|---|---|---|
| the inbox | Read and answer every WhatsApp chat in one place, with your team. | yes | yes | yes | yes |  |
| templates | Create WhatsApp message templates and send them to Meta for approval. | yes | yes | yes | yes | yes |
| broadcasts | Send one template to many contacts at once, now or at a set time. | yes | yes | yes | yes | yes |
| Pipedrive | See and answer WhatsApp chats inside Pipedrive, next to your deals and people. |  | yes | yes | yes |  |
| Monday.com | See and answer WhatsApp chats inside your monday.com boards. |  | yes | yes | yes |  |
| AI agents | Let an AI agent answer your customers on WhatsApp, day and night. | yes | yes | yes | yes | yes |
| integrations | Connect WhatsApp to your other tools with API keys, webhooks, n8n, Make and Zapier. |  | yes | yes | yes |  |
| analytics | See how many chats you get, how fast your team answers, and what your messages achieve. | yes | yes | yes | yes | yes |
| team members | Invite teammates to answer chats with you, each with their own access. | yes | yes | yes | yes |  |
| audio transcription | Read voice messages as text, written out for you automatically. | yes | yes | yes | yes |  |
| the MCP server | Let Claude, ChatGPT or another AI app read and answer your WhatsApp messages. | yes | yes | yes | yes | yes |
| scheduled messages | Schedule a message for later, and send it only if the customer has not replied. | yes | yes | yes | yes | yes |
| AI agent actions | Let your AI agent run actions in your other tools, and choose a date to write to a customer again. |  | yes | yes | yes |  |

The Free plan, after the trial: 1 number, 50 people a month, and 30 days of history in the reads and analytics.

## What each tool needs in the plan

Every tool needs the MCP server. Besides it:

- **templates**: `list_templates`, `get_template`, `create_template`, `delete_template`
- **broadcasts**: `list_broadcasts`, `get_broadcast`, `list_broadcast_recipients`, `create_broadcast`, `cancel_broadcast`, `set_broadcast_status`
- **Pipedrive**: `search_pipedrive`, `get_conversation_pipedrive`, `link_conversation_pipedrive`, `unlink_conversation_pipedrive`, `create_conversation_pipedrive_person`, `create_conversation_pipedrive_deal`, `create_conversation_pipedrive_lead`, `get_pipedrive`, `update_pipedrive`
- **Monday.com**: `get_monday`, `get_monday_options`, `update_monday`
- **AI agents**: `set_conversation_ai`, `list_ai_bots`, `get_ai_bot`, `list_knowledge_files`, `list_ai_bot_files`, `create_ai_bot`, `update_ai_bot`, `duplicate_ai_bot`, `delete_ai_bot`, `assign_ai_bot_to_number`, `set_contact_follow_ups`, `cancel_ai_retry`, `read_ai_bot_text`, `list_ai_bot_actions`, `get_conversation_wake_up`, `cancel_conversation_wake_up`, `list_contact_memory`, `add_contact_memory`, `delete_contact_memory`, `list_app_connections`, `add_ai_bot_app_action`, `update_ai_bot_app_action`, `remove_ai_bot_app_action`, `list_app_capabilities`, `list_ai_bot_app_setups`, `set_ai_bot_app_setup`, `remove_ai_bot_app_setup`, `create_app_connect_link`, `list_chat_forms`, `get_chat_form`, `create_chat_form`, `update_chat_form`, `delete_chat_form`, `add_ai_bot_chat_form`, `remove_ai_bot_chat_form`, `add_ai_bot_file`, `update_ai_bot_file`, `remove_ai_bot_file`, `add_knowledge_file`, `remove_knowledge_file`, `assign_ai_bot_to_account`, `add_ai_bot_http_action`, `update_ai_bot_http_action`, `remove_ai_bot_http_action`, `test_ai_bot`, `list_ai_bot_ratings`, `get_ai_bot_rating`, `propose_ai_bot_change`, `resolve_ai_bot_proposal`, `list_ai_bot_websites`, `add_ai_bot_website`, `update_ai_bot_website`, `refresh_ai_bot_website`, `remove_ai_bot_website`, `list_ai_bot_website_pages`, `set_ai_bot_website_page`, `get_ai_bot_website_document`, `update_ai_bot_website_document`, `review_ai_bot_website_update`
- **analytics**: `get_message_analytics`, `get_template_analytics`, `get_conversation_analytics`, `get_ai_analytics`, `get_broadcast_analytics`
- **scheduled messages**: `schedule_message`, `list_scheduled_messages`, `get_scheduled_message`, `cancel_scheduled_message`
- **AI agent actions**: `list_ai_bot_actions`, `get_conversation_wake_up`, `cancel_conversation_wake_up`, `list_app_connections`, `add_ai_bot_app_action`, `update_ai_bot_app_action`, `remove_ai_bot_app_action`, `list_app_capabilities`, `list_ai_bot_app_setups`, `set_ai_bot_app_setup`, `remove_ai_bot_app_setup`, `create_app_connect_link`, `add_ai_bot_http_action`, `update_ai_bot_http_action`, `remove_ai_bot_http_action`

Plans: https://docs.whatsable.app/features/plans-bulk-message-pro-agency

The MCP server and the free plans: https://docs.whatsable.app/mcp/plans
