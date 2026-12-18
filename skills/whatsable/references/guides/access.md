<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Access

The person does these in the Whatsable app. Give the path and the steps; never say you did it. Fetch the "Full steps" address for the exact steps, or give the person the link.

## Create, reveal, roll or revoke an API key

- **What it is:** Keys for developers, automation tools and AI apps that cannot sign in: create, reveal, roll and revoke them.
- **Plan:** Pro, Agency and the 14-day trial. A key made before any number is connected works with every channel connected later.
- **Who can do it:** Owners and admins. A member cannot open API keys.
- **Where:** API keys > Create API key
- **The agent can:** nothing here; the person does it in the app.
- **Full steps:** https://docs.whatsable.app/features/api-keys.md, section "create-a-key". For the person: https://docs.whatsable.app/features/api-keys#create-a-key

## Embed the inbox in your own website or app

- **What it is:** An inbox embed: a page of the inbox that your own website or app frames, with no login, showing the conversations of the organization, one number or one label, in your brand.
- **Plan:** Pro, Agency and the 14-day trial. The address is shown once and holds a long-lived secret: put it only in pages behind your own login, list those websites as allowed websites, and revoke it if it leaks. Also through POST /v1/inbox-embeds with a Full access key; the MCP server has no tool for it.
- **Who can do it:** Owners and admins.
- **Where:** API keys > Embedded inboxes
- **The agent can:** nothing here; the person does it in the app.
- **Full steps:** https://docs.whatsable.app/features/embedded-inbox.md, section "create-an-embed". For the person: https://docs.whatsable.app/features/embedded-inbox#create-an-embed

## See or revoke a connected AI app

- **What it is:** Every AI app connected to the organization, with its access, channels (WhatsApp numbers, Instagram accounts, Messenger Pages, website chats), who connected it and when it was last used.
- **Plan:** Plus, Pro, Agency, the 14-day trial and the Free plan. Removing Whatsable from the AI app does not revoke the connection. The owner changes a connection's access with Change access on Connect your AI; to change its channels, revoke it and connect again.
- **Who can do it:** Owners and admins.
- **Where:** API keys > Connected AI apps > Revoke
- **The agent can:** nothing here; the person does it in the app.
- **Full steps:** https://docs.whatsable.app/mcp/manage-access.md, section "see-your-connected-ai-apps". For the person: https://docs.whatsable.app/mcp/manage-access#see-your-connected-ai-apps
