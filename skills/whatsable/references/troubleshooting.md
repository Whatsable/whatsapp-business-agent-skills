<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Troubleshooting

From the Whatsable docs. When the connection itself fails, start here; when a message failed, read its code in the error files.

## Troubleshooting the MCP server

### The app cannot connect

- **Claude:** you must choose **Register automatically** as the OAuth client. Remove the connector and add it again. See [Connect Claude](https://docs.whatsable.app/mcp/connect/claude).
- **Check the URL:** it is `https://api.whatsable.app/mcp`, or `https://api.whatsable.app/mcp/whatsapp` or `https://api.whatsable.app/mcp/instagram` for [one channel](https://docs.whatsable.app/mcp#one-channel-at-a-time).
- **Check the transport:** choose HTTP or Streamable HTTP, not SSE. In the Gemini CLI, use `httpUrl`, not `url`.
- **The app has no browser:** sign-in opens a browser on the same computer. On a server or over SSH, [use an API key](https://docs.whatsable.app/mcp/manage-access#connect-with-an-api-key-instead).

### The sign-in page refuses

- **"Only owners and admins of an organization can connect an AI app to it."** or **"Only owners and admins can connect an AI app."**: ask an owner of the organization to connect the app, or to make you an admin. The list shows only organizations you own or administer.
- **An organization is greyed out, "Plan not active":** renew the plan in **Billing**, or choose another organization.
- **An organization is greyed out, "Plan does not include the API":** its plan, Bulk Message, does not include the MCP server. Change the plan in **Billing**, or choose another organization.
- **"This link has expired":** you took more than ten minutes. Go back to the AI app and start connecting again.

You do not need a WhatsApp number to connect: the app can use every number you connect later.

### A tool is missing

The assistant sees every tool its address serves. One outside its access says so, as in "Needs ai:configure, which this connection lacks", and a call to it is refused with nothing sent or changed. The refusal names the missing permission and links where the owner grants it. To give an AI app more, the owner uses **Change access** on its row in **Connect your AI**, with no reconnect. See [Change what an app can do](https://docs.whatsable.app/mcp/manage-access#change-what-an-app-can-do). An API key keeps its access: create a new key on **API keys**.

If a tool is not listed at all, check the address first: the one-channel addresses [leave some tools out](https://docs.whatsable.app/mcp#one-channel-at-a-time). Otherwise your AI app may hold an old list. Start a new chat, or refresh the app in its settings (ChatGPT needs **Refresh**).

### A send is refused before it goes out

Whatsable checks a send before it reaches WhatsApp. When a check fails, the tool answers with an error that names the problem and how to fix it, and nothing is sent. The most common ones:

- **The 24-hour window is closed.** A text or media message reaches a person only within 24 hours of their last message. Send an approved template instead. See [The 24-hour window](https://docs.whatsable.app/mcp/concepts#24-hour-window).
- **A template variable is missing.** Ask the assistant to read the template first, then send again.
- **The number cannot send right now.** Check the number in **Channels**.

### A message comes back "Not sent"

Whatsable sent the message, and WhatsApp refused it. The result says why and whether a retry can work. Nothing reached the person.

**"Not sent, or not confirmed"** is different: WhatsApp did not answer in time, so the message may still arrive. Don't send it again until you know it did not arrive. Ask the assistant to check the message a little later.

A send that succeeds means WhatsApp accepted the message, not that it was delivered. Ask the assistant to check the message later: it shows delivered, read or failed. [Not sent results](https://docs.whatsable.app/mcp/concepts#not-sent) explains more.

### A tool answers with an error

| The error starts with | What it means |
| --- | --- |
| **No active plan** | The organization's plan is not active. Renew it in **Billing**. |
| **Feature not in your plan** | The plan does not include what this tool uses, and the error names the feature, such as the team inbox on the Free plan. Change the plan in **Billing**. |
| **Free plan contact limit reached** | The send would reach a new person beyond the Free plan's limit. A reply to someone already messaged still sends. |
| **Number over the plan** | The plan does not include this channel. It receives messages and sends nothing. Change the plan in **Billing**, or disconnect another channel. |
| **Extra channel not billed** | This extra channel's charge has not gone through. It receives messages and sends nothing until the owner fixes the card in **Billing**. |
| **Number not allowed for this key** | The connection does not include that number or channel, or the change needs a connection on every number, such as the first limit on a label. Revoke it in **Connected AI apps**, then connect again and choose the channel, or **All channels**. |
| **Input validation error** | The assistant sent a field the tool does not have, often a misspelled filter. Nothing ran. Ask it to try again; the error names the field. |
| **Too many requests** | The connection hit a rate limit. The error says how many seconds to wait. Each connection has the same limits as an API key. |

### The app asks you to sign in again

- **Someone revoked the connection** in **API keys** in the sidebar, then **Connected AI apps**.
- **The person who approved it** is no longer an owner or an admin, or left the organization. Their connections stop at once. Someone else who is an owner or an admin connects the app again.
- **You did not use the app for 30 days.** The sign-in expired. Sign in again.

### The agent skill is not working

The skill is not the connection: the agent also needs the server connected, and an owner or an admin has to approve it. If the agent answers about Whatsable without calling a Whatsable tool, the server is not connected: connect it first. If the agent does not seem to know the skill, start a new chat, check that the folder `whatsable` is in its skills folder with `SKILL.md` at its top, and check that you did not install it twice, with a plugin and with `npx skills add`. [The agent skill](https://docs.whatsable.app/mcp/agent-skill#troubleshooting-and-questions) has the full list.

### Something else

Message us on WhatsApp from the help link in Whatsable, and tell us which AI app you use and what the assistant answered.

Source: https://docs.whatsable.app/mcp/troubleshooting

## Connect a number from a link

When your AI app is connected to Whatsable and your account has no WhatsApp number yet, the AI app can give you a link to connect one. The link opens a Whatsable page that runs Meta's signup. The person who opens it does not need a Whatsable account, so you can also send it to the teammate who manages the business's WhatsApp.

### What the link does

- **It connects one WhatsApp Business number** to the account that created the link. The page shows the account's name, so the person knows where the number goes.
- **It works for 24 hours**, or 1 hour to 30 days when asked. After that, the page says when it stopped.
- **Opening the page does not use the link up.** The link is used up only when a number connects through it. If Meta's signup is cancelled or fails, the same link still works.
- **A used link shows that it was used.** To connect another number, ask your AI app for a new link.
- **The number counts like any other number.** The [trial](https://docs.whatsable.app/mcp/plans) starts when the account connects its first number. On a plan that sells extra channels, a number above the channels the plan includes is billed as an [extra channel](https://docs.whatsable.app/get-started/business-numbers#extra-channels) when it connects, unless the link [never adds a charge](#a-link-that-never-adds-a-charge). The owners and admins are notified.

Only an AI app with **Full access** can create a link, because the link lets its holder add a number to your account. See [Access and connections](https://docs.whatsable.app/mcp/manage-access) for the access levels.

### Ask your AI app for a link

Ask in your own words, for example:

- "Give me the link to connect my WhatsApp number."
- "Send the WhatsApp connect link to ana@example.com."

Your AI app uses one tool, `create_number_connect_link`:

- **Without an email address**, it creates the link and gives it to you in the chat.
- **With an email address**, it also emails the link to that address and to you. The email names your account and says that you asked.

The email only sends the link. Whatsable does not send it on WhatsApp yet.

When your account has no number, the AI app offers the link as the first step of the [Get started workflow](https://docs.whatsable.app/mcp/workflows#get-started). At `/mcp`, during the trial, it also asks once whether the business has other numbers, and offers a link for each.

### Connect the number

**Open the link**

The page shows the account the number will join and when the link stops working.

**Choose Connect WhatsApp**

Meta opens a window. Sign in with Facebook, choose the business, and confirm the number. It takes about 5 minutes.

**Finish on the page**

The page says when the number is connected. If WhatsApp asks for the number's six-digit two-step PIN, the page shows a box for it. If the page shows a two-step PIN, save it: it is shown once.

### A link that never adds a charge

When the plan is full, what an ordinary link does depends on the plan. On a plan that sells [extra channels](https://docs.whatsable.app/get-started/business-numbers#extra-channels), the number connects and is billed as one. On the Free plan it connects but does not send. On Agency the connect is refused. A link made with `included_only` connects a new number only while the plan has a free channel, so it never adds a charge.

**Who gets one.** Every link your AI app creates at `/mcp/whatsapp` or `/mcp/instagram` is one ([One channel at a time](https://docs.whatsable.app/mcp#one-channel-at-a-time)). At `/mcp` the links are ordinary. From the API, send `"included_only": true`, for a WhatsApp number, for [Instagram](https://docs.whatsable.app/mcp/connect-channel), and for [an agency's client](https://docs.whatsable.app/features/agency-api#hand-the-new-client-a-connect-link).

**Use it when** the person who opens the link does not decide what you pay: a teammate, a client, or anyone who gets the link from an automated flow.

**What counts as free.** The channels your plan includes, plus the extra channels you already pay for, less the channels connected now. During a trial the plan's own count applies, not the higher number a trial lets you connect, because the channels above the plan are billed after the trial. On the trial with no card, Pro's count applies. If you later choose a plan that includes fewer channels, that plan bills the channels above its count. When a change to a smaller plan is scheduled, the smaller plan's count applies. While a payment is overdue, the extra channels do not count. The setup status your AI app reads at `/mcp/whatsapp` shows only how many channels are in use, with no limit.

**When the plan is full:**

- **Creating the link** answers `403 no_included_channel_left`, and no link is created.
- **Opening a link you already have** shows **No room for another channel**, with no connect button. The page names no price.
- **A connect that no longer fits** is refused, and nothing connects. The link keeps working until it expires.

**What to do then.** The owner checks the plan's channels in Whatsable, under **Channels**. On a plan that sells extra channels, the owner can connect the channel there, and the page states what it costs.

**When a disconnect frees a place.** Only when you pay for no extra channel and have no more channels connected than the count above. If you pay for extra channels, a disconnect lowers the number you pay for at once, so no place becomes free and you lose a working channel. If you are above the count, for example on a trial, one disconnect may not be enough.

**A WhatsApp number that stopped working can still be repaired.** It usually keeps its place in the plan, so reconnecting it needs no free channel. A number that was disconnected, in Whatsable or by removing Whatsable's access at Meta, gave up its place and counts as a new one. When the plan is full and you have such a number, the link can be created, and its page keeps the button and says that it can reconnect a channel but not add one. If the reconnected channel cannot send yet, for example because an earlier charge for it failed, the page says so, and the owner checks it under **Channels**.

**An Instagram account that stopped working** is reconnected by the owner in Whatsable, under **Channels**. That needs no free channel either. Do not count on a link for it when the plan is full.

**When the login does not say which number it is for.** The WhatsApp Business app's login sometimes leaves the number out. Whatsable then looks at the WhatsApp Business Account the person shared, and reconnects the one number there that stopped working. A WhatsApp Business app number there that is new to Whatsable, or that was disconnected, comes first: with room in the plan it is the one that connects. On a full plan it is refused, and the page says that the link can only reconnect a channel the account already has. If two or more numbers there stopped working, or two or more are new, Whatsable does not guess between them: nothing connects, and the page says that it could not tell which number it was. Do not disconnect a working channel for it. The owner checks the numbers in Whatsable, under **Channels**. If one stays disconnected, contact Whatsable support.

**The exception.** In one rare case the connect itself can still lead to a charge. If another channel connects in the app, or the number of extra channels you pay for goes down, at the same moment as the link's connect, the organization can end one channel above its plan. That channel sends nothing until Whatsable's daily check bills it as an extra channel.

### From the API

The same link comes from [`POST /v1/number-connect-links`](https://docs.whatsable.app/api-reference/v1/numbers/create-number-connect-link). Send an empty body to get the link, or `email` (and an optional `name`) to email it. The API key must have Full access; a key with a list of scopes answers `403 insufficient_scope`. Optional fields set the expiry (`expires_in_hours`), revoke the open links (`revoke_previous`; a revoked link answers `410`), the page's `language`, https pages to open after success or failure, and `included_only`. With [white-label](https://docs.whatsable.app/features/white-label#the-connect-page), a client's page wears the agency's brand.

`included_only: true` makes a [link that never adds a charge](#a-link-that-never-adds-a-charge):

```bash
curl https://api.whatsable.app/v1/number-connect-links \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"included_only": true}'
```

When the plan has no free channel, and no number that needs repair, the answer is [`403 no_included_channel_left`](https://docs.whatsable.app/api/errors#no_included_channel_left). Do not retry it as it is. Check the plan's channels first: a disconnect [frees a place only in some cases](#a-link-that-never-adds-a-charge). Or, on a plan that sells extra channels, leave `included_only` out and accept that the number is billed.

Source: https://docs.whatsable.app/mcp/connect-number

## More help

- WhatsApp Cloud API error guides, for codes 10, 130429, 131026, 131037, 131047, 131049, 132001: https://docs.whatsable.app/whatsapp-error-<code>
- What are Whatsable and Meta messaging rate limits?: https://docs.whatsable.app/features/rate-limits
- Error Handling: https://docs.whatsable.app/features/error-handling
- Changelog: https://docs.whatsable.app/changelog
