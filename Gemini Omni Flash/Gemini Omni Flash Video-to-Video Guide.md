# Gemini Omni Flash Video-to-Video Guide

**GOOGLE · VIDEO-TO-VIDEO · FILMED FOOTAGE & BLENDER**

*Gemini Omni Flash 1.2 (1.1 now routes to 1.2) · Researched 9 Dec 2026*

> **The short version:** talk to it in plain language, like briefing an editor: "Change the time of day to night; keep the people and the camera the same." Make **one change per turn** and build up in steps. Draft at 360p, then finish at 1080p or 4K.

## 1. Modes & limits

| Mode | What it does | Limits |
| --- | --- | --- |
| **Video Edit** | Edit an uploaded clip: objects, style, lighting, time of day, even camera angle ("change to over-the-shoulder") | Upload up to 15 s |
| **Multi-turn edit** | Keep editing the result step by step | One change per turn works best |
| **Extend** | Adds 3–10 s to the end. It reads the last 10 s of the clip. | Up to 30 s total. No adding before or in the middle. |
| **Reference video** | New generation that borrows from up to 3 clips (≤3 s each) | For new clips only, not edits. Plus up to 6 images. |

> In Beeble: 3–15 s, capped at 10 s with an end frame or more than one reference video, 360p–4K.

## 2. How to write it

```text
EDIT: [Short instruction]. Keep [people / room structure / motion / camera] the same.
TIMED: When [event in the clip], [change].
RESTYLE: Change the aesthetic to [style], keeping the [structure] and camera the same.
CAMERA: Change the camera angle to [over-the-shoulder / low angle / wide].
EXTEND: Continue the scene: [what happens next]. One continuous shot, no jump cuts.
```

- **Do** refer to the input in plain words: "this video", "the person in the video". Old tag syntax isn't needed.
- **Do** write exclusions into the prompt ("Don't add text"). There's no negative-prompt field.
- **Do**, when extending, re-describe any character who only appears **before the last 10 s**, or attach their image. Otherwise they're forgotten.
- Prompts in languages other than English haven't been evaluated by Google. Write in English for best results.

## 3. Normal video-to-video (filmed footage)

### Prepare filmed footage before uploading

- **Stabilise and denoise first.** Shaky, noisy or dark phone clips separate badly, and the noise carries into the output.
- **Constant frame rate.** Phones often record variable frame rate. Re-export at a fixed 24/25/30 fps (SwitchX rejects variable frame rate).
- **Normal colour, not log.** Grade or apply the LUT to Rec.709 before upload. Flat log footage gives weaker results.
- **High-quality file:** H.264 MP4 at 40–60 Mbps for 1080p, or ProRes 422. Compression blocks get copied.
- **Trim to the model's limit** before upload, and pick the 3–10 s that matters most.
- **With real footage, describe only the change.** The pixels already hold the materials and light, so lock identity, wardrobe and framing in words, and name only what should be different.
- **Real faces:** some models block recognisable people, or restrict them to certain plans or regions. Check before you plan a shoot around it.

> **Restrictions:** recognisable people are blocked. Edit and extend of uploaded video isn't available in the EEA, Switzerland or the UK. It can't extend an uploaded clip of someone speaking with new dialogue, or change voices.

**FILMED · DAY TO NIGHT**

```text
Change the time of day to night with neon signage reflected on the wet street. Keep the people, their motion and the camera the same.
```

**FILMED · TIMED EDIT**

```text
When the hand opens, a small paper bird unfolds from the palm and flies out of frame to the right. Keep everything else the same.
```

**FILMED · EXTEND**

```text
Continue the scene: the camera keeps following the dog as it runs down the beach and jumps into a wave. Same late-afternoon light. One continuous shot, no jump cuts.
```

## 4. Blender to Gemini Omni Flash

### Set up the Blender render

| Setting | What to do |
| --- | --- |
| **Look of the render** | **Shaded grey clay** (soft key + fill light, ambient occlusion) beats flat or unlit renders, because the AI reads shape and motion from light and shadow. Give each element its **own grey value** so objects separate (e.g. lighter characters and vehicles, darker set). Bevel edges slightly (about 0.03) so they catch light. Leave out small clutter. |
| **Engine** | Eevee is enough for a blockout. Use Cycles when you need accurate contact shadows, glass or reflections (products). Denoise fully, because render noise turns into flicker. |
| **Camera & motion** | Match the **final aspect ratio exactly** (Output Properties › Format). Keep camera moves slow and smooth. Keep animation physically plausible, with constant speeds, real arcs and planted feet. Add handheld shake with an f-curve Noise modifier, not by hand. |
| **Frame rate & length** | 24 fps (Output Properties › Frame Rate). One clip per shot, and keep each clip inside the model's limit (see the settings section of this guide). |
| **Motion blur** | Off or very light (Render Properties › Motion Blur). Heavy blur smears the edges the AI tracks. Always off for mattes and passes. |
| **Colour management** | Render Properties › Color Management › View Transform: **AgX** is fine for the clay or beauty plate, as long as blacks aren't crushed and highlights aren't clipped. Use **Standard** for mattes and data passes. |
| **Export** | Render a **PNG sequence** first (Output › File Format PNG, RGB, 8-bit), then encode to **MP4 H.264** (FFmpeg Video › MPEG-4 › H.264 › Output Quality "High" or "Perceptually Lossless") or **ProRes 422 HQ**. Always upload a constant-frame-rate video file, not an image sequence or ProRes 4444. |

### Mattes, depth and other passes

- **Hosted models (Seedance, Kling, Gemini, Luma, Wan 3.0) take a normal RGB video only.** Upload the shaded clay or textured render, not a depth or normal pass.
- **Black-and-white mattes** are for SwitchX's Upload mask (white = keep, black = generate). Make them with:
  - **Holdout:** Object Properties › Visibility › Holdout, or right-click a collection in the Outliner › Set Holdout, with Render Properties › Film › Transparent on.
  - **Cryptomatte:** View Layer Properties › Passes › Cryptomatte (Object). In the Compositor, add a Cryptomatte node, pick the objects, and send its Matte output to a black-and-white video.
- Export the matte as its own black-and-white MP4 or ProRes 422 file, at the same frame count as the plate.
- **Depth / normal / line-art passes** only help with open models in ComfyUI (e.g. Wan VACE control video). For depth, use the Mist pass or Z through a **fixed Map Range** (not per-frame Normalize, which flickers), inverted so near objects are white.
- **Beeble's Blender add-on works the other way:** it imports Beeble's AI passes (SwitchLight depth, normals, albedo) into Blender for relighting. It doesn't send renders to Beeble.

### Lock the look with reference stills

1. Render a clean **first frame** and, for characters or products, a **turnaround still** from Blender.

2. Restyle that frame in an image model (Nano Banana, Seedream or GPT Image), with a prompt like: *"Keep the exact layout, geometry and camera of image 1; use images 2–3 for style only."* Check it by overlaying it at 50% on the clay frame.

3. Give the video model the **clay video + the restyled frame** as a reference. Attach the same character and location sheets to every shot for consistency.

4. Crop references to the shot's aspect ratio, because a 16:9 reference can override a 2.39:1 frame.

### Blender-specific problems & fixes

| Problem | Fix |
| --- | --- |
| AI ignores your geometry or reframes the shot | Use the model's "keep / preserve / adhere" wording or setting more strongly, crop references to the right aspect, and fix framing in Blender, not in the prompt. |
| Flicker | Use a video model, not frame-by-frame image restyling. Denoise renders. Use a fixed depth range. |
| Morphing hands or faces on clay characters | Give hands clear silhouettes away from the body, simplify the action, and attach a character reference image. |
| Sliding feet, drifting set | Slower camera, planted feet, shorter clips. |

### Gemini-specific Blender tips

- Keep Blender clips to **15 s or less** for edits. Use Extend for longer shots, or render shot by shot.
- Build up in turns. First: "turn this clay render into a photoreal room", then light, then details. Each turn is one change.
- Attach your restyled first frame as a reference image when you need a precise look.

**BLENDER · CLAY INTERIOR TO PHOTOREAL**

```text
Turn this grey clay render into a photoreal Scandinavian living room at golden hour: oak floor, linen sofa, wool rug, warm sun through the window. Keep the room structure, furniture placement and camera move exactly the same. Don't add text.
```

**BLENDER · SECOND TURN (LIGHTING ONLY)**

```text
Make it late evening instead: the sun has set, a warm floor lamp by the sofa is now the main light, cool blue light through the window. Keep everything else the same.
```

**BLENDER · EXTEND THE CAMERA MOVE**

```text
Continue the scene: the camera keeps dollying forward through the doorway into a sunlit kitchen with white tiles and brass fittings. Same materials and lighting. One continuous shot, no jump cuts.
```

## 5. Problems & fixes

| Problem | Fix |
| --- | --- |
| Several changes at once come out messy | One change per turn. |
| A character vanishes after extending | Re-describe them in the extend prompt, or attach their image. |
| Upload is refused | Check for recognisable faces and your region (EEA, CH or UK). |
| Wasting credits on tests | Draft at 360p (1 credit/sec), finish at 1080p or 4K. |

| Credits per second in Beeble (1.2) |  |
| --- | --- |
| Video edit / extend | 360p 2 · 720p 4 · 1080p 5 · 4K 9 |
| Text / image / reference to video | 360p 1 · 720p 3 · 1080p 5 · 4K 9 |

## Sources

- [Google AI Studio – Gemini Omni docs](https://aistudio.google.com/docs/omni) (official)
- [Google DeepMind – Gemini Omni](https://deepmind.google/models/gemini-omni/)
- [Beeble changelog](https://beeble.ai/changelog)
- [Credit policy](https://docs.beeble.ai/help/credit-policy)
