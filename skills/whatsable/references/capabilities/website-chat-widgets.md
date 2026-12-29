<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Website chat widgets

Create, pause or resume a website chat widget and change its settings: websites, AI bot, look, texts, contact details, visitor files, ratings.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `list_web_widgets` | List Website Chat Widgets | ai:read | yes | yes | yes |
| `get_web_widget` | Get Website Chat Widget | ai:read | yes | yes | yes |
| `create_web_widget` | Create Website Chat Widget | ai:configure |  |  | yes |
| `update_web_widget` | Update Website Chat Widget | ai:configure |  |  | yes |

## `list_web_widgets`

The website chat widgets, newest first: name, status, websites and AI agent. get_web_widget reads the settings.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `limit` | integer |  |  |
| `cursor` | string |  |  |

## `get_web_widget`

Every setting of one website chat widget. Its `updated_at` is the `version` update_web_widget needs.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |

## `create_web_widget`

Creates an active website chat widget with the usual settings; update_web_widget changes them. The person copies its embed code in Whatsable, under Channels.

Acts once per call.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes | Visitors see it while appearance.display_name is null. |
| `allowed_origins` | array of string | yes | Websites that may show it, each scheme://host. |
| `ai_bot_id` | value |  | Answers its chats, open ones too. Null: none. |

## `update_web_widget`

Changes only the settings sent, inside `appearance` and its `texts` too; a list is replaced whole and null clears a text. `status: "paused"` takes the widget off the website and closes open chats. Pass get_web_widget's `updated_at` as `version`. A version conflict if it changed since.

Changes or deletes data: it cannot be undone.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `version` | string | yes | The widget's `updated_at`, exactly as get_web_widget returned it. |
| `name` | string |  | Visitors see it while appearance.display_name is null. |
| `ai_bot_id` | value |  | Answers its chats, open ones too. Null: none. |
| `allowed_origins` | array of string |  | Websites that may show it, each scheme://host. |
| `ai_budget_monthly_cents` | integer |  | US cents of AI per month; 0 stops the AI here. |
| `ai_conversation_cap_cents` | integer |  | US cents of AI per conversation; 0 hands every chat to the team. |
| `teaser_enabled` | boolean |  | The greeting pops up beside the closed chat button. |
| `teaser_delay_seconds` | integer |  |  |
| `teaser_on_mobile` | boolean |  |  |
| `tracking_enabled` | boolean |  | The inbox shows the pages a visitor views, their source, device and country. |
| `ghost_typing_enabled` | boolean |  | The inbox shows what a visitor types before sending. |
| `visitor_files_enabled` | boolean |  | Visitors can send files. |
| `capture_mode` | "required_at_start" or "subtle" or "never" or "before_handover" |  | When it asks for contact details; `subtle`: when the AI agent asks; `before_handover`: when it hands over and nobody can answer. Any but `never` needs a phone or an email. |
| `capture_phone` | "off" or "optional" or "required" |  |  |
| `capture_email` | "off" or "optional" or "required" |  |  |
| `capture_name` | boolean |  |  |
| `verify_email` | boolean |  | A typed email is checked with a code. |
| `logged_in_check` | "off" or "on" or "required" |  | The website signs its logged-in visitors. `required`: no typed contact details; anyone can still chat. |
| `rating_enabled` | boolean |  | Ask visitors to rate the conversation. |
| `rating_quiet_minutes` | integer |  |  |
| `rating_after_handover` | "wait_quiet" or "immediately" or "never" |  | When a teammate hands back to the AI. `never`: ignores it; still asks once the chat is quiet. |
| `rating_audience` | "all" or "human_handled" |  |  |
| `rating_comment` | "off" or "optional" |  |  |
| `rating_question` | value |  | Null: the usual wording. |
| `whatsapp_follow_up_number_id` | value |  | The number (list_numbers) that follows up visitors who verified a phone and agreed. |
| `whatsapp_button_number_id` | value |  | The number (list_numbers) its WhatsApp button opens; null hides it. |
| `whatsapp_button_phone` | value |  | A number typed with + and country code; its messages do not reach the inbox. Replaces whatsapp_button_number_id. |
| `ai_visitor_data` | "trusted" or "chosen" |  | What the AI reads of the data the website sends: `trusted`: signed fields; `chosen`: ai_visitor_data_fields, signed or not. |
| `ai_visitor_data_fields` | array of string |  |  |
| `private_visitor_data_fields` | array of string |  | Never given to the AI. |
| `site_search_param` | value |  | The URL parameter of the website's search, besides q, s, search and query. |
| `status` | "active" or "paused" |  |  |
| `appearance` | object |  |  |

Docs: https://docs.whatsable.app/mcp#website-chat-widgets
