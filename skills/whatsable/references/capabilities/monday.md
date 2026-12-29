<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# monday.com

Read and change what each account syncs to monday.com.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `get_monday` | Get monday.com | monday:read | yes | yes | yes |
| `get_monday_options` | Get monday.com Options | monday:read | yes | yes | yes |
| `update_monday` | Update monday.com | monday:write |  |  | yes |

## `get_monday`

Whether monday.com is connected, and each account's board mapping and sync settings.

Reads only. It needs Monday.com in the plan: Pro, Agency and the 14-day trial.

No parameters.

## `get_monday_options`

Workspaces, and with their ids the boards and columns, for update_monday.

Reads only. It needs Monday.com in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `workspace_id` | string |  | Also list this workspace's boards. |
| `board_id` | string |  | Also list this board's columns. |

## `update_monday`

Change monday.com settings: per account the board, columns and what is synced. Read get_monday first.

Changes or deletes data: it cannot be undone. It needs Monday.com in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `activity_sync_interval_minutes` | integer |  | 0, 10, 30 or 60. |
| `timezone` | string |  | IANA zone for activity timestamps. |
| `accounts` | array of object |  | Accounts to change. An account not listed, and a field not sent, stay as they are. Ids come from the settings and the options. |

Docs: https://docs.whatsable.app/mcp#monday
