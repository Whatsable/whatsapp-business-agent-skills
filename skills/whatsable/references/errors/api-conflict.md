<!-- Generated from the Whatsable product sources. Do not edit: changes are overwritten. -->

# Whatsable API errors: conflicts

A tool that fails answers one of these codes, with its meaning and how to fix it. `insufficient_scope` and `feature_not_in_plan` are access and plan, not a fault: say what is missing. A failed send names Meta's code: read it in the WhatsApp error files.

| Code | HTTP | Meaning | How to fix | Who fixes it | Retry helps |
|---|---|---|---|---|---|
| `idempotency_key_reused` | 409 | This Idempotency-Key was already used in the last 24 hours with a different request body. | Use a new Idempotency-Key for a different request. Reuse a key only to retry the exact same request. | The request or the account must change | no |
| `idempotency_request_in_progress` | 409 | A request with this Idempotency-Key is still being processed. | Wait the seconds in Retry-After and retry with the same key. You will get the first request's answer. | The request or the account must change | yes |
| `template_name_conflict` | 409 | A template with this name and language already exists on this WhatsApp Business Account. | Choose another name, or use the existing template (GET /v1/templates?name=...). | The request or the account must change | no |
| `template_waba_not_connected` | 409 | No number of this template's WhatsApp Business Account is connected to Whatsable, so Whatsable cannot ask Meta to delete the template. Nothing was deleted. | Connect a number of that WhatsApp Business Account again, then retry. To remove the template from Whatsable only, delete it under Templates in the Whatsable dashboard, which asks you to confirm. It may still exist at Meta. | The request or the account must change | no |
| `template_used_by_broadcast` | 409 | A broadcast has used this template, so it cannot be deleted. A broadcast keeps the template it sent, in every status, finished ones included. Nothing was deleted, at Meta or in Whatsable. | Keep the template. To change what it says, duplicate it, submit the copy and use the copy from now on. | The request or the account must change | no |
| `label_name_conflict` | 409 | A label with this name already exists in the organization. Names are compared ignoring case and accents. | Choose another name, or use the existing label (GET /v1/labels). | The request or the account must change | no |
| `ai_bot_name_conflict` | 409 | Another AI bot in the organization already has this name. | Choose another name, or change the existing bot (GET /v1/ai-bots). | The request or the account must change | no |
| `external_id_in_use` | 409 | Another client organization of this agency already carries this external_id. An external_id is unique among one agency's clients. Nothing was changed. | Find the client that carries it with GET /v1/agency/clients?external_id=, or choose another external_id. | The request or the account must change | no |
| `webhook_url_conflict` | 409 | The agency already has an agency webhook with this URL. Nothing was created. | Use the existing webhook (GET /v1/agency/webhooks), or delete it first and add the URL again. | The request or the account must change | no |
| `chat_form_name_conflict` | 409 | Another website chat form in the organization already has this name, ignoring case and accents. | Choose another name, or change the existing form (GET /v1/chat-forms). | The request or the account must change | no |
| `ai_rating_proposal_conflict` | 409 | The suggestion was already applied or discarded, none waits for a decision, or the rating changed meanwhile. Nothing was changed. | Read the rating again (GET /v1/ai-ratings/{id}). After an applied or discarded suggestion, a new one needs a new rating in the app. | The request or the account must change | no |
| `ai_website_conflict` | 409 | This AI bot already has this website, or a website of the bot that reads the whole site already reads this address (`details.covered_by`). Nothing was added. | Use the website the bot has. To read the address on its own, remove the website that covers it first. | The request or the account must change | no |
| `ai_website_document_conflict` | 409 | The website's document changed since the version you read: a reading of the website or someone on the team got there first. Nothing was changed. | Read the document again (GET /v1/ai-bots/{id}/websites/{website_id}/document), then send your change with the version it shows. | The request or the account must change | no |

Docs: https://docs.whatsable.app/api/errors
