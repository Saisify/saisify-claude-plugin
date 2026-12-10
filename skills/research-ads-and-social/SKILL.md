---
name: research-ads-and-social
description: Research competitor ads and social posts with Saisify. Use when the user wants to see which ads are running in a niche, find long-running or high-impression ads, find trending TikTok, Instagram Reels, X or YouTube posts, transcribe a video's hook or script, or understand what content is working before writing ads or building a funnel.
---

# Research ads and social posts

Use the Saisify connector's `search_ad_library`, `search_social_posts` and `analyze_video` tools. Finish every research request with a short findings summary, never with a raw dump of results.

## 1. Pin down the brief

Before the first search, know three things. Ask only for what the user has not said.

- **Niche or offer**, as the buyer would type it: "meal prep for busy moms", not "nutrition".
- **Country**: default to the user's saved country by omitting `country`. Ask only if they mention a market.
- **Goal**: ads to model, content ideas, or both.

Example question: "Which market should I look at, the US or somewhere else? And are you after ads to model or post ideas?"

## 2. Search the ad library

Call `search_ad_library`:

- `query`: two to four words a buyer would use. Run two or three variations instead of one long phrase, for example `meal prep`, `meal prep coaching`, `healthy meal plan`.
- Leave `status` as `ACTIVE` and `sort` as `impressions` for "what is working now".
- Use `sort: "recent"` only when the user asks what is new.
- Set `exact: true` only for a brand or exact slogan.
- Set `media_type` to `VIDEO` or `IMAGE` when the user wants one format.
- Fetch a second page with `cursor` only if the first page has fewer than five relevant ads.

When a result shows when the ad started running, an ad still active after several weeks is usually profitable. Call those out first.

## 3. Search social posts

Call `search_social_posts` with `platform` and `mode`:

| User asks for | platform | mode | query |
|---|---|---|---|
| What's trending on TikTok | `tiktok` | `trending` | omit |
| Posts about a topic | any | `keyword` | the topic |
| A hashtag | `tiktok`, `instagram` or `youtube` | `hashtag` | the tag without `#` |
| Popular Reels right now | `instagram` | `trending` | omit |
| Conversation on X | `x` | `keyword` | the topic |

X supports keyword search only. For Instagram Reels keyword search, page with `page` (1 to 11), not `cursor`.

## 4. Transcribe the best videos

For the two or three strongest videos, call `analyze_video`:

1. Start: pass the video link and a new UUID as `request_id`.
2. Check: pass the returned `receipt_id` alone until it is finished.
3. Read: pass `receipt_id` with `read_text: true`. Follow `next_text_cursor` as `text_cursor` until it is null.

YouTube videos need captions. Tell the user if one has none and move on.

## 5. Report

Use this shape:

**What's working in [niche]**

- **Hooks:** quote the first line of the three best ads or videos word for word.
- **Angles:** the two or three promises that repeat (for example "results in 30 days", "no gym needed").
- **Formats:** talking head, screen recording, carousel, UGC testimonial.
- **Offers and CTAs:** price points, free trials, lead magnets you saw.
- **Gaps:** what nobody is saying that the user could own.

Then one line: "Want me to turn this into ad copy?"

## Rules

- Image and video links in results expire. Say so if the user wants to keep one.
- Quote competitors' copy only to analyze it. When writing for the user, write new copy and never copy an ad word for word.
- Keep each summary under 300 words unless the user asks for the full list.
