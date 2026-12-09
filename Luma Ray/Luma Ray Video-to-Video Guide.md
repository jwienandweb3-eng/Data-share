# Luma Ray Video-to-Video Guide

**LUMA AI · VIDEO-TO-VIDEO · FILMED FOOTAGE & BLENDER**

*Luma Ray 3.2 (Modify Video) · Researched 9 Dec 2026*

> **The short version:** Luma Ray 3.2 is a pure video-to-video model, and you prompt it differently from the others. **Describe the finished result, not the edit.** Write "a woman cycling along a snowy canal", not "make it snow". Then control how much of the original it keeps with the **Structure** and **Motion** sliders.

## 1. What it does & limits

- **Video-to-video only** (Modify Video): no text-to-video, image-to-video or extend.
- Source up to **20 s**, and output length = source length. Output 360p–1080p.
- Needs a prompt or a keyframe. Up to **64 keyframes**, each pinned to a frame of the source.
- **Quality** mode for finals, **Speed** mode for exploring (same cost).
- No tag is needed for the input video. It's implied.

## 2. The sliders and toggles

| Control | What it does | Use |
| --- | --- | --- |
| **Structure** (Off, 1–9) | How tightly layout and shapes are kept. **Higher = tighter** (this was recently flipped) | ~8 holds the subject and frees the background. ~1–3 is a loose reimagining. |
| **Motion** (Off, 1–9) | How closely the movement is followed | Raise it if the motion gets loose |
| **Faces** | Keeps facial identity | On to keep the person, off to swap the character |
| **Bodies** | Keeps body shape | Off to change body type or species |
| **Blocking / Poses** | Keeps skeletal poses | On for character animation |

> Old Ray 2 presets roughly map to: **Adhere** (retexture only) ≈ high Structure + Bodies + Poses; **Flex** = balanced; **Reimagine** ≈ Structure around 1.

## 3. How to write it

```text
MATERIAL: A [subject] made of [material], [surface qualities]. Preserve all other elements.
ENVIRONMENT: [Subject] in [environment], [time of day], [weather]. Preserve identity, wardrobe, pose.
STYLE: [Scene] rendered as [style]. Preserve composition and motion.
```

- **Don't** use commands ("make", "change", "turn into").
- **Don't** use time words ("gradually", "then").
- **Don't** use negations ("no cars").
- **Don't** use vague mood words.
- **Do** describe the end state and add a **"Preserve …"** clause.
- **Enhance** (prompt rewriting) is on by default. Turn it off once you have a prompt that works, so results stay repeatable.
- **First-frame restyle:** restyle frame 1 (and any other key frames) in an image model, then attach them as keyframes at their original frame numbers. This is the strongest way to lock the look.

## 4. Normal video-to-video (filmed footage)

### Prepare filmed footage before uploading

- **Stabilise and denoise first.** Shaky, noisy or dark phone clips separate badly, and the noise carries into the output.
- **Constant frame rate.** Phones often record variable frame rate. Re-export at a fixed 24/25/30 fps (SwitchX rejects variable frame rate).
- **Normal colour, not log.** Grade or apply the LUT to Rec.709 before upload. Flat log footage gives weaker results.
- **High-quality file:** H.264 MP4 at 40–60 Mbps for 1080p, or ProRes 422. Compression blocks get copied.
- **Trim to the model's limit** before upload, and pick the 3–10 s that matters most.
- **With real footage, describe only the change.** The pixels already hold the materials and light, so lock identity, wardrobe and framing in words, and name only what should be different.
- **Real faces:** some models block recognisable people, or restrict them to certain plans or regions. Check before you plan a shoot around it.

**FILMED · NEW ENVIRONMENT · STRUCTURE 7, FACES ON**

```text
A woman cycling along a snowy canal at blue hour, falling snow, warm window light from the houses. Preserve identity, wardrobe, pose and camera.
```

**FILMED · MATERIAL CHANGE · STRUCTURE 8, MOTION 7**

```text
A coffee cup made of hand-thrown speckled stoneware with a matte glaze, steam rising. Preserve all other elements.
```

**FILMED · STYLE · STRUCTURE 6, FACES ON**

```text
A street musician playing guitar on a city corner, rendered as a hand-painted watercolour animation with soft bleeding edges. Preserve composition and motion.
```

## 5. Blender to Luma Ray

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

### Luma-specific Blender tips

- Luma says motion tracking follows **light and colour gradients**, so shaded clay with clear lighting controls motion much better than flat single-colour placeholders.
- Start with **Structure ~8** to keep your geometry. Lower it only if the restyle doesn't take.
- Clay characters with no faces: turn **Faces off**, **Poses on**, and use a restyled keyframe for the character's look.

**BLENDER · PRODUCT · STRUCTURE 8, MOTION 7, FACES OFF**

```text
A sleek matte-black electric scooter on a rain-slick Tokyo side street at night, neon reflections, shallow depth of field. Preserve composition, camera move and scooter geometry.
```

**BLENDER · CREATURE FROM CLAY · STRUCTURE 3, BODIES + POSES ON**

```text
A moss-covered stone golem walking through a misty pine forest at dawn, volumetric light between the trees. Preserve pose and motion.
```

**BLENDER · PREVIZ ENVIRONMENT · STRUCTURE 8 + KEYFRAME AT FRAME 0**

```text
A photoreal desert canyon at sunset, layered red sandstone walls, long warm shadows, fine dust in the air, 35mm film look. Preserve composition and camera move.
```

## 6. Problems & fixes

| Problem | Fix |
| --- | --- |
| Identity drifts | Faces on |
| Character swap won't take | Faces off |
| Body type won't change | Bodies off |
| Layout or geometry drifts | Raise Structure (~8) |
| Motion too loose | Raise Motion |
| Structure fights your change | Add keyframes showing the changed area |
| Tiny fast motion lost | Expected with this model. Keep key action readable and not too small. |

**Credits in Beeble:** video edit 24 (540p) · 36 (720p) · 72 (1080p) per 5 seconds. A 10 s clip at 1080p = 144 credits. Explore at 540p.

## Sources

- [Luma – Ray 3.2 video-to-video](https://lumalabs.ai/learning-center/articles/ray-3-2-video-to-video) (official)
- [Luma – Introducing Modify Video](https://lumalabs.ai/news/introducing-modify-video)
- [Luma API docs – Modify Video](https://docs.lumalabs.ai/docs/modify-video)
- [Runware – Ray 3.2 editing](https://runware.ai/docs/models/luma-ray3-2/guides/editing-video) (third party)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy)

> Beeble may show different controls than Luma's own app. If you don't see the Structure and Motion sliders in Beeble, the prompt rules above still apply.
