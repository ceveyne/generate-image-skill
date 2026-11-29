# MiniMax H3 Image — Prompt Guide (official)

**Priority: TIER 1 (new; native high resolution, top prompt adherence, very stable identity in edits)** · Difficulty: **medium** — wants a detailed English scene description

| Model (`model` param) | Supported modes        |
| --------------------- | ---------------------- |
| `MiniMax H3 Image`    | `text2image`, `edit`   |

This is the **image** model of the MiniMax H3 family; it is **not** `MiniMax H3` / `MiniMax H3 [ref2va]` (those are video models, see [minimax_h3.md](minimax_h3.md)). One checkpoint does both text-to-image and editing. **No `image2image`** (use `edit` for everything that changes an existing image).
**Prompt language:** a detailed **English** description of the whole image. Other languages work worse; translate the idea into a full English scene description.

---

## In 30 seconds

1. **16 megapixels natively, no upscaler.** The working range is about **4–20 MP**, best around **16 MP**. Smaller sizes are not its strength (the reference implementation even renders small requests on a larger canvas and scales them down). **Always set `width` and `height` explicitly** and start at **4096×4096**.
2. **Our size limits for this model:** render size up to **4096 per side** (multiples of 64). For `edit`, the source image is kept up to **width + height ≤ 7168** (e.g. 3584×3584 or 4096×3072) **without** being scaled down and back up; larger sources are reduced to that sum first. All other models in this stack stop at 2048 per side and a source sum of 2240, so this is the model for **large, detail-rich output**.
3. **Distilled: 6 steps, no guidance.** The pipeline applies the catalog settings (DDIM Trailing, 6 steps, guidance 1, shift 3, resolution-dependent shift off). You only write the prompt. A negative prompt is not supported (the interface exposes none anyway).
4. **Strong instruction following.** The official claim is the strongest prompt adherence among open models. Complex, multi-part scenes with many elements are a good fit — provided the prompt is a full description.
5. **Edits keep identity very well** (people, products, characters). Plus up to **4 reference images** in our pipeline (the model supports up to 16).
6. **Heavy to render.** It is a 33B model at 16 MP: expect long render times and a lot of memory. Use it when resolution or fidelity matters, not for quick iteration (`Krea 2` / `Z Image` for that).

---

## Resolution — the reason to pick this model

| Aspect ratio | Size to request (multiples of 64, within our 4096 limit) | Megapixels |
| ------------ | -------------------------------------------------------- | ---------- |
| 1:1          | `4096×4096` (**official optimum**)                       | 16.8       |
| 4:3 / 3:4    | `4096×3072` / `3072×4096`                                | 12.6       |
| 3:2 / 2:3    | `4096×2752` / `2752×4096`                                | 11.3       |
| 16:9 / 9:16  | `4096×2304` / `2304×4096`                                | 9.4        |

- The official 16 MP sizes for non-square ratios (e.g. 4736×3552, 5472×3072, 6272×2688) are **above our 4096-per-side limit**. Use the table above: still far more than any other model here, inside the model's 4–20 MP range.
- Do not go below about **2048×2048** (4 MP) for `text2image`: quality drops outside the working range. If a small image is all that is needed, pick another model.
- Do not ask for an upscale afterwards: the detail is already there.

## Natural-language prompts (text2image)

The model expects **one detailed English description of the whole image**: subject, setting, composition and camera, lighting, materials and textures, mood, style/medium. Short prompts give generic results; the official pipeline therefore expands short prompts (a separate prompt expander) before rendering. Do that expansion yourself, or let the prompt upsampler do it when it is enabled.

Rules:

- Write the scene as **prose**, from the whole to the detail: what is it, where, how is it lit and framed, then the fine details (the model has the resolution to show them: skin, fabric, weathering, small objects).
- Name the **medium and look** in words (photograph, oil painting, 3D render, pixel art, watercolor, film still). Photorealism is a strength; it avoids the typical "AI look".
- **Text in images:** put the exact text in quotes and say where it appears. Text rendering, including text that has to be reasoned out (puzzles, boards, signs), is good but not its headline feature; for dense typography `Qwen Image 2.1` or `MOSS Image` stay the specialists.
- Prompt length is limited to about **4096 tokens**; a detailed paragraph or two is the sweet spot.
- No weights or special syntax. No negative prompt.

## Edit mode

**The material carries identity, the prompt carries the change.** Never re-describe the source image (see the edit contract in [../modes/mode-model-selection.md](../modes/mode-model-selection.md) §5.1).

- **Identify the images in the prompt** as `<Picture 1>`, `<Picture 2>`, … in the order they are passed (canvas first, then the moodboard images). With a single image, `<Picture 1>` is the canvas.
- Write the **delta** plus what must stay: `In <Picture 1>, remove the headphones from the man; keep the pose, the lighting and the background.`
- With several references, say what each one contributes: `Place the armchair from <Picture 2> and the lamp from <Picture 3> into the room of <Picture 1>.`
- Typical tasks from the model card: removing/adding objects, restyling (render → film still), changing the viewpoint (map → first-person view), composing a scene from many pieces (empty room + furniture).
- **One coherent change per prompt.** Contradicting instructions are the usual cause of a bad edit.
- Set `width`/`height` to the size the result should have (up to 4096 per side); the source is not scaled down as long as width + height ≤ 7168.

**Do / Don't:**

- ✅ Explicit large size (start 4096×4096) · full English scene description · `<Picture N>` for every image in edit · identity-critical edits · detail-rich or large-format output
- ❌ Small sizes (< ~2048×2048) · very short prompts · re-describing the source image in an edit · more than 4 reference images in our pipeline · expecting fast iteration · using it for `image2image` (not available)

**Sources:** [MiniMax-H3-Image — model card (sizes, sampling settings, prompt expectations, `<Picture N>` references, showcase)](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image) · Draw Things community model metadata (`minimax-h3-image`: recommended settings 4096×4096, 6 steps, DDIM Trailing, guidance 1, shift 3) · accessed 2026-11-26
