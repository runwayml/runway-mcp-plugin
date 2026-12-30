---
name: runway-serials
description: Make a microdrama, short drama or web series in vertical episodes with recurring characters, using Runway Serials. Use when the user asks for a microdrama, short drama, vertical drama, mini series, web series, soap opera or any story told in episodes, wants plot ideas for one, or wants to continue a saved series.
---

# Runway Serials

Make every microdrama, short drama or story told in episodes with the Serials tools. Never use `generate_video` or `generate_multishot_video` for one, even as a fallback.

If `microdrama_open_series` is not in your tool list, say that Serials is not available in this app but is available in Grok Bot. Do not offer a generated clip instead.

> Not for: a one-off video that is not a drama or part of a series. Use the `runway-media` skill.

## Steps

Serials is a guided flow of cards. Move the user from one card to the next.

1. **Plots.** With no story yet, call `microdrama_open_series` with `ideas: true` to open the plots card. Reply in one short line and let the user pick a plot or describe their own. Do not make up plots. To continue a series, call it without `ideas`, then with the `seriesId`.
2. **Cast and plan.** As soon as the user picks a plot or shares a story, premise or script, call `microdrama_save_plan`. Do not write the characters, outline or script in chat first. Follow the result to the cast card and then the plan card. Save one episode at a time. Saving is free.
3. **Generate.** The user approves each paid step on its card, or with a clear yes in chat after seeing the price. After a yes in chat, call `microdrama_generate` for that step: `cast`, `preview` or `final`. After a card approval, do not ask again. Follow the card's message.
4. **Check.** Use `microdrama_open_series` with the `seriesId` to see progress. It is free.

If no card appears, do the same steps in chat. List the plots, or only those that fit the kind of story asked for. Show the cast or plan with its exact price, and wait for a clear yes before each paid step.

## Rules

- Follow the instructions in the latest result. A yes covers only the step and price the user saw.
- Episodes are vertical 9:16 only. If the user asks for another shape, say so and offer a vertical Serial.
- If a Serials tool refuses, explain why and ask what the user wants. Do not switch to another tool.
