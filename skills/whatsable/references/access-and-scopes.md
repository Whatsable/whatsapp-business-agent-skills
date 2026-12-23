<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Access and scopes

A connection holds one access level, chosen when the person approves the AI app, or the scopes of the API key it sends. The server lists every tool, and refuses a call to one that access does not allow: the refusal names the missing permission and links the page where the account owner grants it, and nothing is done. So a refused tool means missing access, not a missing feature: say which permission, and give the link. The server instructions and get_setup_status list the missing permissions before any call. An AI app's access changes on the Connect page, with no reconnect; an API key's never changes, so the owner creates a key with the access needed.

Every connection sees `get_account`, `get_setup_status` and `get_guide`.

| Scope | Tools | Read only | Send and read | Full access |
|---|---|---|---|---|
| `numbers:read` | `list_numbers` and `list_channel_accounts` | yes | yes | yes |
| `templates:read` | `list_templates`, `get_template` and `get_template_analytics` | yes | yes | yes |
| `templates:write` | `create_template` and `delete_template` |  |  | yes |
| `messages:read` | `list_messages`, `get_message`, `list_conversations`, `get_conversation`, `list_scheduled_messages`, `get_scheduled_message`, `read_conversation`, `get_message_analytics`, `get_conversation_analytics`, `list_saved_replies`, `list_conversation_ratings`, `search_pipedrive` and `get_conversation_pipedrive` | yes | yes | yes |
| `messages:send` | `send_text_message`, `send_template_message`, `send_media_message`, `schedule_message`, `cancel_scheduled_message`, `set_conversation_unread`, `add_conversation_note`, `delete_conversation_note`, `mark_figures_checked`, `upload_media`, `react_to_message`, `link_conversation_pipedrive`, `unlink_conversation_pipedrive`, `create_conversation_pipedrive_person`, `create_conversation_pipedrive_deal` and `create_conversation_pipedrive_lead` |  | yes | yes |
| `contacts:read` | `find_contacts`, `get_contact`, `list_labels` and `get_web_visitor` | yes | yes | yes |
| `contacts:write` | `create_contact`, `update_contact`, `add_contact_label` and `remove_contact_label` |  | yes | yes |
| `labels:write` | `create_label`, `update_label` and `delete_label` |  |  | yes |
| `broadcasts:read` | `list_broadcasts`, `get_broadcast`, `list_broadcast_recipients` and `get_broadcast_analytics` | yes | yes | yes |
| `broadcasts:write` | `create_broadcast`, `cancel_broadcast` and `set_broadcast_status` |  |  | yes |
| `ai:read` | `list_ai_bots`, `get_ai_bot`, `list_knowledge_files`, `list_ai_bot_files`, `get_ai_analytics`, `read_ai_bot_text`, `list_ai_bot_actions`, `get_conversation_wake_up`, `list_contact_memory`, `list_app_connections`, `list_app_capabilities`, `list_ai_bot_app_setups`, `list_chat_forms`, `get_chat_form`, `list_ai_bot_ratings`, `get_ai_bot_rating`, `list_ai_bot_websites`, `list_ai_bot_website_pages` and `get_ai_bot_website_document` | yes | yes | yes |
| `ai:write` | `set_conversation_ai`, `assign_ai_bot_to_number`, `set_contact_follow_ups`, `cancel_ai_retry`, `cancel_conversation_wake_up`, `add_contact_memory`, `delete_contact_memory` and `assign_ai_bot_to_account` |  | yes | yes |
| `ai:configure` | `create_ai_bot`, `update_ai_bot`, `duplicate_ai_bot`, `delete_ai_bot`, `add_ai_bot_app_action`, `update_ai_bot_app_action`, `remove_ai_bot_app_action`, `set_ai_bot_app_setup`, `remove_ai_bot_app_setup`, `create_app_connect_link`, `create_chat_form`, `update_chat_form`, `delete_chat_form`, `add_ai_bot_chat_form`, `remove_ai_bot_chat_form`, `add_ai_bot_file`, `update_ai_bot_file`, `remove_ai_bot_file`, `add_knowledge_file`, `remove_knowledge_file`, `add_ai_bot_http_action`, `update_ai_bot_http_action`, `remove_ai_bot_http_action`, `test_ai_bot`, `propose_ai_bot_change`, `resolve_ai_bot_proposal`, `add_ai_bot_website`, `update_ai_bot_website`, `refresh_ai_bot_website`, `remove_ai_bot_website`, `set_ai_bot_website_page`, `update_ai_bot_website_document` and `review_ai_bot_website_update` |  |  | yes |
| `webhooks:manage` | `create_webhook`, `list_webhooks`, `get_webhook`, `update_webhook`, `test_webhook` and `delete_webhook` |  |  | yes |
| `members:read` | `list_members` | yes | yes | yes |
| `office_hours:read` | `get_office_hours` | yes | yes | yes |
| `office_hours:write` | `update_office_hours`, `add_away_message_file` and `remove_away_message_file` |  |  | yes |
| `pipedrive:read` | `get_pipedrive` | yes | yes | yes |
| `pipedrive:write` | `update_pipedrive` |  |  | yes |
| Full access only (`*`) | `create_number_connect_link`, `create_channel_connect_link`, `list_clients`, `create_client`, `create_client_connect_link` and `get_agency_usage` |  |  | yes |

## Read only

May run 51 of 136 tools. Refused: `send_text_message`, `send_template_message`, `send_media_message`, `create_template`, `create_contact`, `update_contact`, `add_contact_label`, `remove_contact_label`, `create_label`, `update_label`, `delete_label`, `set_conversation_ai`, `schedule_message`, `cancel_scheduled_message`, `create_broadcast`, `cancel_broadcast`, `create_ai_bot`, `update_ai_bot`, `duplicate_ai_bot`, `delete_ai_bot`, `assign_ai_bot_to_number`, `set_contact_follow_ups`, `delete_template`, `set_broadcast_status`, `set_conversation_unread`, `add_conversation_note`, `delete_conversation_note`, `cancel_ai_retry`, `mark_figures_checked`, `upload_media`, `create_number_connect_link`, `react_to_message`, `cancel_conversation_wake_up`, `add_contact_memory`, `delete_contact_memory`, `add_ai_bot_app_action`, `update_ai_bot_app_action`, `remove_ai_bot_app_action`, `set_ai_bot_app_setup`, `remove_ai_bot_app_setup`, `create_app_connect_link`, `create_chat_form`, `update_chat_form`, `delete_chat_form`, `add_ai_bot_chat_form`, `remove_ai_bot_chat_form`, `add_ai_bot_file`, `update_ai_bot_file`, `remove_ai_bot_file`, `add_knowledge_file`, `remove_knowledge_file`, `assign_ai_bot_to_account`, `add_ai_bot_http_action`, `update_ai_bot_http_action`, `remove_ai_bot_http_action`, `test_ai_bot`, `propose_ai_bot_change`, `resolve_ai_bot_proposal`, `add_ai_bot_website`, `update_ai_bot_website`, `refresh_ai_bot_website`, `remove_ai_bot_website`, `set_ai_bot_website_page`, `update_ai_bot_website_document`, `review_ai_bot_website_update`, `create_channel_connect_link`, `update_office_hours`, `add_away_message_file`, `remove_away_message_file`, `create_webhook`, `list_webhooks`, `get_webhook`, `update_webhook`, `test_webhook`, `delete_webhook`, `link_conversation_pipedrive`, `unlink_conversation_pipedrive`, `create_conversation_pipedrive_person`, `create_conversation_pipedrive_deal`, `create_conversation_pipedrive_lead`, `update_pipedrive`, `list_clients`, `create_client`, `create_client_connect_link`, `get_agency_usage`.

## Send and read

May run 79 of 136 tools. Refused: `create_template`, `create_label`, `update_label`, `delete_label`, `create_broadcast`, `cancel_broadcast`, `create_ai_bot`, `update_ai_bot`, `duplicate_ai_bot`, `delete_ai_bot`, `delete_template`, `set_broadcast_status`, `create_number_connect_link`, `add_ai_bot_app_action`, `update_ai_bot_app_action`, `remove_ai_bot_app_action`, `set_ai_bot_app_setup`, `remove_ai_bot_app_setup`, `create_app_connect_link`, `create_chat_form`, `update_chat_form`, `delete_chat_form`, `add_ai_bot_chat_form`, `remove_ai_bot_chat_form`, `add_ai_bot_file`, `update_ai_bot_file`, `remove_ai_bot_file`, `add_knowledge_file`, `remove_knowledge_file`, `add_ai_bot_http_action`, `update_ai_bot_http_action`, `remove_ai_bot_http_action`, `test_ai_bot`, `propose_ai_bot_change`, `resolve_ai_bot_proposal`, `add_ai_bot_website`, `update_ai_bot_website`, `refresh_ai_bot_website`, `remove_ai_bot_website`, `set_ai_bot_website_page`, `update_ai_bot_website_document`, `review_ai_bot_website_update`, `create_channel_connect_link`, `update_office_hours`, `add_away_message_file`, `remove_away_message_file`, `create_webhook`, `list_webhooks`, `get_webhook`, `update_webhook`, `test_webhook`, `delete_webhook`, `update_pipedrive`, `list_clients`, `create_client`, `create_client_connect_link`, `get_agency_usage`.

## Full access

May run 136 of 136 tools. May run every tool.

## Access and connections

When you connect an AI app, Whatsable asks you to sign in and approve what the app may do. The approval creates a **connection**. A connection works like an API key that only that AI app holds: it has the access and the channels you chose. The owner can change its access later, and an owner or admin can revoke it.

### What you approve

The AI app sends you to Whatsable in your browser. There are three steps.

**Sign in**

    Sign in with your Whatsable account. If you are already signed in, choose **Continue as** your name.

*The sign-in page an AI app opens*

**Choose the organization**

    Pick the organization the app will work with. The list shows only organizations you own or administer: only they can connect an AI app. One is greyed out only for a plan problem, and the page says which: "Plan not active", or "Plan does not include the API", which means the plan (Bulk Message) does not include the MCP server.

*Choose an organization*

**Approve the access**

    The page names the AI app and the organization. Choose:

    - **What it can do**: one of the three access levels below.
    - **Default number**: the WhatsApp number the app sends from unless it is told otherwise.
    - **Channels it can use**: **Only the default number**, **All channels**, or **Only these channels**. With **Only these channels**, the page lists every channel the organization has, grouped under WhatsApp, Instagram, Messenger and Website chat, and you tick the ones the app may use. The default number is always included.

    You do not need a channel to connect. If your account has no WhatsApp number yet, the page approves all channels with no default number, and lists the Instagram accounts, Messenger Pages and website chats you already have. The first number you connect afterwards becomes the app's default number, and the app keeps every channel. To limit an app to some channels, connect a WhatsApp number first: a limited connection needs a default number.

    Under the title, the page shows where you go back to after you answer. Check that it is the AI app you started from. Then choose **Approve**, or **Deny** to cancel.

*The approval page*

### Which channels an app reaches

| You chose | What the app can read and answer |
| --- | --- |
| **All channels** | Every WhatsApp number, Instagram account, Messenger Page and website chat of the organization, and every one you connect later. |
| **Only the default number** | That WhatsApp number. No Instagram account, Messenger Page or website chat. |
| **Only these channels** | The default number and the channels you ticked, nothing else. A channel you connect later is not included. |

A channel the app may not use is invisible to it: it is not listed, its conversations are not listed, reading or answering one of them answers that the conversation was not found, and a send from it is refused. This is the same rule an [API key](https://docs.whatsable.app/authentication)'s channels follow.

An app connected before the page listed Instagram, Messenger and website chat, with **Only this number** or **Specific numbers**, reaches its WhatsApp numbers only. To give it an Instagram account or a website chat, connect it again and tick them. An app connected with **All numbers** already reaches every channel.

Instagram, Messenger and the website chat are read when the assistant asks for them. Ask it about "my Instagram messages" or "the website chat", and it reads and answers there.

### The access levels

| Access | What the assistant can do |
| --- | --- |
| **Full access** | Everything the API can do, including anything added later. Beyond **Send and read**: create and delete templates, create, rename and delete labels, create, pause and resume broadcasts, create and change AI agents with their knowledge, files, actions and app setups, add, test, change and delete webhooks, and create a [number connect link](https://docs.whatsable.app/mcp/connect-number). |
| **Send and read** | Send messages and upload media, schedule messages, react to a message with an emoji, read everything, add, update and label contacts, mark chats read or unread, add and delete internal notes, mark an AI message's figures as checked, turn the AI off or on in a conversation or choose its agent, cancel a reply the AI is about to retry, cancel a scheduled wake-up, add and delete contact memory, read saved replies, turn a contact's AI follow-ups off or on, and choose which AI agent answers on a number. It cannot create, rename or delete labels, create templates or broadcasts, edit an AI agent, manage webhooks, or create a number connect link. |
| **Read only** | Read numbers, templates, messages, contacts, broadcasts, AI agents, team members and saved replies. It cannot send or change anything. |

A connection or API key made with **Send and read** before it could turn the AI off and on shows as **Custom** and lacks that. The same goes for a **Send and read** or **Read only** connection made before it could read the team: it shows as **Custom** and cannot list team members. To give a connection the current level, the owner uses **Change access** (below). An API key keeps its scopes: create a new key.

No access level can change the team. Inviting someone, changing a role and removing someone stay on the **Team** page, for a person signed in to Whatsable.

The assistant sees every tool, and the access decides which ones it may run. A call outside it is refused, changes nothing, and names the missing permission with a link where the owner grants it. So an assistant on **Send and read** asked to set up an AI agent says it needs more access, not that it cannot be done. Choose **Read only** to answer questions with no risk of a send, and **Full access** to let it set up templates, broadcasts, AI agents or webhooks.

### Webhooks need Full access

A webhook sends every matching message, with its text and the customer's number, to an address outside Whatsable. So the webhook tools run only with **Full access**, or with an API key whose **Custom** access includes webhooks, and only on a plan that includes them: Pro, Agency or the free trial.

Read the address before you agree to it. Every owner and admin gets a notice when an AI app adds a webhook. **Revoking the connection does not delete the webhooks it added**: delete them in **Settings > Webhooks**. See [Add a webhook with your AI assistant](https://docs.whatsable.app/features/webhooks#add-a-webhook-with-your-ai-assistant).

### See your connected AI apps

Open **API keys** in the sidebar. The **Connected AI apps** list shows every app connected to the organization: its access, its channels, who connected it, when, and when it was last used. **Connect your AI** in the sidebar lists the same apps with their access, and is where the owner changes it.

When you connect the same AI app to the same organization again, the new connection replaces your earlier one.

*API keys in the sidebar, then Connected AI apps*

### Revoke a connection

In **Connected AI apps**, choose **Revoke** on the app's row, then **Revoke now**. The app stops working with this organization at its next request.

*Revoking a connection*

> [!WARNING]
>
> **Removing Whatsable from your AI app does not revoke the connection.** Claude, ChatGPT and the others delete their copy of the connection, but Whatsable still lists it until you revoke it here. Revoke it in Whatsable whenever you stop using an app.

A connection is also revoked by itself when the person who approved it stops being an owner or an admin of the organization, or leaves it. Revoking a connection, either way, leaves the webhooks it added running.

### Change what an app can do

The owner can change a connection's access level: open **Connect your AI** in the sidebar, choose **Change access** on the app's row, pick a level and **Save**. It applies at the app's next request. Admins cannot change access.

The channels cannot be changed this way. To change them, revoke the connection, then connect the app again and choose anew.

### Connect with an API key instead

Apps that you configure with a file, such as Claude Code, Cursor, VS Code and the Gemini CLI, can also send an API key instead of signing in. Create one in **API keys** in the sidebar, then send it in the `Authorization` header:

```text
Authorization: Bearer nfy_live_...
```

The key's own access and channels then apply. Each connection guide shows where the header goes. Prefer signing in when your app supports it: the key is a secret that sits in a file, and anyone who reads the file can use it.

Source: https://docs.whatsable.app/mcp/manage-access
