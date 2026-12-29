---
name: runway
description: Make and edit video, ads, images, voiceovers, music and 3D models with the connected Runway MCP tools.
---

# /runway

Natural-language entrypoint for Runway. Interpret the request, keep the user's constraints (ratio, duration, model, references), and treat the live Runway MCP tool descriptions as the source of truth for parameters and defaults.

## Usage

```
/runway <natural language request>
```

## Examples

```
/runway Make a cinematic hero image of a glass water bottle on wet slate, 16:9
/runway Animate this product shot — slow push-in, 5s, 9:16
/runway Remove the person in the left background of this clip, keep everything else
/runway Expand this vertical video to 16:9
/runway Turn https://example.com/product into a 15s video ad
/runway Make this photo say "Welcome to the shop"
/runway Combine these three clips and add music
/runway Localize this ad into Spanish
/runway Write a 30s upbeat synth track for a launch video
/runway Start a microdrama about two rival bakers
/runway Find the beach video I made last month
/runway How many credits do I have left?
```

## Routing

- **An ad**, from a brief, product photo or product page link, or a new version of one → `create_ad`, then follow it with `get_agent_run`.
- **Microdrama, short drama, web series or any story in episodes** → `microdrama_open_series` for ideas or a saved series, `microdrama_save_plan` for a new story. Available in Grok Bot.
- **One image** → `generate_image`.
- **Video from text, or animate an image** → `generate_video` (pass the image as `startFrame`). **Restyle or transform a whole video** → `generate_video` with `referenceVideo`.
- **Targeted edit of existing footage** ("change only X, keep everything else") → `edit_video`.
- **Replace a person or character in a video** → `swap_character`.
- **Person or character speaking a script or recording** → `generate_talking_video`.
- **Change a video's aspect ratio** (uncrop / outpaint) → `expand_video`.
- **Multi-scene story from one prompt** → `generate_multishot_video`.
- **Combine clips** → `stitch_videos`. **Add music, a voiceover or effects to a video** → `add_audio_to_video`. **Captions** → `transcribe_media`, then `add_captions`.
- **Translate an existing ad into another language** → `localize_ad`.
- **Music** → `generate_music`. **Sound effect** → `generate_sound_effect`. **Voiceover** → `generate_speech`. **3D model** → `generate_3d_model`.
- **Cleanup and finishing** → `remove_image_background`, `remove_video_background`, `upscale_image`, `upscale_video`, `enhance_frame_rate`, `convert_video_to_hdr`.
- **Describe or check a video, image or audio clip** → `analyze_video`, `analyze_image`, `analyze_audio`.
- **Saved Runway workflows** → `list_workflows`, `get_workflow`, `run_workflow`; author with `create_workflow` / `save_workflow_version` / `validate_workflow_graph`. Read the guides with `get_workflow_docs` first.
- **Use an earlier asset** → `search_asset`. **Let the user browse** → `show_library`.
- **Account, credits** → `whoami`, `list_workspaces`, `show_plans_and_credits`.

## Media inputs

- A public HTTPS URL or a Runway-hosted URL can be passed directly.
- A local file must be uploaded first: call `init_upload`, PUT the bytes to the returned URL(s), then `complete_upload`, and use the returned asset URL.
- When an image came from a previous Runway tool call, prefer passing its `taskId` over copying a long signed URL.
- Preserve every supplied reference and the role the user gave it (start frame, end frame, style reference, source video).

## Async results

Generation tools return immediately with a task ID. Tell the user generation is in progress; when an inline viewer is available it polls on its own. Otherwise check with `get_task` at a sensible interval — do not busy-loop.

Do not turn a simple generation into a multi-step workflow. Do not invent tool names, model IDs, parameters, or defaults; the MCP tool descriptions carry the current values. Generations use Runway credits: price large batches or expensive models with `estimate_cost` and confirm first.
