# SwitchFill Prompting Guide

**BEEBLE · VIDEO INPAINTING (GENERATIVE FILL)**

*SwitchFill / Generative Fill, launched 27 Nov 2026 · Researched 9 Dec 2026*

> **The short version:** SwitchFill removes or replaces anything inside a mask in your video: people, rigs, wires, props, labels. Everything outside the mask stays locked to the original footage. **Mask generously**, including shadows and reflections. Write a short, literal prompt, and back it with a **reference still**: a clean plate for removals, or a photo of the new object for replacements.

## 1. Quick specs

| Item | Details |
| --- | --- |
| Where | Beeble cloud app (Generative Fill page and Canvas), paid plans only. Not in Beeble Studio. |
| Input | MP4 / MOV video. PNG / JPEG for reference or mask stills. |
| Length | Up to **360 frames** per generation (15 s at 24 fps). Trim longer clips. |
| Output | 720p, 1080p or 2160p (2160p on Professional / Max / Team). Same aspect ratio and frame rate as the source. 10-bit, downloadable as ProRes 422 HQ. |
| Cost (per 30 frames) | 720p 6 · 1080p 20 · 2160p 80. Minimum billed 80 frames. A full 360-frame shot: 72 / 240 / 960 credits. |

## 2. The mask (careful: it's the opposite of SwitchX)

**White = the area that gets generated. Black = locked to the source.** In SwitchX, white means keep. In SwitchFill, white means replace.

| Mode | How it works | Best for |
| --- | --- | --- |
| **Auto** | Detects and tracks the main subject | Removing or replacing the main subject |
| **Select** | Left-click adds, right-click removes; the selection is tracked through the clip | A specific object, prop or person |
| **Upload** | Your own black-and-white mask video (Nuke, After Effects, Blender) | Pixel-exact edges, rigs and wires |

**Mask slightly bigger than the object.** Shadows, reflections and motion blur belong to it. Leave them outside the mask and you'll see ghost traces.

## 3. What to write

### Removal

```text
Remove [object] and its [shadow / reflection]; fill with [what's behind it: surfaces, textures, lines], matching the existing lighting and the camera move.
```

- Keep it short and literal. Describe what should be **revealed**, not just what goes away.
- Add a **clean-plate reference**: the same frame with the object painted out. Paint it yourself, or use **Create with AI** on a source frame.

### Replacement

```text
Replace [old object] with [new object: material, colour, size]; keep [hand grip / motion / bounce / table lighting] exactly as filmed.
```

- Name **both** the old and the new object.
- A **reference image of the new object** matters most here, e.g. a product photo.
- Shape changes work: Beeble's examples include turning a red sports car into a yellow camper van.
- Not sure how to phrase it? The **Suggest** button drafts a prompt from your footage.

## 4. Workflow that saves credits

1. Trim the clip to 360 frames or less, and use the best-quality source you have. Output quality follows source quality.

2. Mask generously (Auto, Select or Upload).

3. Make the reference still: a clean plate for removal, a photo of the new object for replacement.

4. **Iterate at 720p** (6 credits per 30 frames).

5. Judge the result **in motion**. Wobbling edges show up in playback more than in stills.

6. **Finish** the best take at 1080p or 2160p. Finish re-renders from the original source, so detail is recovered, not just upscaled.

## 5. Using it on Blender renders

> Beeble's docs don't mention CG renders with SwitchFill. This should work in principle, but it hasn't been tested.

- **Clean up placeholders:** render the placeholder object as a **white-on-black** mask (Cryptomatte or Holdout → Compositor → black-and-white video) and use **Upload** mode.
- **Replace a stand-in prop:** mask it white, prompt the new object, and attach a reference image.
- Export the plate as MP4 or ProRes 422 at a constant frame rate, 360 frames or less, with the mask at exactly the same frame count.

## 6. Common problems & fixes

| Problem | Fix |
| --- | --- |
| Ghost shadow or reflection left behind | Extend the mask to cover the shadow, reflection and motion blur. |
| Background fill looks wrong | Describe what should be revealed, and add a clean-plate reference frame. |
| Replacement looks off-model | Add a clear reference image of the new object, and describe material, colour and size. |
| Edges wobble in playback | Use Upload mode with a precise matte, or refine the Select mask. |
| Clip is too long | Split it into chunks of 360 frames or less. |

## 7. Example prompts

**OBJECT REMOVAL · SELECT MASK**

```text
Remove the orange traffic cone and its shadow from the sidewalk; fill with continuous grey concrete paving and the curb line, matching the existing texture and lighting.
```

**PERSON REMOVAL / CLEAN PLATE · AUTO MASK + CLEAN-PLATE REFERENCE**

```text
Remove the man walking through the frame, including his shadow and reflection in the window; reveal the empty café interior behind him, tables and chairs unchanged, consistent with the camera move.
```

**OBJECT REPLACEMENT · SELECT MASK + PRODUCT PHOTO REFERENCE**

```text
Replace the white coffee mug in her hand with a tall clear glass of iced lemonade with a slice of lemon; keep her grip, hand motion and the table lighting exactly as filmed.
```

**RIG / WIRE REMOVAL · UPLOAD MASK**

```text
Remove the black support wire and its rig clamp above the actor; fill with the continuous overcast sky and the tree line behind, matching the grain and camera move.
```

## Sources

- [docs.beeble.ai – Generative Fill](https://docs.beeble.ai/beeble/generative-fill) (official)
- [beeble.ai – SwitchFill research](https://beeble.ai/research/switchfill)
- [Beeble changelog](https://beeble.ai/changelog)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy)
- [Digital Production – SwitchFill](https://digitalproduction.com/2026/12/01/beeble-switchfill-video-inpainting/)

> Beeble publishes no prompt guide for SwitchFill. The prompt templates here are built from Beeble's own examples.
