# SwitchX Video-to-Video Guide

**BEEBLE · VIDEO-TO-VIDEO · FILMED FOOTAGE & BLENDER**

*SwitchX 3.0 (2.0 where noted) · Researched 9 Dec 2026 · Pairs with the SwitchX Prompting Guide*

> **The short version:** SwitchX is built for video-to-video. Your source's motion and performance are locked, and the mask decides what gets regenerated. For filmed footage, mask the actor and describe the new world. For a Blender render, use **Fill** to restyle the whole clay shot, or **Upload** a matte from Blender to keep exactly what you choose.

## 1. Quick specs

| Item | SwitchX 3.0 |
| --- | --- |
| Input | MP4/MOV up to 2 GB; ProRes 422 (Proxy/LT/422/HQ) up to 4.5 GB. Not accepted: ProRes 4444 with alpha, variable frame rate, &gt;60 fps |
| Length | Up to **360 frames** per generation (15 s at 24 fps). 2.0 allows 480. |
| References | Up to 4 images, named **@Image1–@Image4** in the prompt |
| Mask modes | Auto · Select (+ Invert) · Fill · Upload (white = keep, black = generate) |
| Camera tracking | Always on in 3.0. Use 2.0 with tracking Off for a static background. |
| Cost | Per 30 frames: 720p 6 · 1080p 20 · 2160p 80. Iterate at 720p, then **Finish** at 4K. |

## 2. Normal video-to-video (filmed footage)

### Prepare filmed footage before uploading

- **Stabilise and denoise first.** Shaky, noisy or dark phone clips separate badly, and the noise carries into the output.
- **Constant frame rate.** Phones often record variable frame rate. Re-export at a fixed 24/25/30 fps (SwitchX rejects variable frame rate).
- **Normal colour, not log.** Grade or apply the LUT to Rec.709 before upload. Flat log footage gives weaker results.
- **High-quality file:** H.264 MP4 at 40–60 Mbps for 1080p, or ProRes 422. Compression blocks get copied.
- **Trim to the model's limit** before upload, and pick the 3–10 s that matters most.
- **With real footage, describe only the change.** The pixels already hold the materials and light, so lock identity, wardrobe and framing in words, and name only what should be different.
- **Real faces:** some models block recognisable people, or restrict them to certain plans or regions. Check before you plan a shoot around it.

### Which mask for which job

| Goal | Mask | Prompt focus |
| --- | --- | --- |
| New location behind the actor | Auto | Environment, light direction, grade |
| Day to night, new weather, new grade (same place) | Fill | Time of day, light sources, atmosphere |
| New outfit or prop on the actor | Select + Invert | The new item only, and keep the scene light |
| Keep several specific objects | Select | Everything around them |

```text
[New location / set] + [time of day, weather] + [key light: direction, colour, quality] + [practicals] + [atmosphere] + [grade, film look] + (3.0) [background action + timing] + [which @Image gives what]
```

Don't describe the actor. They're locked, so those words are wasted or cause drift.

**FILMED · NEW LOCATION · AUTO MASK**

```text
Relocate the take to a rain-soaked Tokyo alley at night. Magenta and cyan neon signs behind her, warm sodium streetlight as key from camera left, cyan rim from the signs, wet asphalt reflections, light haze. Teal-orange grade, 35mm grain. Match the light and palette of @Image1.
```

**FILMED · DAY TO NIGHT · FILL MASK**

```text
Same street and composition, now at blue hour after rain. Cool ambient sky light, shop windows glowing warm tungsten, streetlights just switched on, puddles reflecting the signs. Moody low- key grade.
```

**FILMED · OUTFIT SWAP · SELECT + INVERT ON THE SHIRT**

```text
Replace the shirt with a dark green waxed-cotton field jacket over a cream knit sweater. Keep the existing light: soft overcast daylight from camera right.
```

## 3. Blender to SwitchX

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

### Choosing the mask for a Blender render

| Your render | Mask | Why |
| --- | --- | --- |
| Grey previz / blockout, restyle everything | **Fill** | Keeps geometry, layout and camera, and changes only light, materials and style |
| Finished character, new world around it | **Upload** (Holdout or Cryptomatte matte) | A pixel-exact matte from Blender beats Auto on CG edges |
| Product shot, restyle background only | **Upload** or Select | Keeps the product's exact shape and label |
| Clay character, make it look real | Fill + character reference | @Image1 = the restyled first frame or turnaround still |

- **Tracking markers** and parallax detail must sit in the **white** area of the matte. SwitchX can't see the black area when it works out the camera.
- **Best reference:** your first Blender frame, restyled in an image model to the finished look, with the subject and environment together.

**BLENDER · GREY PREVIZ TO PHOTOREAL · FILL MASK · @IMAGE1 = RESTYLED FRAME 1**

```text
Render the whole shot as a photoreal abandoned factory, matching @Image1. Rusted steel beams, cracked concrete floor, dusty god-rays through broken skylights from frame right, cool shadows with warm sunlight patches. 24mm lens look, light film grain.
```

**BLENDER · ANIMATED CHARACTER, NEW WORLD · UPLOAD MATTE (CHARACTER = WHITE)**

```text
A misty pine forest at dawn behind the character, low golden sun from camera left through the trees, volumetric light shafts, dew on ferns. As she steps forward, a flock of small birds lifts off the branches behind her. Soft contrast, Kodak 250D look. Location and palette from @Image1.
```

**BLENDER · PRODUCT · UPLOAD MATTE (BOTTLE = WHITE)**

```text
A dark marble bathroom counter with soft morning window light from the left, gentle steam in the background, eucalyptus sprigs out of focus. Warm neutral grade, shallow depth of field.
```

## Sources

- [docs.beeble.ai – SwitchX 3.0](https://docs.beeble.ai/beeble/switchx)
- [SwitchX 2.0](https://docs.beeble.ai/beeble/switchx-2)
- [Credit policy](https://docs.beeble.ai/help/credit-policy)
- [docs.beeble.ai – Blender plugin](https://docs.beeble.ai/integration/blender-plugin)
- [VFX Pass Generator](https://docs.beeble.ai/beeble/vfx-pass-generator)
- [fal.ai – From clay 3D render to a real-action short](https://blog.fal.ai/from-clay-3d-render-to-a-real-action-short-a-3d-to-ai-pipeline-with-total-control/)
- [ComfyUI – Wan VACE](https://docs.comfy.org/tutorials/video/wan/vace)

> Beeble's docs don't cover CG input directly. The Blender advice comes from general 3D-to-AI pipelines (fal, Luma, ComfyUI) applied to SwitchX's mask modes.
