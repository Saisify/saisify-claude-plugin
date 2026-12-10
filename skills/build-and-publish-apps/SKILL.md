---
name: build-and-publish-apps
description: Build, change, preview and publish Saisify websites, sales funnels, online courses, membership sites and business apps, connect custom domains, and read their page views, leads and orders. Use when the user asks Saisify to build or edit a site or funnel, wants a preview link, wants to publish or take a site offline, set up a domain or sending domain, or asks how a funnel is performing.
---

# Build and publish apps

Saisify builds the app. Your job is to pass the user's request to Saisify clearly, follow the build, bring every question and approval back to the user, and never make anything public without their explicit OK.

## 1. Find the app or start a new one

- For an existing app, call `list_apps` with `name_query` set to a word from the app's name. If more than one matches, ask which one, listing the names.
- To find an earlier conversation, call `list_chats` with `app_id` or `title_query`, then `read_chat`.

## 2. Send the request

Call `chat` with:

- `message`: the user's request in plain words, with the details they gave. Say what they want, not how to build it.
  - Good: "Build a one-page sales funnel for a 6-week online boxing course at $97. Audience: beginners aged 25 to 40. Include a pricing section, three FAQs and a checkout."
  - Weak: "Make a landing page."
- `app_id` when changing an existing app, or `chat_id` to continue a chat. Never both. Omit both for a new build.
- Leave `model` and `effort` out unless the user asks for a specific one.

One change per message. If the user lists five changes, send the most important one first, then the next after it lands.

## 3. Follow the build

1. Call `wait_for_chat` with the `chat_id`. If it returns still working, call it again.
2. When it stops, call `check_progress`.
3. If it shows build questions, show the user each question with its options, word for word. Then call `answer_questions` with the `chat_id`, `card_id` and the user's answers (up to three per call). Never answer for the user.
4. If it shows `needs_you`, follow `next_step`. If `can_continue` is false, ask the user for what is needed.
5. If Saisify proposes a plan, call `list_approvals` with the `app_id`, show the user the plan, and ask: "Saisify wants to go ahead with this plan. Approve it?" Call `decide_approval` with `kind: "plan"` only after a clear yes or no.

If the user wants to stop, call `stop_chat`.

## 4. Show a preview

Call `get_app_preview_link` with the `app_id`. Give the user `preview_url` when present (it works for up to two hours), otherwise `open_link`. Call again for a fresh link instead of reusing an old one.

## 5. Publish

Publishing makes a site public. Follow these steps exactly:

1. Call `publish_app` with `app_id` and `action: "review"`.
2. Show the user the `version_number` and `open_link`, and ask: "Publish version [number] of [app name] so anyone can see it?"
3. Only after a clear yes, call `publish_app` with the same `app_id`, `action: "publish"`, the returned `version_id`, `confirm_publication: true`, and `release_id` if the review gave one.
4. `published` means it is live. Share `live_url` only if it has an address. `queued` means pending: check once later with `action: "status"` and the `publication_id`. Do not poll in a loop.

If the version changes after the review, review again and ask again.

To take a site offline, use `action: "unpublish"`, show the `version_number` and `live_url`, get a clear yes, then repeat with the returned `release_id` and `confirm_unpublication: true`. Saved versions and data stay.

## 6. Custom domain

1. Call `get_app_domains` to see what is set up.
2. Confirm the exact address with the user. For a root domain, say that it connects both the root domain and its www address, and ask for an OK.
3. Call `connect_app_domain` with `app_id` and `hostname`.
4. Show the DNS records from the result as a table (type, name, value) and tell the user to add them at their domain registrar.
5. Later, call `check_app_domain` with the `domain_id` to see if it verified.

## 7. Sending domain for the app's emails

Call `get_email_domains`. Only a verified domain can be chosen. If one is pending, call `check_email_domain` with its hostname and show which DNS records are still missing. Set it with `set_app_sending_domain` once the user picks one.

## 8. Results

Call `get_app_results` with `app_id` and `period` (`7d`, `30d` or `90d`). Report page views, leads and orders in one short table, then one sentence on what stands out.

## Rules

- Never call `publish_app` with `confirm_publication`, `decide_approval`, or `connect_app_domain` without the user's explicit OK in this conversation.
- Don't retry a failed publish automatically. Check status once and tell the user.
- If the user is out of credits, call `read_credits` and tell them their balance.
