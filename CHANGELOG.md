<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Changelog

The version covers the hand-written core of the skill: how it connects, its rules, and how it guides.
The reference files are regenerated from the Whatsable product sources on every release, with no new
version.

## 2.2.0

- A connection holds channels, not only numbers: an AI app can be given Instagram accounts, Messenger
  Pages and website chats when the person approves it.
- The page on approving an AI app and the channels it reaches is in the access reference, beside the
  scopes.

## 2.1.0

- Building an app no longer needs MCP: with a `WHATSABLE_API_KEY` secret the skill calls the API v1,
  starts with `GET /v1/me` and shows `error.code` and `how_to_fix` on a failure.
- The compatibility line says the MCP server or an API key.
- The rule about API keys now says: never ask for the key in a chat message; use the app's secret form.

## 2.0.0

- One skill, `whatsable`, that does everything the Whatsable MCP server can do and guides the person
  through everything else in the Whatsable app.
- Reference files for every MCP workflow, tool, concept and error code, generated from the product.
- Guides for each app feature: what it is, the plan, who can do it, where it is, and the docs steps.
- A Claude Code plugin and marketplace, and an Agent Plugins manifest for Cursor and Codex, that also
  connect the MCP server.
