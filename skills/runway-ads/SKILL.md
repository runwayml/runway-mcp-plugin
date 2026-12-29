---
name: runway-ads
description: Make static, UGC-style and video ads with Runway's Ad Director, or translate an existing ad image. Use when the user asks for an ad, commercial, ad creative or campaign, a product ad from a photo or product page link, a new size or version of an ad, or the same ad image in another language.
---

# Runway ads

> Not for: product shots or product videos the user does not call an ad. Use the `runway-media` skill.

## Pick the tool

| Intent | Tool |
| --- | --- |
| A new still or video ad, or a resize or revision of one | `create_ad` |
| The same ad image in another language, nothing else changed | `localize_ad` |

Use the generation tools for an ad only when `create_ad` is not in your tool list, or the user wants to direct each shot.

## Work with Ad Director

1. If the chat does not say where the ad will run, ask once: Google, LinkedIn, Meta or TikTok. They can pick several, or skip the question.
2. Upload any product photo or logo first (`init_upload`, then `complete_upload`).
3. Tell the user that a run uses credits from the start, for its messages as well as its generations. Then call `create_ad` with their request in their own words as `brief`, the `platforms` they chose, and the uploaded files as `asset_ids`. Do not write the script or prompts for it.
4. Follow the run with `get_agent_run`. Ad Director asks questions along the way: pass every one to the user and send the reply with `answer_agent_run`. Never approve a plan, a generation or more spending for them. Once generation starts, call `show_agent_run` once to show progress.
5. For notes while a run is in progress, use `message_agent_run`. To stop it, use `cancel_agent_run`. Do not start a second `create_ad` for the same ad.
6. After a run ends, a change is a new run that uses more credits. Unless the user already agreed to that, ask first. Then call `create_ad` with the change and the earlier ad's asset ids.

`localize_ad` works on images only. If the user wants a video ad translated, say that is not supported yet.
