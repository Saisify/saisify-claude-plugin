---
name: run-email-automations
description: Create, edit, publish, turn on or off and review email automations for a Saisify app, and review emails waiting for approval. Use when the user wants a welcome sequence, lead follow-up, abandoned-checkout or nurture emails, wants to change an automation's emails, decide how it sends, or asks how an automation is performing.
---

# Run email automations

Automations belong to an app. Every edit uses the revision values from `get_automation`, so read before you write. Nothing sends to customers until the user has chosen how sending works.

## 1. Pick the app

Call `list_apps` with `name_query`. If several match, ask which one. Then call `list_automations` with the `app_id` to see what already exists.

## 2. Create the draft

Start from a suggestion when one fits:

1. Call `list_automation_suggestions` with `app_id`.
2. Show the ones where `already_added` is false, by name and one-line description.
3. Call `create_automation` with only `app_id` and the chosen `suggestion_key`.

For a custom automation:

1. Call `get_automation_catalog` with `app_id` and read `authoring_guide`, the triggers and the message placeholders. Use only triggers and placeholders the catalog lists as available.
2. Call `create_automation` with `app_id`, a short `name`, and a `graph`: `version: 1`, a `trigger` object, and `steps` in order, each with a unique `id`.

Example welcome sequence graph:

```
{"version":1,"trigger":{"type":"contact_created"},"steps":[
  {"id":"welcome","type":"send_email","template":{"subject":"Welcome to [business name]","body_text":"Thanks for joining us. Here is what happens next."}},
  {"id":"pause","type":"wait_duration","amount":2,"unit":"days"},
  {"id":"follow_up","type":"send_email","template":{"subject":"Any questions?","body_text":"Reply to this email and we will help."}}
]}
```

If the result lists `problems`, fix them before publishing.

## 3. Write the emails

Write each email for the user's business, in their voice:

- **Subject:** under 50 characters, plain words, no clickbait.
- **Body:** short lines, one idea per line, one call to action.
- Use placeholders only from the catalog, and set a fallback for each with `update_automation_merge_field` if the user wants one (for example "there" for a missing first name).

Show the user every subject and body before saving them.

## 4. Edit a draft

1. Call `get_automation` with `app_id` and `workflow_id`.
2. To change a few fields, call `update_automation_draft` with `draft_revision` from step 1 and `edits`: each with a `step_id` and `changes` keyed by the exact `editable_fields`, for example `{"template.subject": "Your guide is inside"}`.
3. To replace the whole sequence, pass `graph` instead of `edits`.

Rename or describe it with `update_automation_settings`.

## 5. Publish and turn on

1. Call `get_automation` for fresh `draft_revision` and `edit_revision`.
2. Ask: "Publish this automation? It stays off until you turn it on."
3. Call `publish_automation` after a clear yes.
4. Ask how it should send, in these words:
   - **Just tell me:** tracks activity and sends no customer emails (`watch`)
   - **Ask me first:** queues each customer email for review (`approve`)
   - **Handle it:** sends eligible emails automatically (`handle`). A new automation needs its first batch approved before this.
5. Call `set_automation_delivery` with the chosen `level`, then `set_automation_state` with `on: true` and the `published_version` from `get_automation`, only when the user says to turn it on.

## 6. Review emails waiting for approval

Call `list_approvals` with `app_id`. For each item of kind `workflow`, show the review link and the email, and ask: "Send this email?" Call `decide_approval` with `approve` or `deny` only after the user answers. Never approve in bulk without a yes for the batch.

## 7. Results

Call `get_automation_results` with `app_id`, `workflow_id` and `frame` (`30`, `90`, `month` or `year`). To compare versions, get IDs from `list_automation_versions` and pass `version_id`. Report the counts in one short table and one sentence on what to change.

## Rules

- Never turn an automation on, switch it to `handle`, or approve an email without the user's explicit OK in this conversation.
- If a revision value is stale, call `get_automation` again and retry once.
