<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Agency clients

The agency's client organizations, their connect links and their usage. Each tool needs Full access.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `list_clients` | List Agency Clients | Full access only |  |  | yes |
| `create_client` | Create Agency Client | Full access only |  |  | yes |
| `create_client_connect_link` | Create Client Connect Link | Full access only |  |  | yes |
| `get_agency_usage` | Get Agency Usage | Full access only |  |  | yes |

## `list_clients`

The agency's client organizations: id, name, your `external_id`, status, hidden features, numbers, members and this month's use. Every other tool acts on the agency's own organization, never inside a client.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `external_id` | string |  | Only the client with this id of yours. |

## `create_client`

A new client organization the agency pays for and manages, with the agency's default access or a blueprint's setup (`blueprint_id`). `admin_email` invites the client's admin by email. Next: create_client_connect_link for its WhatsApp number.

Acts once per call.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `name` | string | yes |  |
| `external_id` | string |  | Your own id for it, such as a CRM record id. Unique among your clients. |
| `admin_email` | string |  | Invited as the client's admin. |
| `blueprint_id` | string |  | A client with `is_blueprint` true. Copies its agents as drafts, labels, saved replies, office hours and access; never contacts or numbers. |

## `create_client_connect_link`

A no-login link that connects a WhatsApp number to a client organization, in the agency's brand when white-label is on. `email` sends it, and a separate copy to the user.

Changes or deletes data: it cannot be undone.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `client_id` | string | yes | From list_clients. |
| `email` | string |  | The client's address. |
| `name` | string |  | For the greeting. |
| `expires_in_hours` | integer |  | Hours, 1-720. Default 24. |
| `revoke_previous` | boolean |  | The client's earlier open links stop working. |
| `success_redirect_url` | string |  | https page after connecting. |
| `failure_redirect_url` | string |  | https page offered on failure. |
| `language` | "en" or "es" or "pt" or "fr" or "de" or "it" or "ar" or "he" |  | Page language. |

## `get_agency_usage`

Each client's use in a month or a range of days: people, messages, AI conversations, numbers, members, seats, and the contacts it counted toward the agency's pool and its overage.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `period` | string |  | `YYYY-MM`. Absent, with no `from` and `to`: this month. |
| `from` | string |  | `YYYY-MM-DD` (UTC), with `to`, not with `period`. |
| `to` | string |  | Inclusive. At most 366 days. |
| `clients` | string |  | Client ids, comma separated. |

Docs: https://docs.whatsable.app/mcp#agency-clients
