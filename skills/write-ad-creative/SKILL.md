---
name: write-ad-creative
description: Write ad copy and creative briefs grounded in Saisify research. Use when the user asks for Facebook, Instagram, TikTok or YouTube ad copy, hooks, headlines, primary text, ad angles, video scripts or a brief for an ad image or video, especially for their own offer or after researching competitors.
---

# Write ad creative

This skill produces written ad creative: hooks, primary text, headlines, calls to action, short video scripts and briefs for the visuals. The Saisify connector in this plugin does not create images or video, so never offer to generate them. Describe the visual in a brief the user can shoot or hand to a designer.

## 1. Get the offer straight

You need four facts. Ask only for the missing ones, in one message.

- **What it is:** "a 6-week online boxing course", not "a course".
- **Who it is for:** the buyer in their own words.
- **The main result:** what the buyer gets, with a number if the user has one.
- **The next step:** buy, book a call, join a waitlist, download a free guide.

Example question: "Who is this for, and what should someone do after clicking: buy, book a call, or grab a free guide?"

If the user has a Saisify app for this offer, call `list_apps` with `name_query` to find it, so the ads can point to its `live_url`.

## 2. Ground it in what is already working

If there is no research in this conversation yet, run the `research-ads-and-social` skill first with a narrow query for the offer. Use one or two searches, not a full report. Pull out:

- the three strongest hooks
- the angle most ads share (so you can either use it or deliberately avoid it)
- one gap nobody covers

## 3. Write the variations

Write five variations by default, each built on a different angle. Label each angle in plain words.

For each variation give exactly:

- **Hook** (first line, under 12 words)
- **Primary text** (40 to 90 words, short lines, one idea per line)
- **Headline** (under 8 words)
- **Call to action** (one of: Learn more, Sign up, Shop now, Book now, Get offer, Download)
- **Visual brief** (two sentences: what is on screen, and the first thing the viewer sees)

Angles to rotate through:

1. Objection removed ("You don't need an audience to sell a course.")
2. Specific result ("From zero to [number] sales in [time].") Fill in real numbers from the user only.
3. Curiosity ("The one page most course creators skip.")
4. Before and after ("I used to spend my weekends editing videos.")
5. Direct offer ("A 6-week boxing camp you can do in your living room.")

For a video ad, replace the primary text with a 20 to 40 second script: hook (0 to 3 s), problem (3 to 10 s), turn (10 to 25 s), call to action (last 5 s).

## 4. Check before you hand it over

Go through each variation:

- Every claim is true and comes from the user. Never invent income figures, testimonials, client names or results.
- No copy lifted from a competitor's ad.
- No "guaranteed results", no before-and-after body claims, no personal attributes ("Are you depressed?"). Ad platforms reject these.
- Each hook would make sense with the sound off.

## 5. Offer the next step

End with one question, for example: "Want me to ask Saisify to build the landing page these ads point to?" If yes, use the `build-and-publish-apps` skill.
