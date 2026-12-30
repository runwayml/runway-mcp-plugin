---
name: runway-serials
description: Make a microdrama, short drama or web series in vertical episodes with recurring characters, using Runway Serials. Use when the user asks for a microdrama, short drama, vertical drama, mini series, web series, soap opera or any story told in episodes, wants plot ideas for one, or wants to continue a saved series.
---

# Runway Serials

Serials tools are available in Grok Bot. If `microdrama_open_series` is not in your tool list, say that Serials is not available here, offer one `generate_video` clip instead and wait for the user to choose.

> Not for: a single video with several scenes. Use `generate_multishot_video`.

## Steps

1. **Start.** With no story yet, call `microdrama_open_series` with `ideas: true`. If no card appears, list the plots in chat, or only those that fit the kind of story asked for. Ask the user to pick one or describe their own. With a story, premise or script, go straight to step 2. To continue a series, call `microdrama_open_series` without `ideas`.
2. **Plan.** Save one episode at a time with `microdrama_save_plan`. Saving is free.
3. **Generate.** Call `microdrama_generate` for one step at a time: `cast`, `preview` or `final`. Before each step, show the plan and its exact price and wait for a clear yes. If the user already approved that step on a card, do not ask again.
4. **Check.** Use `microdrama_open_series` to see progress. It is free.

## Rules

- Episodes are vertical 9:16 only. If the user wants another shape, offer a vertical Serial or a one-off clip and let them choose.
- Follow the approval instructions in the latest result. A yes covers only the step and price the user saw.
- If a Serials tool refuses, do not retry with a different tool. Explain it and ask what the user wants.
