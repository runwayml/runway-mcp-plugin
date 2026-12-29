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
3. Generations use Runway credits. For anything beyond one quick generation, price it with `estimate_cost`, tell the user and confirm.

## Pick the tool

| Intent | Tool |
| --- | --- |
| New image, or an edit of one | `generate_image` (pass the source in `referenceImages`) |
| Text to video, photo to video | `generate_video` (`startFrame` for a photo) |
| Restyle a whole clip, extend it, or copy its motion onto a character | `generate_video` with `referenceVideo` |
| Change one thing in a clip, keep the rest | `edit_video` |
| Replace a person or character in a clip | `swap_character` |
| New aspect ratio for a clip, without cropping | `expand_video` |
| Three to five connected scenes from one story | `generate_multishot_video` |
| Person or character speaking a script or recording | `generate_talking_video`; save a reusable one with `create_character` |
| Join clips / add sound to a clip / grab a frame | `stitch_videos` / `add_audio_to_video` / `extract_frame` |
| Captions | `transcribe_media`, then `add_captions` |
| Voice / music / sound effect | `generate_speech` (`search_voices` to choose a voice) / `generate_music` / `generate_sound_effect` |
| Speech in another language, as audio | `translate_video_audio` |
| 3D model | `generate_3d_model` |
| Background removal | `remove_image_background`, `remove_video_background` |
| Higher resolution / frame rate / HDR | `upscale_image`, `upscale_video` / `enhance_frame_rate` / `convert_video_to_hdr` |
| Describe or check a video, image or audio clip | `analyze_video`, `analyze_image`, `analyze_audio` |
| Which models exist / one model's options | `list_models` / `get_model` |
| Use an earlier asset / let the user browse | `search_asset` / `show_library` |
| Brand assets | `list_brand_kits`, `get_brand_kit` |
| Share link | `share_asset`, only when the user asks |
| Account, credits, plan | `whoami`, `list_workspaces`, `show_plans_and_credits` |

## Inputs

- Public HTTPS or Runway-hosted URLs pass straight through.
- Attachments and local files: `init_upload` → PUT the bytes to the returned URL(s) → `complete_upload` → use the returned asset URL.
- Output of an earlier Runway call: pass its `taskId` where the tool accepts one instead of copying a signed URL.
- Never pass local filesystem paths as URLs.

## Results

Generation tools return a task ID immediately. Say generation is in progress. Where an inline viewer renders, it updates by itself. Otherwise call `get_task` at a reasonable interval and report the asset URL. On `task_failed`, relay the `title` and `hint` rather than retrying blindly.

## Don't

- Invent model IDs, ratios, durations or defaults. Omit a parameter to get the tool's default.
- Switch a model the user chose without asking.
- Escalate a simple request into a workflow graph.
- Mention provider-specific storage services. Say "Runway-hosted asset".
