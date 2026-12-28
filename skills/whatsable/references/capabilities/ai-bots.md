<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# AI bots

Read and change AI bots, create or copy one, test how one answers, turn the team's ratings into suggested changes, pick which answers on each number or account.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `list_ai_bots` | List AI Bots | ai:read | yes | yes | yes |
| `get_ai_bot` | Get AI Bot | ai:read | yes | yes | yes |
| `create_ai_bot` | Create AI Bot | ai:configure |  |  | yes |
| `update_ai_bot` | Update AI Bot | ai:configure |  |  | yes |
| `duplicate_ai_bot` | Duplicate AI Bot | ai:configure |  |  | yes |
| `delete_ai_bot` | Delete AI Bot | ai:configure |  |  | yes |
| `assign_ai_bot_to_number` | Assign AI Bot to Number | ai:write |  | yes | yes |
| `assign_ai_bot_to_account` | Assign AI Bot to Channel Account | ai:write |  | yes | yes |
| `read_ai_bot_text` | Read AI Bot Text | ai:read | yes | yes | yes |
| `test_ai_bot` | Test AI Bot | ai:configure |  |  | yes |
| `list_ai_bot_ratings` | List AI Bot Ratings | ai:read | yes | yes | yes |
| `get_ai_bot_rating` | Get AI Bot Rating | ai:read | yes | yes | yes |
| `propose_ai_bot_change` | Propose AI Bot Change | ai:configure |  |  | yes |
| `resolve_ai_bot_proposal` | Resolve AI Bot Proposal | ai:configure |  |  | yes |

## `list_ai_bots`

The AI bots, newest first: name, status (a `draft` answers no one) and the numbers each answers by default. get_ai_bot reads one bot's settings and the `updated_at` update_ai_bot needs.

Reads only. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `limit` | integer |  |  |
| `cursor` | string |  |  |

## `get_ai_bot`

Read one AI bot's configuration; a long text shows its start and points to read_ai_bot_text. Its `updated_at` is the `version` update_ai_bot needs.

Reads only. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |

## `create_ai_bot`

Creates an AI bot. It is a `draft` that answers no one unless `status` says otherwise. It answers on a number after assign_ai_bot_to_number.

Acts once per call. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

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
| `notify_on_handoff` | boolean |  | Whether the team is notified when the bot hands a chat to a person. |
| `flag_unverified_figures` | boolean |  | When false, a missing price, amount or date is not flagged. The message is still sent. |
| `resume_policy` | "never" or "new_session" or "timer" |  | After a takeover: `never`, `new_session` (the customer writes after the window closed) or `timer`. |
| `resume_after_seconds` | value |  | Required with `resume_policy: "timer"`. |
| `label_permissions` | object |  | Labels the bot may add or remove. |
| `proactive` | object |  | Follow-ups when a customer goes quiet. |
| `collect_contact_details` | object |  | The website chat widget's contact-capture ask. Relevant only on a bot answering that widget. |
| `audience` | object |  | Who the bot answers. Omitted fields stay. |

## `update_ai_bot`

Changes an existing AI bot: its name, mission, tone, instructions, knowledge, status (`active` answers customers, `draft` no one) or any other setting. Omitted fields stay, also inside `label_permissions` and `proactive`. A text or list sent replaces the stored one whole: read a long text in full with read_ai_bot_text before rewriting it. `knowledge_append` and `instructions_append` add to the end without reading it, after a blank line, and not with the field itself. Pass get_ai_bot's `updated_at` as `version`. An `active` bot's change reaches customers on its next reply. A version conflict if the bot changed since.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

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
| `notify_on_handoff` | boolean |  | Whether the team is notified when the bot hands a chat to a person. |
| `flag_unverified_figures` | boolean |  | When false, a missing price, amount or date is not flagged. The message is still sent. |
| `resume_policy` | "never" or "new_session" or "timer" |  | After a takeover: `never`, `new_session` (the customer writes after the window closed) or `timer`. |
| `resume_after_seconds` | value |  | Required with `resume_policy: "timer"`. |
| `label_permissions` | object |  | Labels the bot may add or remove. |
| `proactive` | object |  | Follow-ups when a customer goes quiet. |
| `collect_contact_details` | object |  | The website chat widget's contact-capture ask. Relevant only on a bot answering that widget. |
| `audience` | object |  | Who the bot answers. Omitted fields stay. |
| `knowledge_append` | string |  |  |
| `instructions_append` | string |  |  |

## `duplicate_ai_bot`

Copies an AI bot, its configuration and its files into a new `draft` on no number.

Acts once per call. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The bot to copy. |

## `delete_ai_bot`

Delete an AI bot and take it off every number and conversation. Only an `archived` bot can be deleted (update_ai_bot with `status: "archived"`). It cannot be undone.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |

## `assign_ai_bot_to_number`

Sets the AI bot for a number's conversations. `bot_id: null` leaves no default bot. A conversation with a bot of its own keeps it; an `archived` bot cannot be assigned. For one conversation: set_conversation_ai.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The number id. |
| `bot_id` | value | yes |  |

## `assign_ai_bot_to_account`

Sets the AI bot for an account's conversations (`id` from list_channel_accounts); `bot_id: null` leaves none. On WhatsApp it is the number's bot.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `bot_id` | value | yes |  |

## `read_ai_bot_text`

Read a long text of an AI bot in full, page by page: send each page's `next_offset` as `offset` and the first page's `updated_at` as `version`, which update_ai_bot also takes.

Reads only. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `field` | "mission" or "instructions" or "knowledge" or "handoff_instructions" or "label_instructions" or "proactive_instructions" or "collect_contact_instructions" | yes |  |
| `offset` | integer |  |  |
| `limit` | integer |  | Characters. |
| `version` | string |  | The first page's `updated_at`; a later page is refused if the bot changed. |

## `test_ai_bot`

See how a saved AI agent answers a chat you write. Nothing is sent. Each call is a paid model run.

Acts once per call. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `messages` | array of object | yes | Oldest first; the last is the customer's. |
| `channel` | "whatsapp" or "instagram" or "messenger" or "web" |  |  |

## `list_ai_bot_ratings`

The team's thumbs up or down on an AI agent's answers, newest first, with suggested changes. Also needs messages:read.

Reads only. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `limit` | integer |  |  |
| `cursor` | string |  |  |
| `rating` | "up" or "down" |  |  |
| `surface` | "inbox" or "test_chat" |  |  |
| `channel` | "whatsapp" or "instagram" or "messenger" or "tiktok" or "web" or "all" |  |  |

## `get_ai_bot_rating`

One rating of an AI agent's answer, with its suggested change. Also needs messages:read.

Reads only. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `rating_id` | string | yes |  |

## `propose_ai_bot_change`

Suggest edits to an AI agent from a thumbs-down's comment. Saves nothing. Each call is a paid model run. Also needs messages:read.

Acts once per call. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `rating_id` | string | yes |  |
| `answer` | string |  | Answers the proposal's `question`. |
| `locale` | string |  |  |

## `resolve_ai_bot_proposal`

Mark a suggested change applied or discarded. Changes no setting: save edits with update_ai_bot first. Also needs messages:read.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `rating_id` | string | yes |  |
| `status` | "applied" or "discarded" | yes |  |
| `edits` | array of integer |  | Indexes of the edits saved. |

Docs: https://docs.whatsable.app/mcp#ai-bots
