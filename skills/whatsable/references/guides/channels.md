<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Channels

The person does these in the Whatsable app. Give the path and the steps; never say you did it. Fetch the "Full steps" address for the exact steps, or give the person the link.

## Connect a WhatsApp number

- **What it is:** Connect a WhatsApp Business number through Meta's signup window; it needs a Meta Business Portfolio.
- **Plan:** Every plan.
- **Who can do it:** Owners and admins.
- **Where:** Channels > Connect WhatsApp or Add number on the WhatsApp card (with nothing connected yet: Add channel, then WhatsApp)
- **The agent can:** create a link that connects the number with no login, with `create_number_connect_link` (Full access)
- **Full steps:** https://docs.whatsable.app/get-started/connect-whatsapp.md, section "embedded-signup-step-by-step". For the person: https://docs.whatsable.app/get-started/connect-whatsapp#embedded-signup-step-by-step

## Keep using the WhatsApp Business app (Coexistence)

- **What it is:** One number works in the WhatsApp Business phone app and in Whatsable at the same time, with messages in both.
- **Plan:** Every plan. Chosen at the QR step of the signup. History import covers about 6 months of one-to-one chats and is offered once.
- **Who can do it:** Owners and admins, during the WhatsApp connection.
- **Where:** Channels > Connect WhatsApp or Add number on the WhatsApp card (with nothing connected yet: Add channel, then WhatsApp)
- **The agent can:** nothing here; the person does it in the app.
- **Full steps:** https://docs.whatsable.app/features/whatsapp-business-app.md, section "connect-the-number". For the person: https://docs.whatsable.app/features/whatsapp-business-app#connect-the-number

## Connect Messenger (Facebook Pages)

- **What it is:** Connect Facebook Pages for Messenger through a Facebook login; each Page is one channel, and its chats land in the same inbox.
- **Plan:** Plus, Pro and Agency. Bulk Message connects WhatsApp only. The trial and the Free plan allow every channel. The person needs a business portfolio that owns the Page and full control of it. Replies: anything under 24 hours, only a reply a person types from 24 hours to 7 days, nothing after.
- **Who can do it:** Owners and admins.
- **Where:** Channels > Connect Messenger or Add Page on the Messenger card (with nothing connected yet: Add channel, then Messenger)
- **The agent can:** nothing here; the person does it in the app.
- **Full steps:** https://docs.whatsable.app/get-started/connect-messenger.md, section "connect-your-pages". For the person: https://docs.whatsable.app/get-started/connect-messenger#connect-your-pages

## Connect Instagram

- **What it is:** Connect an Instagram professional account (Business or Creator) through a Meta login; each account is one channel, and its DMs land in the same inbox.
- **Plan:** Plus, Pro and Agency. Bulk Message connects WhatsApp only. The trial and the Free plan allow every channel. The account must be in a business portfolio the person can pick, and Connected Tools must be on in the Instagram app or no messages arrive. No Facebook Page is needed. Replies: anything under 24 hours (7 days after an ad), only a reply a person types from 24 hours to 7 days, nothing after.
- **Who can do it:** Owners and admins.
- **Where:** Channels > Connect Instagram or Add account on the Instagram card (with nothing connected yet: Add channel, then Instagram)
- **The agent can:** create a link that connects Instagram accounts with no login, with `create_channel_connect_link` (Full access), then check them with `list_channel_accounts`, which lists them only if the connection reaches every channel
- **Full steps:** https://docs.whatsable.app/get-started/connect-instagram.md, section "connect-your-accounts". For the person: https://docs.whatsable.app/get-started/connect-instagram#connect-your-accounts

## Add a chat widget to a website

- **What it is:** A chat widget for a website; its conversations land in the same inbox and an AI agent can answer them.
- **Plan:** Every plan. It does not use one of the plan's channels.
- **Who can do it:** Owners and admins.
- **Where:** Channels > Add website chat (with nothing connected yet: Add channel, then Website chat)
- **The agent can:** create a widget with `create_web_widget` and change its settings with `update_web_widget`; the embed code, the avatar and removing it are in the app
- **Full steps:** https://docs.whatsable.app/features/website-chat.md, section "add-a-widget-to-your-website". For the person: https://docs.whatsable.app/features/website-chat#add-a-widget-to-your-website

## Ask website visitors to rate a conversation

- **What it is:** The website chat asks a visitor to rate the conversation from 1 to 5 stars once it goes quiet; the ratings show in the inbox.
- **Plan:** Every plan.
- **Who can do it:** Owners and admins change the widget settings. Anyone who can open the conversation sees its ratings.
- **Where:** Channels > the widget > Ratings
- **The agent can:** read a conversation's ratings with `list_conversation_ratings`; turn ratings on with `update_web_widget` (`rating_enabled`)
- **Full steps:** https://docs.whatsable.app/features/conversation-ratings.md, section "turn-on-ratings". For the person: https://docs.whatsable.app/features/conversation-ratings#turn-on-ratings

## Show a form in the website chat

- **What it is:** A form the AI agent shows a website visitor in the chat, such as booking details or a quote request; the answers land in the inbox and can update the contact.
- **Plan:** Plus, Pro, Agency, the 14-day trial and the Free plan. A form shows nowhere until it is turned on in the AI agent's Forms section, and only in the website chat.
- **Who can do it:** Owners and admins.
- **Where:** Settings > Forms > Create form
- **The agent can:** create the form with `create_chat_form` and let an agent show it with `add_ai_bot_chat_form`; read, change and delete forms with `list_chat_forms`, `get_chat_form`, `update_chat_form` and `delete_chat_form`
- **Full steps:** https://docs.whatsable.app/features/website-chat.md, section "show-a-form-in-the-chat". For the person: https://docs.whatsable.app/features/website-chat#show-a-form-in-the-chat

## See who a website visitor is

- **What it is:** A website chat conversation shows who the visitor says they are (name, WhatsApp number, email), whether each value is verified, their WhatsApp opt-in, the page they are on, what they searched for on the website, and what the website told the chat about them, such as their plan.
- **Plan:** Every plan.
- **Who can do it:** Anyone who can open the conversation.
- **Where:** Inbox > the website conversation > Website visitor
- **The agent can:** read the visitor's details, their verification and their page with `get_web_visitor`
- **Full steps:** https://docs.whatsable.app/features/website-chat.md, section "read-a-visitor-through-the-api-and-mcp". For the person: https://docs.whatsable.app/features/website-chat#read-a-visitor-through-the-api-and-mcp

## Send visitor data to the website chat

- **What it is:** A website sends facts about its visitor to the chat, such as their plan, with one line of code; the team sees them in the inbox, and the AI agent reads the ones the business allows.
- **Plan:** Every plan. By default the AI agent reads only data the website's server signed.
- **Who can do it:** Owners and admins change the widget settings. A developer adds the call to the website.
- **Where:** Channels > the widget > Privacy and files
- **The agent can:** choose what the agent reads with `update_web_widget` (`ai_visitor_data`, `ai_visitor_data_fields`, `private_visitor_data_fields`) and read the values with `get_web_visitor`
- **Full steps:** https://docs.whatsable.app/features/website-chat.md, section "send-data-about-the-visitor". For the person: https://docs.whatsable.app/features/website-chat#send-data-about-the-visitor

## Pause or resume a number

- **What it is:** Pause stops sending from a number and makes its chats read-only until Resume.
- **Plan:** Every plan.
- **Who can do it:** Owners and admins.
- **Where:** Channels > the number's menu > Pause or Resume
- **The agent can:** read each number's status with `list_numbers`
- **Full steps:** https://docs.whatsable.app/get-started/business-numbers.md, section "pause-unlink-or-delete-a-number". For the person: https://docs.whatsable.app/get-started/business-numbers#pause-unlink-or-delete-a-number

## Check a number's health with Meta

- **What it is:** What Meta last reported about a number: Available, Limited, Blocked or Not checked.
- **Plan:** Every plan.
- **Who can do it:** Owners and admins.
- **Where:** Channels > the number's menu > Check what Meta reports
- **The agent can:** nothing here; the person does it in the app.
- **Full steps:** https://docs.whatsable.app/get-started/business-numbers.md, section "what-meta-reports". For the person: https://docs.whatsable.app/get-started/business-numbers#what-meta-reports

## How many channels a plan includes

- **What it is:** How many channels the plan includes, the extra channels billed, and which channels cannot send.
- **Plan:** Every plan.
- **Who can do it:** Owners and admins open Channels.
- **Where:** Channels
- **The agent can:** nothing here; the person does it in the app.
- **Full steps:** https://docs.whatsable.app/get-started/business-numbers.md, section "how-many-channels-your-plan-includes". For the person: https://docs.whatsable.app/get-started/business-numbers#how-many-channels-your-plan-includes

## Activate a number added in Meta

- **What it is:** A number someone added in Meta's WhatsApp Manager shows Not activated: its messages are kept but hidden, it sends nothing and is not billed until the owner activates it.
- **Plan:** Every plan. Above the plan's count, activating bills it as an extra channel; the page states the price first.
- **Who can do it:** The owner.
- **Where:** Channels > Activate
- **The agent can:** nothing here; the person does it in the app.
- **Full steps:** https://docs.whatsable.app/get-started/business-numbers.md, section "numbers-added-in-meta". For the person: https://docs.whatsable.app/get-started/business-numbers#numbers-added-in-meta

## Disconnect Instagram or Messenger

- **What it is:** Disconnect an Instagram account or a Messenger Page; its conversations stay and it no longer counts toward the plan.
- **Plan:** Every plan. Also remove the Whatsable app in Meta, or the next Instagram or Facebook login connects it again. Not available through the API or MCP yet.
- **Who can do it:** The owner.
- **Where:** Channels > Disconnect on the account's row > Disconnect account
- **The agent can:** nothing here; the person does it in the app.
- **Full steps:** https://docs.whatsable.app/get-started/business-numbers.md, section "disconnect-an-instagram-account-or-a-messenger-page". For the person: https://docs.whatsable.app/get-started/business-numbers#disconnect-an-instagram-account-or-a-messenger-page
