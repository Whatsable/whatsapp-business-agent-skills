<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Pipedrive

Read whether Pipedrive is connected, and turn filling empty contact names from Pipedrive on or off.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `get_pipedrive` | Get Pipedrive | pipedrive:read | yes | yes | yes |
| `update_pipedrive` | Update Pipedrive | pipedrive:write |  |  | yes |

## `get_pipedrive`

Whether Pipedrive is connected, the contact-name switch, each connected account's sync settings, and the pipelines.

Reads only. It needs Pipedrive in the plan: Pro, Agency and the 14-day trial.

No parameters.

## `update_pipedrive`

Change Pipedrive settings: contact names, and per account what is written and created. Read get_pipedrive first.

Changes or deletes data: it cannot be undone. It needs Pipedrive in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `fill_empty_contact_names` | boolean |  | Copy a matched Pipedrive person's name onto a contact whose name is empty. Does not overwrite a name that is already there. |
| `activity_channel_account_ids` | array of string |  | Replaces the chat accounts that write to Pipedrive, by channel account id. Only later messages are written. |
| `accounts` | array of object |  | Accounts to change. An account not listed, and a field not sent, stay as they are. |

Docs: https://docs.whatsable.app/mcp#pipedrive
