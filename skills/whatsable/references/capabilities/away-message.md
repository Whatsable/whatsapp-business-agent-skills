<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Away message

Read and change the office hours, the away message and its dated exceptions, and add or remove their files.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `get_office_hours` | Get Office Hours | office_hours:read | yes | yes | yes |
| `update_office_hours` | Update Office Hours | office_hours:write |  |  | yes |
| `add_away_message_file` | Add Away Message File | office_hours:write |  |  | yes |
| `remove_away_message_file` | Remove Away Message File | office_hours:write |  |  | yes |

## `get_office_hours`

Office hours and the away message: hours, texts, dated exceptions and files. Long exception texts: `exception_id` reads one in full and lists the others. Its `updated_at` is update_office_hours' `version`.

Reads only.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `exception_id` | string |  |  |

## `update_office_hours`

Save office hours and the away message for every number. Omitted reply_to_ad_leads, day_hours, exceptions, caption ids and file_order stay. A version conflict if it changed since.

Changes or deletes data: it cannot be undone.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `version` | value | yes | get_office_hours' `updated_at`. Null only when it answered office_hours_not_found. |
| `enabled` | boolean | yes | Off: nothing is sent outside hours. |
| `timezone` | string | yes | IANA name. |
| `days` | array of integer | yes | Open days, 0 (Sunday) to 6. Empty: never open. |
| `start_minute` | integer | yes | Opens, minutes after local midnight (540 = 09:00). |
| `end_minute` | integer | yes | Closes. Before start_minute: crosses midnight. |
| `auto_reply_message` | string | yes | The away message. Blank only with files. |
| `keep_alive_after_minutes` | value | yes | Minutes after the customer's last message to send keep_alive_message. Null: none. |
| `keep_alive_message` | value | yes | Text only. Null exactly when keep_alive_after_minutes is. |
| `reply_to_ad_leads` | boolean |  | Also answer people who came from an ad. |
| `day_hours` | array of object |  | Own hours for some days. [] clears. |
| `auto_reply_caption_file_id` | value |  | A file of the away message carrying its text as caption, or null: text first, alone. |
| `exceptions` | array of object |  | Dated hours, such as a holiday. Replaces the whole list; a dropped exception loses its files. |
| `file_order` | array of object |  | Send order per message: listed files first. Never removes a file. |

## `add_away_message_file`

Add a file (≤1 MB, base64) to the away message, sent with it from the next one on. At most 10 per message; larger files: in the app.

Acts once per call.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `filename` | string | yes |  |
| `mime_type` | string | yes |  |
| `content_base64` | string | yes |  |
| `exception_id` | string |  | That exception's own message. Absent: the ordinary one. |

## `remove_away_message_file`

Remove a file from the away message at once; a text it captioned is then sent on its own.

Changes or deletes data: it cannot be undone.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `file_id` | string | yes |  |

Docs: https://docs.whatsable.app/mcp#away-message
