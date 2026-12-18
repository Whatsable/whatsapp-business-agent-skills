<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# AI bot files

Add, change and remove the files an AI bot sends customers and the documents it answers from.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `list_ai_bot_files` | List AI Bot Sendable Files | ai:read | yes | yes | yes |
| `add_ai_bot_file` | Add AI Bot Sendable File | ai:configure |  |  | yes |
| `update_ai_bot_file` | Update AI Bot Sendable File | ai:configure |  |  | yes |
| `remove_ai_bot_file` | Remove AI Bot Sendable File | ai:configure |  |  | yes |
| `list_knowledge_files` | List AI Bot Knowledge Files | ai:read | yes | yes | yes |
| `add_knowledge_file` | Add AI Bot Knowledge File | ai:configure |  |  | yes |
| `remove_knowledge_file` | Remove AI Bot Knowledge File | ai:configure |  |  | yes |

## `list_ai_bot_files`

The files an AI bot may send to customers, each with the description it picks it by and whether it is `active`.

Reads only. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The bot id. |
| `limit` | integer |  |  |
| `cursor` | string |  |  |

## `add_ai_bot_file`

Add a file an AI bot may send to customers (image, video, audio or document): content_base64 up to 1 MB, or a public https `url`. At most 100 per bot; one file per call.

Acts once per call. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The bot id. |
| `description` | string | yes | When the bot sends it; it picks files by this sentence alone. |
| `display_name` | string |  | Defaults to the filename. |
| `filename` | string |  | With content_base64: the name, with its extension. |
| `mime_type` | string |  | With content_base64. |
| `content_base64` | string |  | The file, ≤1 MB decoded. |
| `url` | string |  | Public https link to the file instead of content_base64, up to 25 MiB. |

## `update_ai_bot_file`

Change a sendable file's name, `description` or `active` switch. Omitted fields stay; the file itself cannot be replaced.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The bot id. |
| `file_id` | string | yes |  |
| `display_name` | string |  | The name the bot knows it by. |
| `description` | string |  | When the bot sends it. |
| `active` | boolean |  | false keeps it stored but unsent. |

## `remove_ai_bot_file`

Delete a file an AI bot may send, for good. `active: false` with update_ai_bot_file keeps it instead.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The bot id. |
| `file_id` | string | yes |  |

## `list_knowledge_files`

Documents an AI bot knows, each `processing`, `ready` or `failed`. The bot reads them; customers never get them.

Reads only. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The bot id. |
| `limit` | integer |  |  |
| `cursor` | string |  |  |

## `add_knowledge_file`

Add a document the AI bot reads and answers from (PDF, Word, text, Markdown or CSV): content_base64 up to 1 MB, or a public https `url`. It is `processing` until list_knowledge_files shows `ready`.

Acts once per call. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The bot id. |
| `filename` | string |  | With content_base64: the name, with its extension. |
| `mime_type` | string |  | With content_base64. |
| `content_base64` | string |  | The file, ≤1 MB decoded. |
| `url` | string |  | Public https link instead of content_base64: a PDF, Word, text or CSV up to 25 MiB. |

## `remove_knowledge_file`

Delete a document from an AI bot's knowledge, for good. The bot stops answering from it.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The bot id. |
| `file_id` | string | yes |  |

Docs: https://docs.whatsable.app/mcp#ai-bot-files
