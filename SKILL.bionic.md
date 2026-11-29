---
name: generate-image
description: Generate an image or video using the image pipeline. Made for LM Studio Bionic.
---

# Image Pipeline

One subfile per tool under `tools/`. File name = tool name + `.md`. Each file contains the full tool description and all parameter descriptions. Open only the file(s) for the tool(s) you are about to call in this session; use `search_file_line` in `tools/` to locate details (e.g. a parameter name).

This skill documents only the tools of the `generate-image` plugin. The other image-pipeline plugins (`process-image`, `analyse-image`, `find-images`) each ship their own separate skill with the same structure — if one of them is not installed, its tools simply don't appear in your tool list.

## Tools

| Tool               | File                                                     | Search keywords                                                                            |
| ------------------ | -------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| `generate_image`   | [`tools/generate_image.md`](tools/generate_image.md)     | text2image, image2image, edit, video, numFrames, model, canvas, moodboard, variants |
| `upscale`          | [`tools/upscale.md`](tools/upscale.md)                   | resolution, scaleFactor, re-render, full canvas                                            |
| `request_progress` | [`tools/request_progress.md`](tools/request_progress.md) | requestId, runInBackground, sweep, queue, progress, cancel, retrieve result                |

## Modes & models

Before choosing `mode`/`model` in `generate_image`, read [`modes/mode-model-selection.md`](modes/mode-model-selection.md) — it routes goal → mode → model in one page. Per-model prompting guides (official vendor docs, sources cited) live under `models/`: [`flux2_9b.md`](models/flux2_9b.md), [`flux3_5b.md`](models/flux3_5b.md), [`krea_2.md`](models/krea_2.md), [`ltx2.3.md`](models/ltx2.3.md), [`minimax_h3.md`](models/minimax_h3.md), [`minimax_h3_image.md`](models/minimax_h3_image.md), [`moss_image.md`](models/moss_image.md), [`qwen_image.md`](models/qwen_image.md), [`z_image.md`](models/z_image.md).

## Background renders and sweeps

Set `runInBackground: true` on `generate_image` and the call returns at once with a `requestId` instead of waiting for the image. Draw Things renders the submitted jobs one after another, in the order you submitted them.

**Sweeps are the main use.** Whenever one request should yield several results — different prompts, models, seeds, sizes, or the same prompt as several takes — submit each render as its own `generate_image` call with `runInBackground: true`, all in a row without waiting in between, and keep every `requestId`. The jobs queue up, and you can tell the user what is running while they render.

Then retrieve **each** render with `request_progress(requestId)`:

- While it is queued or running, this only repeats the status; use the overview (`request_progress` without `requestId`) instead.
- Once it has finished, the same call returns the result a normal `generate_image` call would have returned, including the image.
- To drop a render you no longer want, call `request_progress(requestId, cancel: true)`. A queued render is removed, a running one is aborted.

Background results are never shown automatically and are easy to forget: the task is only done when every `requestId` has been retrieved, checked and presented as `image-display` describes. `request_progress` without a `requestId` is the recommended way to see what is currently running in this chat: it lists the status of all background renders, but contains no images and never replaces retrieving a result.

Renders run one after another. A `queued` render waiting for an earlier one is expected, not an error.

## Chat working directory

`scratchpadFolder` is required. Before calling a tool: call `get_scratchpad_folder`, then pass its return value unchanged as `scratchpadFolder` — e.g. if `get_scratchpad_folder` returns "1a2b3c", call the tool with `scratchpadFolder="1a2b3c"`.

## Attachment references

Attachments the user added to the chat are referenced by their filename (basename) in the scratchpad folder. This client does not support `aN` attachment handles.

## Related skills

**Required reading before presenting any result:** `image-display` (installed alongside this plugin) is the backbone for every image/video workflow on this client — it explains how to verify whether a generated image/video is actually visible to you and to the user, which is not automatic and not the same thing.
