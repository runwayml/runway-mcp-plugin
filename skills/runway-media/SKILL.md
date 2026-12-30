---
name: runway-media
description: Make and edit AI video, images, voiceovers, music, sound effects and 3D models with Runway. Use when the user asks to make a video, animate a photo, create a talking avatar, swap a character, or edit, extend, join, caption, upscale or clean up footage. Also use to generate or edit an image, make a voiceover or song, analyze or transcribe media, or find earlier Runway work, credits or plan. For ads use runway-ads. For stories told in episodes use runway-serials.
---

# Runway media

> Not for: general questions about AI video that need no generation or account data. Not for: writing tasks with no media output.

The Runway MCP server (`https://mcp.runwayml.com/mcp`) provides the tools. Their descriptions carry the current models, ratios, durations and prices, so trust them over this file. When you are unsure which tool fits, call `get_skill` with `runway` for the current guide.

## Before you start

1. Runway MCP is connected and the user has signed in. If a tool returns an auth error, ask the user to reconnect the Runway plugin.
2. Confirm the deliverable: image, single video, multi-shot story, edit of existing footage, new ratio, or audio.
3. Generations use Runway credits. For anything beyond one quick generation, tell the user the cost and confirm. `estimate_cost` prices `generate_image` and `generate_video` only, and its media must already be on Runway. For other tools, use the cost in the tool's description.

## Pick the tool

For a microdrama, short drama or any story told in episodes, use the `runway-serials` skill, not the tools below.

For a social thumbnail or cover image, a mood board, or a new shape for an existing image, call `get_skill` with `social-thumbnail`, `mood-board` or `resize-image` first and follow it.

| Intent | Tool |
| --- | --- |
| New image, or an edit of one | `generate_image` (pass the source in `referenceImages`) |
| Text to video, photo to video | `generate_video` (`startFrame` for a photo) |
| Restyle a whole clip | `generate_video` with `referenceVideo` and `referenceVideoMode: "edit"` |
| Make a clip longer | `generate_video` with `referenceVideo` and `referenceVideoMode: "extend"` |
| Copy a clip's motion onto a character | `generate_video` with `referenceVideo` |
| Change one thing in a clip, keep the rest | `edit_video` |
| Replace a person or character in a clip | `swap_character` |
| New aspect ratio for a clip, without cropping | `expand_video` |
| One video with three to five connected scenes | `generate_multishot_video` |
| Person or character speaking a script or recording | `generate_talking_video`; save a reusable one with `create_character` |
| Join clips / add sound to a clip / grab a frame | `stitch_videos` / `add_audio_to_video` / `extract_frame` |
| Captions | `transcribe_media`, then `add_captions` |
| Voice / music / sound effect | `generate_speech` (`search_voices` to choose a voice) / `generate_music` / `generate_sound_effect` |
| Speech in another language, as audio | `translate_video_audio` |
| 3D model | `generate_3d_model` |
| Background removal | `remove_image_background`, `remove_video_background` |
| Higher resolution / frame rate / HDR | `upscale_image`, `upscale_video` / `enhance_frame_rate` / `convert_video_to_hdr` |
| Describe or check a video, image or audio clip | `analyze_video`, `analyze_image`, `analyze_audio`. These use credits: if you can already see the image, answer from it |
| Which models exist / one model's options | `list_models` / `get_model` |
| Use an earlier asset / let the user browse | `search_asset` / `show_library` |
| Brand assets | `list_brand_kits`, `get_brand_kit` |
| Share link | `share_asset`, only when the user asks |
| Account, credits, plan | `whoami`, `list_workspaces`, `show_plans_and_credits` |

## Inputs

- Public HTTPS or Runway-hosted URLs pass straight through.
- Attachments and local files: `init_upload` → PUT the bytes to the returned URL(s) → `complete_upload` → use the returned asset URL, and the asset ID where the tool takes one.
- Output of an earlier Runway call: pass its `taskId` where the tool accepts one instead of copying a signed URL.
- Never pass local filesystem paths as URLs.
- With `referenceVideo`, pass `durationSeconds` when you know it. An unknown length can cost more. Leave out `referenceVideoMode` if the user chose a model that does not take it.
- If a start frame's shape differs from the ratio the user asked for, say the video may follow the photo's shape and get an OK before generating.

## Results

Generation tools return a task ID immediately. Say generation is in progress. Where an inline viewer renders, it updates by itself. Otherwise call `get_task` at a reasonable interval and report the asset URL. On `task_failed`, relay the `title` and `hint` rather than retrying blindly.

## Don't

- Invent model IDs, ratios, durations or defaults. Omit a parameter to get the tool's default.
- Switch a model the user chose without asking.
- Escalate a simple request into a workflow graph.
- Mention provider-specific storage services. Say "Runway-hosted asset".
