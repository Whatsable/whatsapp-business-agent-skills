<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# AI bots

Read and change AI bots, create or copy one, pick which answers on each number, manage their actions and apps.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `list_ai_bots` | List AI Bots | ai:read | yes | yes | yes |
| `get_ai_bot` | Get AI Bot | ai:read | yes | yes | yes |
| `list_knowledge_files` | List AI Bot Knowledge Files | ai:read | yes | yes | yes |
| `list_ai_bot_files` | List AI Bot Sendable Files | ai:read | yes | yes | yes |
| `create_ai_bot` | Create AI Bot | ai:configure |  |  | yes |
| `update_ai_bot` | Update AI Bot | ai:configure |  |  | yes |
| `duplicate_ai_bot` | Duplicate AI Bot | ai:configure |  |  | yes |
| `delete_ai_bot` | Delete AI Bot | ai:configure |  |  | yes |
| `assign_ai_bot_to_number` | Assign AI Bot to Number | ai:write |  | yes | yes |
| `read_ai_bot_text` | Read AI Bot Text | ai:read | yes | yes | yes |
| `list_ai_bot_actions` | List AI Bot Actions | ai:read | yes | yes | yes |
| `list_app_connections` | List App Connections | ai:read | yes | yes | yes |
| `add_ai_bot_app_action` | Add AI Bot App Action | ai:configure |  |  | yes |
| `update_ai_bot_app_action` | Update AI Bot App Action | ai:configure |  |  | yes |
| `remove_ai_bot_app_action` | Remove AI Bot App Action | ai:configure |  |  | yes |
| `list_app_capabilities` | List App Capabilities | ai:read | yes | yes | yes |
| `list_ai_bot_app_setups` | List AI Bot App Setups | ai:read | yes | yes | yes |
| `set_ai_bot_app_setup` | Set AI Bot App Setup | ai:configure |  |  | yes |
| `remove_ai_bot_app_setup` | Remove AI Bot App Setup | ai:configure |  |  | yes |
| `create_app_connect_link` | Create App Connect Link | ai:configure |  |  | yes |

## `list_ai_bots`

The AI bots, newest first: name, status (a `draft` answers no one) and the numbers each answers by default. get_ai_bot reads one bot's settings and the `updated_at` update_ai_bot needs.

Reads only. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `limit` | integer |  |  |
| `cursor` | string |  |  |

## `get_ai_bot`

Read one AI bot's configuration; a long text shows its start and points to read_ai_bot_text. Its `updated_at` is the `version` update_ai_bot needs.

Reads only. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |

## `list_knowledge_files`

Documents an AI bot knows, each `processing`, `ready` or `failed`. The bot reads them; customers never get them.

Reads only. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The bot id. |
| `limit` | integer |  |  |
| `cursor` | string |  |  |

## `list_ai_bot_files`

The files an AI bot may send to customers, each with the description it picks it by and whether it is `active`.

Reads only. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The bot id. |
| `limit` | integer |  |  |
| `cursor` | string |  |  |

## `create_ai_bot`

Creates an AI bot. It is a `draft` that answers no one unless `status` says otherwise. It answers on a number after assign_ai_bot_to_number.

Acts once per call. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes | Unique in the organization, ignoring case and accents. |
| `mission` | string | yes | The business, what it sells, and what a conversation should achieve, in a sentence or two. Rules go in `instructions`; facts, prices and hours in `knowledge`. |
| `tone` | string | yes | How the bot speaks. |
| `instructions` | string | yes | Rules for how the bot replies: what to do, what to avoid, how to handle a case. Facts go in `knowledge`, the purpose in `mission`. |
| `knowledge` | value |  | Facts the bot may tell customers: products, prices, policies, opening hours, here or in an uploaded knowledge file. Rules go in `instructions`. |
| `status` | "draft" or "active" or "archived" |  | `draft` answers no one. Only an `archived` bot can be deleted. |
| `time_zone` | string |  | IANA name; quiet hours use it. |
| `debounce_seconds` | integer |  | Wait for more messages before answering. |
| `reply_message_mode` | "single" or "multiple" |  | `single`: one message per reply. `multiple`: as many as the bot chooses. |
| `handoff_keywords` | array of string |  | Words that hand a chat to a person. |
| `handoff_instructions` | value |  | When the bot hands the chat to a person. Not sent to the customer. |
| `notify_on_handoff` | boolean |  | Stored only: no notification is sent yet. |
| `flag_unverified_figures` | boolean |  | When false, a missing price, amount or date is not flagged. The message is still sent. |
| `resume_policy` | "never" or "new_session" or "timer" |  | After a takeover: `never`, `new_session` (the customer writes after the window closed) or `timer`. |
| `resume_after_seconds` | value |  | Required with `resume_policy: "timer"`. |
| `label_permissions` | object |  | Labels the bot may add or remove. |
| `proactive` | object |  | Follow-ups when a customer goes quiet. |
| `collect_contact_details` | object |  | The website chat widget's contact-capture ask. Relevant only on a bot answering that widget. |

## `update_ai_bot`

Changes an existing AI bot: its name, mission, tone, instructions, knowledge, status (`active` answers customers, `draft` no one) or any other setting. Omitted fields stay, also inside `label_permissions` and `proactive`. A text or list sent replaces the stored one whole: read a long text in full with read_ai_bot_text before rewriting it. `knowledge_append` and `instructions_append` add to the end without reading it, after a blank line, and not with the field itself. Pass get_ai_bot's `updated_at` as `version`. An `active` bot's change reaches customers on its next reply. A version conflict if the bot changed since.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `version` | string | yes | The bot's `updated_at`, exactly as get_ai_bot returned it. |
| `name` | string |  | Unique in the organization, ignoring case and accents. |
| `mission` | string |  | The business, what it sells, and what a conversation should achieve, in a sentence or two. Rules go in `instructions`; facts, prices and hours in `knowledge`. |
| `tone` | string |  | How the bot speaks. |
| `instructions` | string |  | Rules for how the bot replies: what to do, what to avoid, how to handle a case. Facts go in `knowledge`, the purpose in `mission`. |
| `knowledge` | value |  | Facts the bot may tell customers: products, prices, policies, opening hours, here or in an uploaded knowledge file. Rules go in `instructions`. |
| `status` | "draft" or "active" or "archived" |  | `draft` answers no one. Only an `archived` bot can be deleted. |
| `time_zone` | string |  | IANA name; quiet hours use it. |
| `debounce_seconds` | integer |  | Wait for more messages before answering. |
| `reply_message_mode` | "single" or "multiple" |  | `single`: one message per reply. `multiple`: as many as the bot chooses. |
| `handoff_keywords` | array of string |  | Words that hand a chat to a person. |
| `handoff_instructions` | value |  | When the bot hands the chat to a person. Not sent to the customer. |
| `notify_on_handoff` | boolean |  | Stored only: no notification is sent yet. |
| `flag_unverified_figures` | boolean |  | When false, a missing price, amount or date is not flagged. The message is still sent. |
| `resume_policy` | "never" or "new_session" or "timer" |  | After a takeover: `never`, `new_session` (the customer writes after the window closed) or `timer`. |
| `resume_after_seconds` | value |  | Required with `resume_policy: "timer"`. |
| `label_permissions` | object |  | Labels the bot may add or remove. |
| `proactive` | object |  | Follow-ups when a customer goes quiet. |
| `collect_contact_details` | object |  | The website chat widget's contact-capture ask. Relevant only on a bot answering that widget. |
| `knowledge_append` | string |  |  |
| `instructions_append` | string |  |  |

## `duplicate_ai_bot`

Copies an AI bot, its configuration and its files into a new `draft` on no number.

Acts once per call. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The bot to copy. |

## `delete_ai_bot`

Delete an AI bot and take it off every number and conversation. Only an `archived` bot can be deleted (update_ai_bot with `status: "archived"`). It cannot be undone.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |

## `assign_ai_bot_to_number`

Sets the AI bot for a number's conversations. `bot_id: null` leaves no default bot. A conversation with a bot of its own keeps it; an `archived` bot cannot be assigned. For one conversation: set_conversation_ai.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The number id. |
| `bot_id` | value | yes |  |

## `read_ai_bot_text`

Read a long text of an AI bot in full, page by page: send each page's `next_offset` as `offset` and the first page's `updated_at` as `version`, which update_ai_bot also takes.

Reads only. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `field` | "mission" or "instructions" or "knowledge" or "handoff_instructions" or "label_instructions" or "proactive_instructions" or "collect_contact_instructions" | yes |  |
| `offset` | integer |  |  |
| `limit` | integer |  | Characters. |
| `version` | string |  | The first page's `updated_at`; a later page is refused if the bot changed. |

## `list_ai_bot_actions`

The actions an AI bot may run in other systems (HTTP requests and app actions), and the inputs it fills in.

Reads only. It needs AI agents and AI agent actions in the plan: Work, Growth, Pro, Agency and the 7-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |

## `list_app_connections`

The app accounts (Google Calendar, HubSpot, Slack...) the organization connected for its AI agents.

Reads only. It needs AI agents and AI agent actions in the plan: Work, Growth, Pro, Agency and the 7-day trial.

No parameters.

## `add_ai_bot_app_action`

Give an AI agent an action of a connected app. Each required input goes in fixed or agent_inputs.

Acts once per call. It needs AI agents and AI agent actions in the plan: Work, Growth, Pro, Agency and the 7-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `name` | string | yes |  |
| `description` | string | yes | When the agent runs it. |
| `read_only` | boolean |  | A lookup: it only reads. |
| `app` | string | yes |  |
| `account_id` | string | yes | From list_app_connections. |
| `component_key` | string | yes | e.g. google_calendar-create-event. |
| `fixed` | object |  | Inputs you choose: {"name": {"value": ...}}. |
| `agent_inputs` | array of string |  | Inputs the agent fills. |

## `update_ai_bot_app_action`

Change an app action of an AI agent. fixed and agent_inputs change together.

Changes or deletes data: it cannot be undone. It needs AI agents and AI agent actions in the plan: Work, Growth, Pro, Agency and the 7-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `action_id` | string | yes |  |
| `name` | string |  |  |
| `description` | string |  |  |
| `read_only` | boolean |  |  |
| `account_id` | string |  |  |
| `fixed` | object |  |  |
| `agent_inputs` | array of string |  |  |

## `remove_ai_bot_app_action`

Remove an app action from an AI agent. An action no other agent holds is deleted.

Changes or deletes data: it cannot be undone. It needs AI agents and AI agent actions in the plan: Work, Growth, Pro, Agency and the 7-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `action_id` | string | yes |  |

## `list_app_capabilities`

What an AI agent can do in each app (Google Calendar, Slack, HubSpot), and the question each app asks.

Reads only. It needs AI agents and AI agent actions in the plan: Work, Growth, Pro, Agency and the 7-day trial.

No parameters.

## `list_ai_bot_app_setups`

The app capabilities an AI agent has switched on, one setup per connected account. Disabled: its app was removed at trial end; reconnect it with create_app_connect_link.

Reads only. It needs AI agents and AI agent actions in the plan: Work, Growth, Pro, Agency and the 7-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |

## `set_ai_bot_app_setup`

Set an AI agent's capabilities for a connected account. Replaces its setup: one left out is off.

Changes or deletes data: it cannot be undone. It needs AI agents and AI agent actions in the plan: Work, Growth, Pro, Agency and the 7-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `account_id` | string | yes | From list_app_connections. |
| `answers` | object |  | The app's question, by key. |
| `instructions` | string |  |  |
| `capabilities` | array of "google_calendar.check_availability" or "google_calendar.book" or "google_calendar.manage" or "slack.alert_team" or "hubspot.save_lead" or "hubspot.add_note" | yes | Ids from list_app_capabilities. |
| `settings` | value |  | Calendar only: hours (end exclusive), ISO weekdays, minutes. Omitted: 9-18, Mon-Fri, 30. |

## `remove_ai_bot_app_setup`

Switch off every capability of a connected account for an AI agent. The account stays connected.

Changes or deletes data: it cannot be undone. It needs AI agents and AI agent actions in the plan: Work, Growth, Pro, Agency and the 7-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `account_id` | string | yes |  |

## `create_app_connect_link`

Link to connect an app account for AI agents. The user logs in to the app in a browser; then list_app_connections shows it and set_ai_bot_app_setup attaches it. An account above the plan's included count (get_setup_status) costs USD 4 a month, charged at connect.

Acts once per call. It needs AI agents and AI agent actions in the plan: Work, Growth, Pro, Agency and the 7-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `app` | string | yes | App slug, e.g. google_calendar. |

Docs: https://docs.whatsable.app/mcp#ai-bots
