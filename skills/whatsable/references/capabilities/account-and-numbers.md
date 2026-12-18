<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Account and numbers

Who this connection is, its setup stage and plan, its numbers and accounts on every channel, the team (read only), and links to connect WhatsApp or Instagram.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `get_account` | Get Account and Plan | none | yes | yes | yes |
| `get_setup_status` | Get Setup Status | none | yes | yes | yes |
| `list_numbers` | List WhatsApp Numbers | numbers:read | yes | yes | yes |
| `list_channel_accounts` | List Channel Accounts | numbers:read | yes | yes | yes |
| `list_members` | List Team Members | members:read | yes | yes | yes |
| `create_number_connect_link` | Create Number Connect Link | Full access only |  |  | yes |
| `create_channel_connect_link` | Create Channel Connect Link | Full access only |  |  | yes |

## `get_account`

The organization, its plan (`plan_active`, name, features) and this connection's scopes, numbers and default number. `plan_active` explains a `plan_inactive` error.

Reads only.

No parameters.

## `get_setup_status`

Where the account is in its setup, the next step, and the plan: each limit with its use, and the features it includes now.

Reads only.

No parameters.

## `list_numbers`

The WhatsApp numbers this connection can use: id, display name, phone and status. Only an `active` number sends.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `limit` | integer |  |  |
| `cursor` | string |  |  |

## `list_channel_accounts`

The accounts this connection can use on every channel, each with its status and default `ai_bot_id`. An account from create_channel_connect_link shows once connected, if this connection reaches all channels.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `channel` | "whatsapp" or "instagram" or "messenger" or "tiktok" or "web" or "all" |  |  |

## `list_members`

List the team: each member's name, email, role and numbers, and pending invitations. Read only: team changes are made signed in, under Team.

Reads only.

No parameters.

## `create_number_connect_link`

A no-login link to connect a WhatsApp number to this account. `email` sends it, and a separate copy to the user. A number above the plan's channels is billed as an extra channel when it connects, when the plan sells extra channels; a trial charges nothing.

Changes or deletes data: it cannot be undone.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `email` | string |  | A teammate's address. |
| `name` | string |  | For the greeting. |
| `expires_in_hours` | integer |  | Hours, 1-720. Default 24. |
| `revoke_previous` | boolean |  | Earlier open links stop working. |
| `success_redirect_url` | string |  | https page after connecting. |
| `failure_redirect_url` | string |  | https page offered on failure. |
| `language` | "en" or "es" or "pt" or "fr" or "de" or "it" or "ar" or "he" |  | Page language. |

## `create_channel_connect_link`

A no-login link to connect Instagram accounts; for WhatsApp, create_number_connect_link. Every account the person shares is added, each above the plan's channels billed as an extra channel when it connects; a trial charges nothing. `email` sends it, and a separate copy to the user.

Changes or deletes data: it cannot be undone.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `channel` | "instagram" | yes |  |
| `email` | string |  | A teammate's address. |
| `name` | string |  | For the greeting. |
| `expires_in_hours` | integer |  | Hours, 1-720. Default 24. |
| `revoke_previous` | boolean |  | Earlier open links of the channel stop working. |
| `success_redirect_url` | string |  | https page after connecting. |
| `failure_redirect_url` | string |  | https page offered on failure. |
| `language` | "en" or "es" or "pt" or "fr" or "de" or "it" or "ar" or "he" |  | Page language. |

Docs: https://docs.whatsable.app/mcp#account-and-numbers
