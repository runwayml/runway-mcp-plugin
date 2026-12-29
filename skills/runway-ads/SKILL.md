---
name: runway-ads
description: Make static, UGC-style and video ads with Runway's Ad Director, or translate an existing ad image. Use when the user asks for an ad, commercial, ad creative or campaign, a product ad from a photo or product page link, a new size or version of an ad, or the same ad in another language.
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

1. Call `create_ad` with the user's request in their own words, plus any product photo or logo they gave you. Do not write the script or prompts for it.
2. Follow the run with `get_agent_run`. Ad Director asks questions along the way: pass them to the user and send the reply with `answer_agent_run`. Once generation starts, call `show_agent_run` once to show progress.
3. Get the user's approval before any step that spends credits.
4. For notes on a run, use `message_agent_run`. To stop it, use `cancel_agent_run`.

Do not start a second `create_ad` for the same ad while a run is in progress.
