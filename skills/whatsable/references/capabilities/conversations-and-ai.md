<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Conversations and AI

See each conversation, on any channel, and its 24-hour window, read what happened and why the AI acted, mark one read or unread, add or delete a team-only note, switch the AI off or on in one conversation or choose which AI agent answers it, cancel an AI retry, mark an AI message's unverified figures as checked, read website visitors and their ratings, stop follow-ups to a contact, cancel the AI's scheduled wake-up, edit what the AI remembers about a contact, and read, link, create or unlink the Pipedrive person, deal and lead of a conversation.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `list_conversations` | List Conversations | messages:read | yes | yes | yes |
| `get_conversation` | Get Conversation | messages:read | yes | yes | yes |
| `read_conversation` | Read Conversation History | messages:read | yes | yes | yes |
| `set_conversation_unread` | Mark Conversation Read or Unread | messages:send |  | yes | yes |
| `add_conversation_note` | Add Conversation Note | messages:send |  | yes | yes |
| `delete_conversation_note` | Delete Conversation Note | messages:send |  | yes | yes |
| `set_conversation_ai` | Turn AI On or Off in Conversation | ai:write |  | yes | yes |
| `set_contact_follow_ups` | Turn AI Follow-ups On or Off for Contact | ai:write |  | yes | yes |
| `cancel_ai_retry` | Cancel AI Retry | ai:write |  | yes | yes |
| `mark_figures_checked` | Mark Figures Checked | messages:send |  | yes | yes |
| `get_conversation_wake_up` | Get Conversation Wake-up | ai:read | yes | yes | yes |
| `cancel_conversation_wake_up` | Cancel Conversation Wake-up | ai:write |  | yes | yes |
| `list_contact_memory` | List Contact Memory | ai:read | yes | yes | yes |
| `add_contact_memory` | Add Contact Memory | ai:write |  | yes | yes |
| `delete_contact_memory` | Delete Contact Memory | ai:write |  | yes | yes |
| `list_conversation_ratings` | List Conversation Ratings | messages:read | yes | yes | yes |
| `get_web_visitor` | Get Web Visitor | contacts:read | yes | yes | yes |
| `search_pipedrive` | Search Pipedrive | messages:read | yes | yes | yes |
| `get_conversation_pipedrive` | Get Conversation Pipedrive Link | messages:read | yes | yes | yes |
| `link_conversation_pipedrive` | Link Conversation to Pipedrive | messages:send |  | yes | yes |
| `unlink_conversation_pipedrive` | Unlink Conversation Pipedrive Record | messages:send |  | yes | yes |
| `create_conversation_pipedrive_person` | Create Conversation Pipedrive Person | messages:send |  | yes | yes |
| `create_conversation_pipedrive_deal` | Create Conversation Pipedrive Deal | messages:send |  | yes | yes |
| `create_conversation_pipedrive_lead` | Create Conversation Pipedrive Lead | messages:send |  | yes | yes |

## `list_conversations`

Conversations on this connection's numbers and accounts, latest message first. `query` matches contact name or last message. Filter by `unread`, `awaiting_reply`, `window_open`, `label_id` and more.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `limit` | integer |  |  |
| `cursor` | string |  |  |
| `channel` | "whatsapp" or "instagram" or "messenger" or "tiktok" or "web" or "all" |  | Absent: WhatsApp only. `instagram`, `messenger`, `web` or `all`. |
| `number_id` | string |  |  |
| `contact_id` | string |  |  |
| `updated_after` | string |  |  |
| `query` | string |  | Contact name, @username or phone digits, or text in the last message. Partial; for a name, every word must match. |
| `label_id` | string |  |  |
| `unread` | value |  | `true`: unread messages, or marked unread. `false`: neither. |
| `window_open` | value |  | `true`: a session message can be sent now. A website chat (`channel` web or all) has no window: it is under `false`; message it at any time. |
| `awaiting_reply` | value |  | `true`: the customer wrote last. |
| `figures_to_check` | value |  | `true`: an AI message has a figure nobody checked. |
| `ai_replied_after` | string |  | The AI bot wrote at or after this instant. A period of at most 92 days. |
| `ai_replied_before` | string |  | Ends that period; needs `ai_replied_after`. |

## `get_conversation`

One conversation: contact, last message preview, `awaiting_reply` (they wrote last), unread count, `window_open` (the reply window; false on a website chat, which has none: message it at any time), and `ai` (its bot; active, off, paused by a person or handed off).

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |

## `read_conversation`

What happened in a conversation and why (its own account, not a verified fact; needs ai:read). get_conversation is its current state, get_message a message's delivery.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `conversation_id` | string | yes | The conversation id. |
| `limit` | integer |  |  |
| `cursor` | string |  |  |
| `types` | string |  | Comma-separated: message, note, ai_decision, ai_status_changed, ai_bot_changed, label_added, label_removed. |

## `set_conversation_unread`

Mark a conversation unread (`unread: true`) or read (`false`).

Changes or deletes data: it cannot be undone.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The conversation id. |
| `unread` | boolean | yes | Reading through the API never marks it read. |

## `add_conversation_note`

Add an internal note to a conversation: only your team sees it in the inbox; the customer never does.

Acts once per call.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The conversation id. |
| `body` | string | yes | The note, 1 to 4000 characters. Only the team sees it. |

## `delete_conversation_note`

Delete an internal note; read_conversation gives its id. It cannot be undone.

Changes or deletes data: it cannot be undone.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The conversation id. |
| `note_id` | string | yes | The timeline's `note.id`, of this conversation. |

## `set_conversation_ai`

Turns the AI off or on in one conversation, or sets its bot (`bot_id`). `off` stops its replies and follow-ups there only. `active` resumes it after a person took over or the bot handed off. If the bot answers only a test group, `active` adds the customer to it.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The conversation id. |
| `status` | "active" or "off" |  | Left out, the status is kept. |
| `bot_id` | value |  | Which AI agent answers this chat; null = the number's default. |

## `set_contact_follow_ups`

Switches one contact's AI follow-ups off or on. `off` stops them on every number; the bot still answers when the person writes. `on` allows them. One chat uses set_conversation_ai.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The contact id. |
| `status` | "on" or "off" | yes |  |

## `cancel_ai_retry`

Stop a reply the AI agent is about to retry after an error.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The conversation id. |

## `mark_figures_checked`

Mark an AI message's unverified figures as checked, as the inbox does.

Changes or deletes data: it cannot be undone.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The message id. |

## `get_conversation_wake_up`

When and why the AI agent will act on a conversation again, if it scheduled that.

Reads only. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `conversation_id` | string | yes |  |

## `cancel_conversation_wake_up`

Cancel the date the AI agent scheduled to act on a conversation again.

Changes or deletes data: it cannot be undone. It needs AI agents and AI agent actions in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `conversation_id` | string | yes |  |

## `list_contact_memory`

The facts every AI agent remembers about a contact, with their ids.

Reads only. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `contact_id` | string | yes |  |

## `add_contact_memory`

Add a fact every AI agent reads about a contact. Full at 30: delete one first.

Acts once per call. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `contact_id` | string | yes |  |
| `text` | string | yes |  |

## `delete_contact_memory`

Delete a memory fact (id from list_contact_memory). It cannot be undone.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `contact_id` | string | yes |  |
| `fact_id` | string | yes |  |

## `list_conversation_ratings`

How website visitors rated a conversation, newest first: 1 to 5 stars and a comment, or why none.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes | The conversation id. |
| `limit` | integer |  |  |
| `cursor` | string |  |  |

## `get_web_visitor`

Who the website chat visitor of a conversation says they are, what is verified, the page they are on, and what the website told the chat about them.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `conversation_id` | string | yes |  |

## `search_pipedrive`

Search the connected Pipedrive company for a person, deal or lead to link. Empty lists when Pipedrive is not connected.

Reads only. It needs Pipedrive in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `q` | string | yes | Name or title. |

## `get_conversation_pipedrive`

The Pipedrive person, deal and lead of one conversation, as the inbox contact panel shows them.

Reads only. It needs Pipedrive in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |

## `link_conversation_pipedrive`

Store a Pipedrive person, deal or lead on this conversation. At least one id. A slot that already holds a stored record refuses a different id.

Changes or deletes data: it cannot be undone. It needs Pipedrive in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `person_id` | integer |  | From search_pipedrive. |
| `deal_id` | integer |  | From search_pipedrive. |
| `lead_id` | string |  | From search_pipedrive. |

## `unlink_conversation_pipedrive`

Clear one slot: person, deal or lead. The other slots stay. The Pipedrive record itself is not deleted.

Changes or deletes data: it cannot be undone. It needs Pipedrive in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `kind` | "person" or "deal" or "lead" | yes | person, deal or lead. |

## `create_conversation_pipedrive_person`

Create a Pipedrive person from this contact and link it. Refused when a person is already linked.

Acts once per call. It needs Pipedrive in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `name` | string |  | Absent: the contact name, phone or username. |

## `create_conversation_pipedrive_deal`

Create a Pipedrive deal for this conversation's person and link it. Creates the person first when none is linked.

Acts once per call. It needs Pipedrive in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `title` | string |  | Absent: a title from the contact. |

## `create_conversation_pipedrive_lead`

Create a Pipedrive lead for this conversation's person and link it. Creates the person first when none is linked.

Acts once per call. It needs Pipedrive in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `id` | string | yes |  |
| `title` | string |  | Absent: a title from the contact. |

Docs: https://docs.whatsable.app/mcp#conversations-and-ai
