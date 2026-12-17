<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Access and scopes

A connection holds one access level, chosen when the person approves the AI app, or the scopes of the API key it sends. The server lists every tool, and refuses a call to one that access does not allow: the refusal names the missing permission and links the page where the account owner grants it, and nothing is done. So a refused tool means missing access, not a missing feature: say which permission, and give the link. The server instructions and get_setup_status list the missing permissions before any call. An AI app's access changes on the Connect page, with no reconnect; an API key's never changes, so the owner creates a key with the access needed.

Every connection sees `get_account`, `get_setup_status` and `get_guide`.

| Scope | Tools | Read only | Send and read | Full access |
|---|---|---|---|---|
| `numbers:read` | `list_numbers` | yes | yes | yes |
| `templates:read` | `list_templates`, `get_template` and `get_template_analytics` | yes | yes | yes |
| `templates:write` | `create_template` and `delete_template` |  |  | yes |
| `messages:read` | `list_messages`, `get_message`, `list_conversations`, `get_conversation`, `list_scheduled_messages`, `get_scheduled_message`, `read_conversation`, `get_message_analytics`, `get_conversation_analytics`, `list_saved_replies` and `list_conversation_ratings` | yes | yes | yes |
| `messages:send` | `send_text_message`, `send_template_message`, `send_media_message`, `schedule_message`, `cancel_scheduled_message`, `set_conversation_unread`, `add_conversation_note`, `delete_conversation_note`, `mark_figures_checked`, `upload_media` and `react_to_message` |  | yes | yes |
| `contacts:read` | `find_contacts`, `get_contact`, `list_labels` and `get_web_visitor` | yes | yes | yes |
| `contacts:write` | `create_contact`, `update_contact`, `add_contact_label` and `remove_contact_label` |  | yes | yes |
| `labels:write` | `create_label`, `update_label` and `delete_label` |  |  | yes |
| `broadcasts:read` | `list_broadcasts`, `get_broadcast`, `list_broadcast_recipients` and `get_broadcast_analytics` | yes | yes | yes |
| `broadcasts:write` | `create_broadcast`, `cancel_broadcast` and `set_broadcast_status` |  |  | yes |
| `ai:read` | `list_ai_bots`, `get_ai_bot`, `list_knowledge_files`, `list_ai_bot_files`, `get_ai_analytics`, `read_ai_bot_text`, `list_ai_bot_actions`, `get_conversation_wake_up`, `list_contact_memory`, `list_app_connections`, `list_app_capabilities`, `list_ai_bot_app_setups`, `list_chat_forms` and `get_chat_form` | yes | yes | yes |
| `ai:write` | `set_conversation_ai`, `assign_ai_bot_to_number`, `set_contact_follow_ups`, `cancel_ai_retry`, `cancel_conversation_wake_up`, `add_contact_memory` and `delete_contact_memory` |  | yes | yes |
| `ai:configure` | `create_ai_bot`, `update_ai_bot`, `duplicate_ai_bot`, `delete_ai_bot`, `add_ai_bot_app_action`, `update_ai_bot_app_action`, `remove_ai_bot_app_action`, `set_ai_bot_app_setup`, `remove_ai_bot_app_setup`, `create_app_connect_link`, `create_chat_form`, `update_chat_form`, `delete_chat_form`, `add_ai_bot_chat_form` and `remove_ai_bot_chat_form` |  |  | yes |
| `webhooks:manage` | no tool yet |  |  | yes |
| `members:read` | `list_members` | yes | yes | yes |
| `office_hours:read` | `get_office_hours` | yes | yes | yes |
| `office_hours:write` | `update_office_hours`, `add_away_message_file` and `remove_away_message_file` |  |  | yes |
| Full access only (`*`) | `create_number_connect_link` |  |  | yes |

## Read only

May run 42 of 91 tools. Refused: `send_text_message`, `send_template_message`, `send_media_message`, `create_template`, `create_contact`, `update_contact`, `add_contact_label`, `remove_contact_label`, `create_label`, `update_label`, `delete_label`, `set_conversation_ai`, `schedule_message`, `cancel_scheduled_message`, `create_broadcast`, `cancel_broadcast`, `create_ai_bot`, `update_ai_bot`, `duplicate_ai_bot`, `delete_ai_bot`, `assign_ai_bot_to_number`, `set_contact_follow_ups`, `delete_template`, `set_broadcast_status`, `set_conversation_unread`, `add_conversation_note`, `delete_conversation_note`, `cancel_ai_retry`, `mark_figures_checked`, `upload_media`, `create_number_connect_link`, `react_to_message`, `cancel_conversation_wake_up`, `add_contact_memory`, `delete_contact_memory`, `add_ai_bot_app_action`, `update_ai_bot_app_action`, `remove_ai_bot_app_action`, `set_ai_bot_app_setup`, `remove_ai_bot_app_setup`, `create_app_connect_link`, `create_chat_form`, `update_chat_form`, `delete_chat_form`, `add_ai_bot_chat_form`, `remove_ai_bot_chat_form`, `update_office_hours`, `add_away_message_file`, `remove_away_message_file`.

## Send and read

May run 64 of 91 tools. Refused: `create_template`, `create_label`, `update_label`, `delete_label`, `create_broadcast`, `cancel_broadcast`, `create_ai_bot`, `update_ai_bot`, `duplicate_ai_bot`, `delete_ai_bot`, `delete_template`, `set_broadcast_status`, `create_number_connect_link`, `add_ai_bot_app_action`, `update_ai_bot_app_action`, `remove_ai_bot_app_action`, `set_ai_bot_app_setup`, `remove_ai_bot_app_setup`, `create_app_connect_link`, `create_chat_form`, `update_chat_form`, `delete_chat_form`, `add_ai_bot_chat_form`, `remove_ai_bot_chat_form`, `update_office_hours`, `add_away_message_file`, `remove_away_message_file`.

## Full access

May run 91 of 91 tools. May run every tool.

Docs: https://docs.whatsable.app/mcp/manage-access
