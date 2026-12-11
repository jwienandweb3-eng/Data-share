# Wan Video-to-Video Guide

**ALIBABA · VIDEO-TO-VIDEO · FILMED FOOTAGE & BLENDER**

*Wan 3.0 (edit, extend, reference video) · Researched 9 Dec 2026*

> **The short version:** Wan 3.0 decides the mode from your **trigger words**. "Edit video 1 / remove / replace / change to" edits. "Extend / continue" extends. "Using the camera movement of Video 1" borrows motion. If you leave out a trigger word, it may regenerate the whole clip instead of editing it.

## 1. Modes & limits

| Mode | What it does |
| --- | --- |
| **Instruction edit** | Add, remove or modify; change style, lighting, dialogue; use reference images. Anything you don't mention stays unchanged. |
| **Extend** | Continue after the last frame, create a lead-in before the first frame, or both |
| **Reference video** | Copy camera movement or action choreography into a new clip |

- Reference videos: up to **5 clips, 15 s total**, 100 MB each. Input plus output must be **30 s or less**.
- Output 480p / 720p / 1080p at 30 fps. You can't mix video inputs with first/last-frame mode.
- Name inputs by type and number: **Video 1, Image 1, Audio 1**.

> In Beeble, **Happy Wan** has three modes: **Create**, **Edit** and **Extend**. Reference videos and images go into **Create** (Reference Media 1 and 2). See section 3.

## 2. Prompt templates

```text
RESTYLE: Edit video 1: transform the entire frame into [style]; keep motion and camera.
EDIT: In Video 1, replace [X] with [Image 1 / description]; everything else unchanged.
REMOVE: Edit video 1: remove [X]; everything else unchanged.
CAMERA: Generate [new scene] using the camera movement of Video 1.
MOTION: Generate [new character / scene] performing the action choreography of Video 1.
EXTEND: Extend Video 1 by [N] s: [what happens next].
```

- **Do** always include a trigger word (edit, remove, replace, change to, extend, continue).
- **Do** quote any dialogue, or write "No dialogue." Turn audio off if you don't need it.
- **Don't** ask for exact on-screen text or long choreography.

## 3. Copy only the camera move (Happy Wan in Beeble)

Use this when you want the **camera movement** of a source clip in a new scene, **without the actor** or anything else from that clip. For example: your filmed walk-in move, placed in an arena from a still image.

> **Use Create, not Edit.** Edit keeps the content of the source video, actor included. Create with a reference video borrows only what you ask for, here the camera.

### Set up the node

| Input / setting | What to do |
| --- | --- |
| **Mode** | **Create** |
| **Reference Media 1** | Your source video (camera move only) |
| **Reference Media 2** | The background image (the scene to build) |
| **Start Frame / End Frame** | Leave empty. Wan can't mix a reference video with first/last frames. |
| **Duration** | Match the source clip's length. A different length stretches or squashes the camera move. |
| **Aspect ratio** | Same as the source video. Crop the background image to match. |
| **Resolution** | Test at 480p (3 credits/s) to check the camera match, then render at 1080p (9 credits/s). |
| **Generate audio** | On for crowd or ambient noise, off if you'll add your own sound. |
| **Enhance** | Don't use it. It rewrites the prompt and can drop the "camera movement only" wording. |

In the prompt, type `@` and pick each input from the list so the mention links to it.

**HAPPY WAN · CAMERA MOVE ONLY + BACKGROUND IMAGE**

```text
Generate a new scene set in the arena from @Reference Media 2, using the camera movement of @Reference Media 1. Copy the camera path, speed, pans, tilts, framing and timing of @Reference Media 1 exactly. Use only its camera motion: do not include the person or anything else from @Reference Media 1. The central walkway between the silver crowd barriers stays empty. On the left and right, packed crowds of fans lean over the barriers, cheering, clapping and raising their arms, some filming on phones, with natural varied movement. Keep the arena, barriers, backstage tunnel, upper stands, lighting truss, teal and warm orange lighting and haze from @Reference Media 2 unchanged. Realistic live-event footage, natural motion blur, one continuous shot with no cuts. No dialogue.
```

Swap the scene description for your own; keep the three key parts: **"using the camera movement of [video]"**, **"copy … exactly"** and **"do not include the person or anything else from [video]"**.

### Tips

- **Export the source clip at a constant frame rate** (24/25/30 fps). Don't stabilise it if the shake is part of the move you want.
- **Keep the move simple.** Fast whip pans and orbits wider than about 45° are where Wan stops following the camera closely.
- **If the actor still appears:** first run the clip through **Edit** with `Remove the person; everything else unchanged.`, then use that empty clip as Reference Media 1.

## 4. Normal video-to-video (filmed footage)

### Prepare filmed footage before uploading

- **Stabilise and denoise first.** Shaky, noisy or dark phone clips separate badly, and the noise carries into the output.
- **Constant frame rate.** Phones often record variable frame rate. Re-export at a fixed 24/25/30 fps (SwitchX rejects variable frame rate).
- **Normal colour, not log.** Grade or apply the LUT to Rec.709 before upload. Flat log footage gives weaker results.
- **High-quality file:** H.264 MP4 at 40–60 Mbps for 1080p, or ProRes 422. Compression blocks get copied.
- **Trim to the model's limit** before upload, and pick the 3–10 s that matters most.
- **With real footage, describe only the change.** The pixels already hold the materials and light, so lock identity, wardrobe and framing in words, and name only what should be different.
- **Real faces:** some models block recognisable people, or restrict them to certain plans or regions. Check before you plan a shoot around it.

**FILMED · REMOVE + SKY REPLACE**

```text
Edit video 1: remove the parked white van on the left and change the cloudy sky to a clear sunset; everything else unchanged.
```

**FILMED · RESTYLE**

```text
Edit video 1: transform the entire frame into a 1980s anime style with cel shading and soft film grain; keep the motion, timing and camera.
```

**FILMED · LEAD-IN EXTEND**

```text
Extend Video 1 backward by 3 s: before the clip starts, the door opens and she steps into the hallway carrying a box. Same lighting and handheld feel.
```

## 5. Blender to Wan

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

### Wan-specific Blender tips

- Wan 3.0 (hosted) takes a normal RGB video, so upload the shaded clay render.
- **If you want to drive the shot with depth, pose or line-art passes from Blender**, use the open **Wan VACE** model in ComfyUI. It accepts a control video in place of its own depth/pose detector. Render **4n+1 frames** (81, 97, 121…), because the wrong frame count causes artifacts at the end.
- Keep Blender render plus extension within **30 s total**.

**BLENDER · DRONE PREVIZ TO PHOTOREAL**

```text
Edit video 1: transform the grey previz of the bridge into a photoreal concrete-and-steel suspension bridge at overcast midday, light traffic, light fog over the water; keep the drone camera path and all geometry unchanged.
```

**BLENDER · PRODUCT EXTEND**

```text
Extend Video 1 by 5 s: continue the camera orbit around the headphones as the studio lights dim to a single cool rim light. Keep the product shape and finish unchanged. No dialogue.
```

**BLENDER · CHARACTER FROM REFERENCE IMAGE**

```text
Edit video 1: replace the grey clay character with the knight in Image 1, polished steel armour and a red cloak; keep the walk animation, timing and camera unchanged. Overcast castle courtyard, wet cobblestones.
```

## 6. Problems & fixes

| Problem | Fix |
| --- | --- |
| Actor from the source video shows up | Use **Create** with the video as reference media, not Edit, and say "use only its camera motion; do not include the person". |
| It made a new clip instead of editing | Start with a trigger word: "Edit video 1: …" |
| Random dialogue appears | Quote lines, or write "No dialogue." |
| Upload rejected | Don't mix video inputs with first/last frames. Check the 30 s total limit. |
| Space warps on orbits | Keep camera arcs under 45°. |

| Credits per second in Beeble |  |
| --- | --- |
| Wan 3.0 | 480p 2 · 720p 4 · 1080p 7 |
| Happy Wan | 480p 3 · 720p 5 · 1080p 9 |

## Sources

- [Alibaba Cloud – Wan 3.0 video guide](https://www.alibabacloud.com/help/en/model-studio/wan3-video-generation-guide) (official)
- [Wan VACE guide](https://www.alibabacloud.com/help/en/model-studio/wan-vace-guide)
- [ComfyUI – Wan VACE](https://docs.comfy.org/tutorials/video/wan/vace)
- [Beeble changelog](https://beeble.ai/changelog)
- [Credit policy](https://docs.beeble.ai/help/credit-policy)
