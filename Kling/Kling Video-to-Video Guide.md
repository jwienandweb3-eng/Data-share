# Kling Video-to-Video Guide

**KUAISHOU · VIDEO-TO-VIDEO · FILMED FOOTAGE & BLENDER**

*Kling 4.0 and Kling 3 Omni (video edit & video reference) · Researched 9 Dec 2026*

> **The short version:** start an edit with **"Edit @Video1"** and end it with **"Keep everything else unchanged."** To borrow motion or camera, say **"Use the camera movement and pacing of @Video1"** and give the look its own reference. Give every uploaded asset exactly one job.

## 1. Modes & limits

| Mode | What it does |
| --- | --- |
| **Video Edit** | Change expressions, actions, camera angle, style or background. Add, replace (including several characters), remove, restyle. 3 Omni keeps the original motion and camera. |
| **Omni / video reference** | Copy action choreography or camera movement, or recreate a clip's pacing with your own product or character. |
| **Extend** | Announced for 4.0 ("coming soon"). Not available yet. |

| Model | Input limits |
| --- | --- |
| Kling 4.0 | Up to 5 clips, 30 s total, each 3–30 s, max 300 MB, aspect 2:5 to 5:2, 15 assets total, up to 7 elements |
| Kling 3 Omni (Beeble) | Video input max 1080p, 4 reference images, output 3–15 s at 720p/1080p |

> You can't combine Omni Reference and Keyframes in one task. Kling 4.0 Flash does reference only, no edit.

## 2. Prompt templates

```text
EDIT: Edit @Video1, change [X] to [Y]. Keep everything else unchanged.
REPLACE: Replace [element] in @Video1 with @Image1. Keep everything else unchanged.
RESTYLE: Edit @Video1, convert to [style], preserve all actions and camera.
REFERENCE: Use the [camera movement / choreography] and shot pacing of @Video1; the subject is @Image1 in [setting].
ORDER (long prompts): asset roles → global look & camera tone → time-coded events → audio
```

- **Do** name each asset's job: "@Video1 = motion and camera, @Image1 = identity, @Image2 = product/logo".
- **Do** keep reference and target close in pacing and shot structure, or recreation fails.
- **Don't** write "Reference @Video1" when you mean an edit. It may run a reference generation instead.
- **Avoid** negatives, except "no subtitles" and "no background music".

## 3. Normal video-to-video (filmed footage)

### Prepare filmed footage before uploading

- **Stabilise and denoise first.** Shaky, noisy or dark phone clips separate badly, and the noise carries into the output.
- **Constant frame rate.** Phones often record variable frame rate. Re-export at a fixed 24/25/30 fps (SwitchX rejects variable frame rate).
- **Normal colour, not log.** Grade or apply the LUT to Rec.709 before upload. Flat log footage gives weaker results.
- **High-quality file:** H.264 MP4 at 40–60 Mbps for 1080p, or ProRes 422. Compression blocks get copied.
- **Trim to the model's limit** before upload, and pick the 3–10 s that matters most.
- **With real footage, describe only the change.** The pixels already hold the materials and light, so lock identity, wardrobe and framing in words, and name only what should be different.
- **Real faces:** some models block recognisable people, or restrict them to certain plans or regions. Check before you plan a shoot around it.

**FILMED · WARDROBE SWAP**

```text
Edit @Video1, replace the man's grey hoodie with the brown leather jacket in @Image1. Keep his face, motion, background and lighting unchanged.
```

**FILMED · BACKGROUND CHANGE**

```text
Edit @Video1, change the office background to a sunny rooftop terrace with city skyline and potted olive trees. Keep the person, their gestures, the framing and the camera unchanged.
```

**FILMED · CREATIVE RECREATION FOR AN AD**

```text
Use the camera movement and shot pacing of @Video1. The subject is the sneaker in @Image1, on a wet basketball court at night under floodlights. Keep the logo and shoe shape exact. Punchy bass hit on each cut, no subtitles.
```

## 4. Blender to Kling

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

### Kling-specific Blender tips

- Upload the shaded clay render as **@Video1**, the restyled first frame as **@Image1**, and a character or product sheet as **@Image2**.
- Keep each clip **at least 3 s** and at least 700 px per side (4.0).
- For products, add **"motion must not warp the product or change the label"**.

**BLENDER · PREVIZ FLY-THROUGH TO PHOTOREAL**

```text
Edit @Video1: convert the grey previz of the warehouse fly-through into a photoreal abandoned factory, rusted steel beams, dusty god-rays through broken skylights, 24mm lens look. Keep the camera path, timing and all geometry unchanged.
```

**BLENDER · ANIMATIC AS CHOREOGRAPHY REFERENCE**

```text
Use @Video1 (grey animatic) for the character's jump choreography and camera only; the character's appearance comes from @Image1. Overcast rooftop, cinematic grade, light wind in her jacket. No subtitles.
```

**BLENDER · PRODUCT TURNTABLE**

```text
Edit @Video1, render the grey watch as the watch in @Image1: brushed titanium case, sapphire glass, black dial. Dark studio, single softbox key from above, slow reflections sweeping across the case. Keep the turntable rotation and camera unchanged; the shape and dial text must not warp.
```

## 5. Problems & fixes

| Problem | Fix |
| --- | --- |
| Things you didn't mention drift | End with "Keep everything else unchanged" and list the anchors (face, background, camera). |
| Asset used for the wrong thing | Give each asset one stated role. |
| Recreation doesn't take | Pick a reference with similar pacing and shot structure. |
| Product or logo warps | Add a no-warp constraint and attach a clean product image. |

| Credits per second in Beeble |  |
| --- | --- |
| Kling 4.0 | 720p 7 · 1080p 10 (video edit/reference: 720p 4 · 1080p 6) |
| Kling 3 Omni | 720p 4 · 1080p 5 · 4K 15 (video edit: 720p 5 · 1080p 6) |

## Sources

- [Kling – 4.0 user guide](https://kling.ai/quickstart/kling-4-model-user-guide) (official)
- [Kling 3 Omni reference workflows](https://kling.ai/blog/kling-video-3-omni-reference-workflows-multi-element)
- [fal.ai – Kling O3 video edit](https://fal.ai/models/fal-ai/kling-video/o3/4k/video-to-video/edit/llms.txt)
- [beeble.ai – Kling 3](https://beeble.ai/models/kling-3-0)
- [Credit policy](https://docs.beeble.ai/help/credit-policy)

> Which video-input modes Beeble shows for Kling 4.0 may differ from Kling's own app. Check the mode list in Beeble's Video Generator.
