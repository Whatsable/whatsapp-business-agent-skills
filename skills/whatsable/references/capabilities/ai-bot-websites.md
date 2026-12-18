<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# AI bot websites

The websites an AI bot learns from: add, read again, exclude pages, edit what it knows.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `list_ai_bot_websites` | List AI Bot Websites | ai:read | yes | yes | yes |
| `add_ai_bot_website` | Add AI Bot Website | ai:configure |  |  | yes |
| `update_ai_bot_website` | Update AI Bot Website | ai:configure |  |  | yes |
| `refresh_ai_bot_website` | Refresh AI Bot Website | ai:configure |  |  | yes |
| `remove_ai_bot_website` | Remove AI Bot Website | ai:configure |  |  | yes |
| `list_ai_bot_website_pages` | List AI Bot Website Pages | ai:read | yes | yes | yes |
| `set_ai_bot_website_page` | Set AI Bot Website Page | ai:configure |  |  | yes |
| `get_ai_bot_website_document` | Get AI Bot Website Document | ai:read | yes | yes | yes |
| `update_ai_bot_website_document` | Update AI Bot Website Document | ai:configure |  |  | yes |
| `review_ai_bot_website_update` | Review AI Bot Website Update | ai:configure |  |  | yes |

## `list_ai_bot_websites`

The websites an AI agent learns from, with settings and status: `queued`, `processing`, `ready` or `failed`.

Reads only. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |

## `add_ai_bot_website`

Let an AI agent learn from a website's public pages, read in the background in minutes.

Acts once per call. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `url` | string | yes |  |
| `scope` | "page" or "site" | yes | `site`: also the pages it links to. |
| `page_limit` | integer |  |  |
| `cadence` | "once" or "daily" or "weekly" or "monthly" |  |  |
| `review_mode` | "auto" or "review" |  | `review`: updates wait for review. |
| `attested` | boolean | yes | true only if the person owns the site or may use its content. |

## `update_ai_bot_website`

Change a website's settings. Omitted fields stay; a new scope or page_limit reads it again now.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `website_id` | string | yes |  |
| `scope` | "page" or "site" |  |  |
| `page_limit` | integer |  |  |
| `cadence` | "once" or "daily" or "weekly" or "monthly" |  |  |
| `review_mode` | "auto" or "review" |  |  |

## `refresh_ai_bot_website`

Read a website again now. At most every 10 minutes and 3 times a day per agent.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `website_id` | string | yes |  |

## `remove_ai_bot_website`

Remove a website, its pages and its document from an AI agent.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `website_id` | string | yes |  |

## `list_ai_bot_website_pages`

A website's pages: read or not, facts in the document, and whether each may be excluded.

Reads only. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `website_id` | string | yes |  |

## `set_ai_bot_website_page`

Exclude a website page from the document now, or include it again from the next reading.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `website_id` | string | yes |  |
| `page_id` | string | yes |  |
| `excluded` | boolean | yes |  |

## `get_ai_bot_website_document`

One website's document, whole, and any update waiting for review.

Reads only. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `website_id` | string | yes |  |

## `update_ai_bot_website_document`

Replace a website's live document with your text. Later readings then wait for review.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `website_id` | string | yes |  |
| `text` | string | yes | The whole document. |
| `base_version` | integer | yes | live.version as read; 0 if none. |

## `review_ai_bot_website_update`

Publish or discard a website update that waits for review.

Changes or deletes data: it cannot be undone. It needs AI agents in the plan: Plus, Pro, Agency, the 14-day trial and the Free plan.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `bot_id` | string | yes |  |
| `website_id` | string | yes |  |
| `version` | integer | yes | pending.version as read. |
| `decision` | "publish" or "discard" | yes |  |

Docs: https://docs.whatsable.app/mcp#ai-bot-websites
