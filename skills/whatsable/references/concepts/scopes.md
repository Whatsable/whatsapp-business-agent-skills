<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Access and scopes

A connection holds the access it was given when it was connected. Every tool is listed, and a tool it has no scope for says so: a call to it is refused, naming the missing permission and the page where the account owner grants it.

Full access holds every scope, including those added later. Send and read holds every scope except templates:write, labels:write, broadcasts:write, ai:configure, webhooks:manage, office_hours:write, pipedrive:write and monday:write: it reads, sends, updates contacts and switches the AI on or off, but cannot create templates, labels or broadcasts, change AI bots, the office hours or Pipedrive settings, or manage webhooks. Read only holds numbers:read, templates:read, messages:read, contacts:read, broadcasts:read, ai:read, members:read, office_hours:read, pipedrive:read and monday:read: it sends and changes nothing.

To change an AI app's access, the account owner changes it on the Connect page of the Whatsable console (Change access), with no reconnect; the next call uses the new access. A connection made with an API key holds that key's scopes, which never change: the owner creates a key with the access needed, on the API keys page.

An AI app connection approved for All channels (or All numbers, before the page listed other channels) reaches every Instagram account, Facebook Page and website chat. One approved for Only these channels reaches the ones the person ticked; one limited to numbers sees WhatsApp only. To add a channel, revoke it and connect again, ticking it. A connection made with an API key reaches the accounts that key may use, set on the API keys page.

No connection can change the team. list_members reads it, but inviting someone, changing a role and removing someone need the person signed in to Whatsable, under Team, because a seat is billed and a role grants privileges.

Docs: https://docs.whatsable.app/mcp/concepts#scopes
