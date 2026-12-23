<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Pipedrive

Read whether Pipedrive is connected, and turn filling empty contact names from Pipedrive on or off.

| Tool | What it does | Scope | Read only | Send and read | Full access |
|---|---|---|---|---|---|
| `get_pipedrive` | Get Pipedrive | pipedrive:read | yes | yes | yes |
| `update_pipedrive` | Update Pipedrive | pipedrive:write |  |  | yes |

## `get_pipedrive`

Whether Pipedrive is connected, and whether a Whatsable contact with no name takes the matched Pipedrive person's name. The switch defaults to off.

Reads only. It needs Pipedrive in the plan: Pro, Agency and the 14-day trial.

No parameters.

## `update_pipedrive`

Turn filling empty Whatsable contact names from Pipedrive on or off. Turning it on also fills contacts that are still unnamed. An existing name is never overwritten. Pipedrive must already be connected.

Changes or deletes data: it cannot be undone. It needs Pipedrive in the plan: Pro, Agency and the 14-day trial.

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `fill_empty_contact_names` | boolean | yes | Copy a matched Pipedrive person's name onto a contact whose name is empty. Does not overwrite a name that is already there. |

Docs: https://docs.whatsable.app/mcp#pipedrive
