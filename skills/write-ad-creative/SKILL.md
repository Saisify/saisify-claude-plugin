---
name: write-ad-creative
description: Write ad copy, short video scripts and creative briefs for the user's own offer. Use when the user asks for ad copy, hooks, headlines, primary text, ad angles, a video script or a brief for an ad picture or video, especially when the ad should point to a page or funnel in their Saisify account.
---

# Write ad creative

This skill produces words: hooks, primary text, headlines, calls to action, short video scripts and briefs for the visuals. Finished ads, pictures, video and voice are made in Saisify itself, not on this connection. If the user asks for one, write the script or the brief here and tell them to order the ad in Saisify.

## 1. Get the offer straight

You need four facts. Ask only for the missing ones, in one message.

- **What it is:** "a 6-week online boxing course", not "a course".
- **Who it is for:** the buyer in their own words.
- **The main result:** what the buyer gets, with a number if the user has one.
- **The next step:** buy, book a call, join a waitlist, get a guide.

Example question: "Who is this for, and what should someone do after clicking: buy, book a call, or get your guide?"

If the user has a Saisify app for this offer, find it with `list_apps` and `name_query`. Read its pages with `list_project_files` and `read_project_file` so the ad says what the page says, and point the ad to its `live_url` when there is one. If a tool says that the account cannot do something, tell the user what it said and carry on with what they gave you.

## 2. Ground it in something real

Ask once whether the user has ads that already sell, competitor ads they like, customer reviews or messages. Work from what they paste. From an example, take the way it opens and the angle, never the words, names, numbers or story.

With no examples, write from the four facts and say so.

## 3. Write the variations

Write five variations by default, each built on a different angle. Label each angle in plain words.

For each variation give exactly:

- **Hook** (first line, under 12 words)
- **Primary text** (40 to 90 words, short lines, one idea per line)
- **Headline** (under 8 words)
- **Call to action** (one of: Learn more, Sign up, Shop now, Book now, Get offer)
- **Visual brief** (two sentences: what is on screen, and the first thing the viewer sees)

A hook gives the right person a reason to stay: a mistake they may be making, a claim that sounds wrong until it is explained, a question they want answered. It has to make sense to somebody who has seen nothing else. "Meet our new course" is an announcement, not a hook.

Angles to rotate through:

1. Objection removed ("You don't need an audience to sell a course.")
2. The mistake ("Most course pages explain the lessons. Buyers want to know what changes.")
3. Curiosity ("The one page most course creators skip.")
4. Proof (a real number, review or result from the user)
5. Direct offer ("A 6-week boxing camp you can do in your living room.")

For a video ad, replace the primary text with a script. Plan about 20 spoken words for every 8 seconds: hook first, then why it matters, then the product and how it helps, then one clear request. Write what is on screen beside each line, and keep sentences the way people talk.

## 4. Check before you hand it over

Go through each variation:

- Every claim is true and comes from the user. Never invent income figures, testimonials, client names or results.
- No copy lifted from a competitor's ad.
- No "guaranteed results", no before-and-after body claims, no personal attributes ("Are you depressed?"). Ad platforms reject these.
- Price, trial and refund terms match the page the ad points to.
- Each hook would make sense with the sound off.

## 5. Offer the next step

End with one question, for example: "Want me to build the landing page these ads point to?" If yes, use the `build-and-publish-apps` skill.
