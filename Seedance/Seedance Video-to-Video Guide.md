# Seedance Video-to-Video Guide

**BYTEDANCE · VIDEO-TO-VIDEO · FILMED FOOTAGE & BLENDER**

*Seedance 2.5 / 2.5 Flash (edit, extend, reference) and 2.0 (reference) · Researched 9 Dec 2026*

> **The short version:** the wording picks the mode. **"Edit Video 1"** changes the clip, **"Extend Video 1"** continues it, and **"Refer to the [motion / camera] in Video 1"** borrows from it for a new clip. Say what to keep, then only the change. Seedance 2.5 also accepts a **clay render** as a dedicated layout and camera input, which is ideal for Blender.

## 1. Modes & limits

| Mode | What it does | Limits |
| --- | --- | --- |
| **Edit** | Add, remove or modify things, restyle the whole clip, with optional time windows (~1 s precision) | 2.5 / 2.5 Flash only. Output keeps the source size. |
| **Extend** | Continue the clip forward or backward | 2.5 / Flash. Up to 30 s, can be chained. |
| **Reference** | Borrow motion, camera, effects or sound from a video for a new clip | 2.5: 30 images / 10 videos / 10 audio (videos &lt;30 s total). Flash: 10/5/5. 2.0: 12 mixed references. |
| **Clay render input** | A textureless 3D video sets layout, poses, motion paths and camera, and Seedance adds materials and lighting | 2.5 |
| **Track completion** | Joins up to 3 clips with transitions | 15 s combined |

> Refer to inputs as **@Video 1, @Image 1, @Clay Render 1** (upload order) and give each a job. For edits, write "Video 1", never "reference Video 1", or it becomes a reference generation. In practice, 4–5 assets is the sweet spot.

## 2. Prompt templates

```text
EDIT / RESTYLE: Edit @Video 1: keep [composition, camera, motion, identity]. [The one change / new style].
ADD: Edit @Video 1: add [element] [when: between 0:02 and 0:04] [where in frame]. Everything else unchanged.
REMOVE: Edit @Video 1: remove [element]. Keep [list what must be protected] unchanged.
MOTION: Refer to the [action] in @Video 1 to generate [new scene], keeping the motion details consistent.
CAMERA: Refer to the [camera move] in @Video 1 to generate [new scene], keeping the move and pacing consistent.
EXTEND: Extend @Video 1 forward: [what happens next]. Same lighting, style and tone.
```

- **Do** use one camera move per shot, and add "No subtitles, no watermark, no logo".
- **Don't** stack push, pan and dolly, or overload the clip with assets. Characters get unstable above 4.

## 3. Normal video-to-video (filmed footage)

### Prepare filmed footage before uploading

- **Stabilise and denoise first.** Shaky, noisy or dark phone clips separate badly, and the noise carries into the output.
- **Constant frame rate.** Phones often record variable frame rate. Re-export at a fixed 24/25/30 fps (SwitchX rejects variable frame rate).
- **Normal colour, not log.** Grade or apply the LUT to Rec.709 before upload. Flat log footage gives weaker results.
- **High-quality file:** H.264 MP4 at 40–60 Mbps for 1080p, or ProRes 422. Compression blocks get copied.
- **Trim to the model's limit** before upload, and pick the 3–10 s that matters most.
- **With real footage, describe only the change.** The pixels already hold the materials and light, so lock identity, wardrobe and framing in words, and name only what should be different.
- **Real faces:** some models block recognisable people, or restrict them to certain plans or regions. Check before you plan a shoot around it.

> On Beeble, Seedance with real faces is limited to the Enterprise plan, with an IP-clearance consent step. Footage of people may be declined.

**FILMED · CHANGE WEATHER & TIME**

```text
Edit @Video 1: keep the subject, framing and handheld camera exactly. Change only the weather from sunny noon to heavy rain at dusk, wet reflective pavement, umbrellas in the background, warm shop-window light. No subtitles.
```

**FILMED · REMOVE AN OBJECT**

```text
Edit @Video 1: remove the red delivery van parked on the left. Keep the cyclist, the street, the lighting and the camera move unchanged.
```

**FILMED · BORROW A CAMERA MOVE**

```text
Refer to the low orbiting camera move in @Video 1 to generate a vintage car reveal in a desert at sunrise, long shadows, dust in the air, keeping the move and pacing consistent. No subtitles, no logo.
```

**FILMED · EXTEND A SHOT**

```text
Extend @Video 1 forward: she reaches the top of the stairs, pauses, and turns to look back down at the camera. Same evening light and handheld feel.
```

## 4. Blender to Seedance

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

### Seedance-specific Blender tips

- **Use the clay render input on 2.5.** Upload the grey render as **@Clay Render 1** and the restyled first frame or character still as **@Image 1**.
- **Describe materials and light in full**: surfaces, finish, light sources, time of day, lens. The clay render only gives the structure.
- **Chained extends lose quality.** Limit the chain, or extend in Blender and re-render instead.
- **Seams:** trim about 6 frames from the end of clip A and 1 from the start of clip B.

**BLENDER · CLAY PREVIZ TO PHOTOREAL**

```text
@Clay Render 1 sets the layout, camera dolly and the robot's walk path; @Image 1 is the robot's look. Render as a photoreal night street, wet asphalt, sodium-vapour streetlights, brushed-steel robot with scuffed orange paint, 35mm lens. Preserve the clay camera path and timing exactly. No subtitles, no logo.
```

**BLENDER · PRODUCT MATERIAL EDIT**

```text
Edit @Video 1: keep the geometry, camera orbit and animation. Replace the grey material on the bottle with frosted green glass holding amber liquid, studio softbox key from the left, thin rim light, black seamless background.
```

**BLENDER · ANIMATION AS MOTION REFERENCE**

```text
Refer to the jump-and-roll choreography in @Video 1 (grey animatic) to generate a parkour runner in a red tracksuit on a concrete rooftop at overcast midday, matching @Image 1 for the character's look. Keep the motion details and camera consistent. No subtitles.
```

## 5. Problems & fixes

| Problem | Fix |
| --- | --- |
| The edit changed more than you asked | List what stays. Use a time window ("between 0:02 and 0:04"). |
| Edit turned into a whole new clip | Write "Edit @Video 1", not "reference Video 1". |
| Jump at the extend seam | Trim about 6 frames from the end of the previous clip. |
| Duplicate characters | Add "no twins / no duplicate characters" and use single-person references. |
| Complex physics or many subjects fall apart | Simplify, or split into shots. |

| Credits per second in Beeble |  |
| --- | --- |
| Seedance 2.5 | 480p 4 · 720p 10 · 1080p 20 · 4K 53 (4K with input video: 33) |
| Seedance 2.5 Flash | 480p 3 · 720p 8 |
| Seedance 2.0 Standard | 480p 3 · 720p 6 · 1080p 13 · 4K 42 |

## Sources

- [BytePlus – Seedance prompt guide](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md) (official)
- [Seed – Seedance 2.5](https://seed.bytedance.com/en/blog/one-take-creation-flexible-referencing-introducing-seedance-2-5)
- [Runware – Seedance 2.5 editing](https://runware.ai/docs/models/bytedance-seedance-2-5/guides/editing)
- [motion control](https://runware.ai/docs/models/bytedance-seedance-2-5/guides/motion-control) (clay-render examples)
- [beeble.ai – Seedance](https://beeble.ai/models/seedance-2-0)
- [Beeble changelog](https://beeble.ai/changelog)
- [Credit policy](https://docs.beeble.ai/help/credit-policy)
