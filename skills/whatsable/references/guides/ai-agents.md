<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# AI agents in the app

The person does these in the Whatsable app. Give the path and the steps; never say you did it. Fetch the "Full steps" address for the exact steps, or give the person the link.

## Set up an AI agent by chatting or with your own AI

- **What it is:** Create an agent by chatting with Whatsable, or by having your own AI write it and importing the result.
- **Plan:** Plus, Pro, Agency, the 14-day trial and the Free plan.
- **Who can do it:** Owners and admins.
- **Where:** AI agents > Create agent
- **The agent can:** create the agent in this chat with `create_ai_bot` (Full access)
- **Full steps:** https://docs.whatsable.app/features/ai-chatbot/create-an-agent.md, section "set-it-up-by-chatting". For the person: https://docs.whatsable.app/features/ai-chatbot/create-an-agent#set-it-up-by-chatting

## Teach an agent from website pages

- **What it is:** The agent learns from pages of a website, read again on a schedule.
- **Plan:** Plus, Pro, Agency, the 14-day trial and the Free plan.
- **Who can do it:** Owners and admins.
- **Where:** AI agents > the agent > Knowledge base > Add websites
- **The agent can:** add a website with `add_ai_bot_website` once the person says they own it or may use it; it is read in the background, so check `list_ai_bot_websites` later. Read what the agent knows with `get_ai_bot_website_document`, correct it with `update_ai_bot_website_document`, publish or discard an update with `review_ai_bot_website_update`, read it again with `refresh_ai_bot_website`, change its settings with `update_ai_bot_website`, exclude a page with `list_ai_bot_website_pages` and `set_ai_bot_website_page`, and remove it with `remove_ai_bot_website`. Restoring an older version and the weekly summary email stay in the app
- **Full steps:** https://docs.whatsable.app/features/ai-chatbot/configuration.md, section "websites". For the person: https://docs.whatsable.app/features/ai-chatbot/configuration#websites

## Upload knowledge files or files the agent sends

- **What it is:** Files the agent answers from, and files it can send to customers.
- **Plan:** Plus, Pro, Agency, the 14-day trial and the Free plan.
- **Who can do it:** Owners and admins.
- **Where:** AI agents > the agent > Knowledge base > Add data source
- **The agent can:** add a document the agent answers from with `add_knowledge_file` and a file it sends with `add_ai_bot_file`, from the file itself (up to 1 MB) or a public link; list them with `list_knowledge_files` and `list_ai_bot_files`, change a sendable file with `update_ai_bot_file`, and remove either with `remove_knowledge_file` or `remove_ai_bot_file`
- **Full steps:** https://docs.whatsable.app/features/ai-chatbot/configuration.md, section "knowledge-base". For the person: https://docs.whatsable.app/features/ai-chatbot/configuration#knowledge-base

## Message splitting and reply delay

- **What it is:** Whether a reply goes as one message or several, and how long the agent waits before answering.
- **Plan:** Plus, Pro, Agency, the 14-day trial and the Free plan.
- **Who can do it:** Owners and admins.
- **Where:** AI agents > the agent > Response settings
- **The agent can:** nothing here; the person does it in the app.
- **Full steps:** https://docs.whatsable.app/features/ai-chatbot/configuration.md, section "response-settings". For the person: https://docs.whatsable.app/features/ai-chatbot/configuration#response-settings

## Test an agent and save scenarios

- **What it is:** Try the agent with unsaved changes; nothing reaches WhatsApp. Save tests as scenarios.
- **Plan:** Plus, Pro, Agency, the 14-day trial and the Free plan.
- **Who can do it:** Owners and admins.
- **Where:** AI agents > the agent > Testing
- **The agent can:** run the saved agent on a chat you write with `test_ai_bot`, which sends nothing; each call is a paid model run. Unsaved changes and scenarios are tested in the app
- **Full steps:** https://docs.whatsable.app/features/ai-chatbot/configuration.md, section "test-your-agent". For the person: https://docs.whatsable.app/features/ai-chatbot/configuration#test-your-agent

## Rate replies and apply suggested changes

- **What it is:** A thumbs-down with a comment becomes a suggested change to the agent.
- **Plan:** Plus, Pro, Agency, the 14-day trial and the Free plan.
- **Who can do it:** Owners and admins apply a suggestion. A member's rating is saved.
- **Where:** AI agents > the agent > Decision feedback
- **The agent can:** read the team's ratings with `list_ai_bot_ratings` and `get_ai_bot_rating`, ask for a suggested change with `propose_ai_bot_change` (each call is a paid model run), save the edits you keep with `update_ai_bot`, then record the outcome with `resolve_ai_bot_proposal`. Rating an answer stays in the app
- **Full steps:** https://docs.whatsable.app/features/ai-chatbot/configuration.md, section "ratings-and-suggested-changes". For the person: https://docs.whatsable.app/features/ai-chatbot/configuration#ratings-and-suggested-changes
