<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# AI bot actions and apps

The HTTP requests and app actions an AI bot runs in other systems, and the apps it uses.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `list_ai_bot_actions` | List AI Bot Actions | ai:read | yes | yes | yes |
| `add_ai_bot_http_action` | Add AI Bot HTTP Action | ai:configure |  |  | yes |
| `update_ai_bot_http_action` | Update AI Bot HTTP Action | ai:configure |  |  | yes |
| `remove_ai_bot_http_action` | Remove AI Bot HTTP Action | ai:configure |  |  | yes |
| `list_app_connections` | List App Connections | ai:read | yes | yes | yes |
| `add_ai_bot_app_action` | Add AI Bot App Action | ai:configure |  |  | yes |
| `update_ai_bot_app_action` | Update AI Bot App Action | ai:configure |  |  | yes |
| `remove_ai_bot_app_action` | Remove AI Bot App Action | ai:configure |  |  | yes |
| `list_app_capabilities` | List App Capabilities | ai:read | yes | yes | yes |
| `list_ai_bot_app_setups` | List AI Bot App Setups | ai:read | yes | yes | yes |
| `set_ai_bot_app_setup` | Set AI Bot App Setup | ai:configure |  |  | yes |
| `remove_ai_bot_app_setup` | Remove AI Bot App Setup | ai:configure |  |  | yes |
| `create_app_connect_link` | Create App Connect Link | ai:configure |  |  | yes |

## `list_ai_bot_actions`

The actions an AI bot may run in other systems (HTTP requests and app actions), and the inputs it fills in.

Reads only. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |

## `add_ai_bot_http_action`

Give an AI agent an HTTP request it can run, such as a webhook, with inputs it fills from the chat.

Acts once per call. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `name` | string | yes |  |
| `description` | string | yes | When the agent runs it. |
| `method` | "GET" or "POST" or "PUT" or "PATCH" | yes |  |
| `url` | string | yes | The whole https URL. Only its host is read back. |
| `read_only` | boolean |  | A lookup: a GET that only reads. |
| `auth_header_name` | value |  | e.g. Authorization. |
| `auth_secret` | value |  | Sent in that header. Write-only: stored encrypted, never read back. |
| `inputs` | array of object |  | Filled by the agent: a GET sends them as its query, else as JSON. |

## `update_ai_bot_http_action`

Change an HTTP action of an AI agent. A field left out keeps its value, the credential too.

Changes or deletes data: it cannot be undone. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `action_id` | string | yes |  |
| `name` | string |  |  |
| `description` | string |  |  |
| `method` | "GET" or "POST" or "PUT" or "PATCH" |  |  |
| `read_only` | boolean |  |  |
| `url` | string |  | The whole URL; only its host is shown. Another host drops the credential unless resent. |
| `auth_header_name` | value |  |  |
| `auth_secret` | value |  | Write-only, never read back. Sent with auth_header_name; both null remove it. |
| `inputs` | array of object |  | Replaces every input. |

## `remove_ai_bot_http_action`

Remove an HTTP action from an AI agent. An action no other agent holds is deleted.

Changes or deletes data: it cannot be undone. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `action_id` | string | yes |  |

## `list_app_connections`

The app accounts (Google Calendar, HubSpot, Slack...) the organization connected for its AI agents.

Reads only. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

No parameters.

## `add_ai_bot_app_action`

Give an AI agent an action of a connected app. Each required input goes in fixed or agent_inputs.

Acts once per call. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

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

Changes or deletes data: it cannot be undone. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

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

Changes or deletes data: it cannot be undone. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `action_id` | string | yes |  |

## `list_app_capabilities`

What an AI agent can do in each app (Google Calendar, Slack, HubSpot), and the question each app asks.

Reads only. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

No parameters.

## `list_ai_bot_app_setups`

The app capabilities an AI agent has switched on, one setup per connected account. Disabled: its app was removed at trial end; reconnect it with create_app_connect_link.

Reads only. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |

## `set_ai_bot_app_setup`

Set an AI agent's capabilities for a connected account. Replaces its setup: one left out is off.

Changes or deletes data: it cannot be undone. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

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

Changes or deletes data: it cannot be undone. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `account_id` | string | yes |  |

## `create_app_connect_link`

Link to connect an app account for AI agents. The user logs in to the app in a browser; then list_app_connections shows it and set_ai_bot_app_setup attaches it. An account above the plan's included count (get_setup_status) costs USD 4 a month, charged at connect.

Acts once per call. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `app` | string | yes | App slug, e.g. google_calendar. |

Docs: https://docs.whatsable.app/mcp#ai-bot-actions
