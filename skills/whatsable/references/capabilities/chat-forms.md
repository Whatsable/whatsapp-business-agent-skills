<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Website chat forms

Create, change and delete the forms an AI bot shows in the website chat, and choose which bots show each.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `list_chat_forms` | List Chat Forms | ai:read | yes | yes | yes |
| `get_chat_form` | Get Chat Form | ai:read | yes | yes | yes |
| `create_chat_form` | Create Chat Form | ai:configure |  |  | yes |
| `update_chat_form` | Update Chat Form | ai:configure |  |  | yes |
| `delete_chat_form` | Delete Chat Form | ai:configure |  |  | yes |
| `add_ai_bot_chat_form` | Add AI Bot Chat Form | ai:configure |  |  | yes |
| `remove_ai_bot_chat_form` | Remove AI Bot Chat Form | ai:configure |  |  | yes |

## `list_chat_forms`

The website chat forms, newest first: each one's fields and the AI agents (`ai_bot_ids`) that may show it.

Reads only. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `limit` | integer |  |  |
| `cursor` | string |  |  |

## `get_chat_form`

Read one website chat form. Its `updated_at` is the `version` update_chat_form needs.

Reads only. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |

## `create_chat_form`

Creates a form an AI agent can show a website chat visitor. It shows nowhere until add_ai_bot_chat_form grants it.

Acts once per call. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes | Unique in the organization; the visitor never sees it. |
| `title` | string | yes | The heading the visitor sees. |
| `intro` | value |  | Shown under the title. |
| `when_to_use` | value |  | When the AI agent shows it. |
| `fields` | array of object | yes |  |
| `rules` | array of object |  | `at_least_one`: the visitor answers one of `keys`, none of them required. |

## `update_chat_form`

Omitted fields stay; `fields` and `rules` each replace the stored list whole, so send `rules` too when `fields` drops a key a rule names. Pass get_chat_form's `updated_at` as `version`. A version conflict if the form changed since.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `version` | string | yes | The form's `updated_at`, exactly as get_chat_form returned it. |
| `name` | string |  | Unique in the organization; the visitor never sees it. |
| `title` | string |  | The heading the visitor sees. |
| `intro` | value |  | Shown under the title. |
| `when_to_use` | value |  | When the AI agent shows it. |
| `rules` | array of object |  | `at_least_one`: the visitor answers one of `keys`, none of them required. |
| `fields` | array of object |  |  |

## `delete_chat_form`

Delete a website chat form for good: every AI agent loses it. A conversation that showed it keeps its copy and answers.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |

## `add_ai_bot_chat_form`

Let an AI agent show a form in the website chat when its `when_to_use` fits. At most 50 per agent.

Acts once per call. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `ai_bot_id` | string | yes |  |
| `chat_form_id` | string | yes |  |

## `remove_ai_bot_chat_form`

Stop an AI agent showing a form. The form stays, and so do other agents' grants.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Work, Growth, Pro, Agency, the 7-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `ai_bot_id` | string | yes |  |
| `chat_form_id` | string | yes |  |

Docs: https://docs.whatsable.app/mcp#chat-forms
