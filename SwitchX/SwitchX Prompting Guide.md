# SwitchX Prompting Guide

**BEEBLE · VIDEO-TO-VIDEO RELIGHTING & RESTYLING**

*Covers SwitchX 3.0 (current), 2.0 and 1.0 · Researched 9 Dec 2026*

> **The short version:** SwitchX keeps your actor's performance exactly as shot and regenerates everything else. The mask decides what is kept, the reference image decides the look, and the prompt describes the new world. Get the mask and reference right first; the prompt then only has to fill in the scene.

## 1. How the three inputs work together

| Input | What it controls | Tips |
| --- | --- | --- |
| **Mask** | Where change is allowed. **White = kept** (relit only), **black = fully generated**. | Use the narrowest mode that does the job. Keep tracking markers inside the white area: SwitchX can't see markers in the black area. |
| **Reference image(s)** | The overall look: light direction, mood, colour grade, wardrobe or style, world. | The reference drives lighting more than the prompt does. Up to 4 in 3.0, 1 in 2.0 and 1.0. |
| **Prompt** | What's in the generated areas. In 3.0 it can also describe *action and timing*. | 3.0 follows the prompt much more closely than 2.0. You need at least a prompt or a reference. |

Inside the mask, the original pixels stay locked frame by frame: shape, motion, expression and performance. Only lighting and style are adapted. Beeble calls this "Source-Locked Rendering". Aspect ratio and frame rate always match your source.

## 2. Choosing a mask mode

| Mode | What it does | Use it for |
| --- | --- | --- |
| **Auto** | Finds the main subject in frame 1 and tracks it. | Background swaps, relighting, virtual production. |
| **Select** | Click objects in the Alpha Editor (SAM3 + MatAnyone). Left-click adds, right-click removes. Add face and hands as separate objects. **Invert** generates *inside* the selection instead. | Keeping specific objects; with Invert, outfit swaps or turning a hand into a robot arm. |
| **Fill** | Keeps the whole frame, so geometry and composition stay and only light or style changes. | Pure relight or grade changes, e.g. day to night. |
| **Upload** | Your own black-and-white matte video from Nuke or After Effects, read pixel by pixel. | Precise control when Auto or Select isn't clean enough. |

## 3. What to write in the prompt

Be specific: Beeble's docs warn that vague prompts give poor results. Describe the **world and the light**, not your subject. The subject is locked, so describing them wastes words, unless you're regenerating wardrobe with Select + Invert.

```text
[Location + set details] + [time of day, weather] + [key light: direction, quality, colour] + [practical lights in the scene] + [atmosphere: haze, rain, dust] + [grade + lens/film feel] + (3.0 only) [background action + when it happens] + [which @Image supplies what]
```

- **Do** keep your lighting words consistent with the reference. If they disagree, the two inputs fight and you get muddy results.
- **Do** name references in 3.0 with **@Image1** to **@Image4**. Type `@` or click the reference chip, e.g. "location from @Image1, colour palette from @Image2".
- **Do** describe timed action in 3.0, e.g. "a flock of pigeons takes off as he runs past".
- **Don't** describe the actor's face, body or performance. It's locked and those words are ignored or cause drift.

> Auto pilot (1.0) writes the prompt from your reference for you. Check whether it is still offered in 3.0.

## 4. Making a great reference image

1. Grab the **most representative frame** of your shot.

2. Edit it into the target look: your subject composited into the new world and relit the way you want. Use Photoshop, or Beeble's *Create with AI* (Nano Banana, Seedream or GPT Image) or Canvas.

3. Include **subject and environment together**. A background-only reference can't show SwitchX how the subject should be lit.

4. Imperfections are fine. Even if the face changes in the reference, only light and style transfer.

5. For a multi-shot sequence, keep the references consistent with each other. In 3.0, references can also be location photos, floor plans, storyboards, character sheets, props, mood palettes or later keyframes.

## 5. Workflow that saves credits

1. **Iterate at 720p**: 6 credits per 30 frames (2.0/3.0), versus 20 at 1080p and 80 at 2160p.

2. Once a take looks right, use **Finish** to re-render it at 1080p or 4K. Finish works from the original source rather than upscaling.

3. Billing is per 30 frames, rounded up, minimum 80 frames (a still image counts as 80). Example: a 360-frame 4K shot in 3.0 = 12 × 80 = **960 credits**.

|  | 3.0 | 2.0 | 1.0 |
| --- | --- | --- | --- |
| Max frames | 360 (15 s @ 24 fps) | 480 | 240 |
| Reference images | Up to 4 | 1 | 1 |
| Resolutions | 720p / 1080p / 2160p | 720p / 1080p / 2160p | 720p / 1080p |
| Camera tracking | Always on | On / Off | No |
| Output | 8-bit MP4, 10-bit MOV | 8-bit MP4, 10-bit MOV | 8-bit MP4 |

> 2160p and 10-bit MOV need a Professional, Max or Team plan. The resolution setting caps the shortest side.

## 6. Source footage checklist

- MP4/MOV or PNG/JPEG, up to 2 GB. ProRes 422 (Proxy/LT/422/HQ) up to 4.5 GB, but it can't be trimmed in the app, so trim first.
- **Rejected:** ProRes 4444 with alpha, variable frame rate, anything above 60 fps.
- Compression artifacts carry into the output. Use high-bitrate H.264: 40–60 Mbps at 1080p, or CRF 16, Rec.709.
- Clean subject separation helps. SwitchX can't recover detail the camera never captured.

## 7. Known limitations

- Runs in the Beeble Cloud app only, not in Beeble Studio.
- 3.0 caps at 360 frames, fewer than 2.0's 480. Split longer shots.
- Camera tracking can't be turned off in 3.0. Use 2.0 with tracking Off if you need a static background.
- Simple linear pans or trucks with little parallax in the kept area track poorly.

## 8. Example prompts

**DAY → NIGHT RELOCATION · AUTO MASK · 1 REFERENCE**

```text
Same take, relocated to a rain-slicked Tokyo side street at night. Neon signage in magenta and cyan behind him, warm sodium streetlight as key from camera left, soft cyan rim light from the signs, wet asphalt reflections, light drifting haze. Cinematic teal-orange grade, deep blacks, 35mm film grain. Match lighting and palette to @Image1.
```

**3.0 · MULTIPLE REFERENCES + TIMED ACTION · AUTO MASK**

```text
Use the location from @Image1 and the late-afternoon light and colour palette from @Image2. Low golden sun backlighting from frame right, warm bounce on the face, dust in the air. In the background, market stall awnings flap in the wind, and a flock of birds lifts off the rooftops as she turns her head. Soft contrast, Kodak 250D look.
```

**WARDROBE SWAP · SELECT + INVERT ON THE JACKET**

```text
Replace the jacket with a worn brown leather flight jacket with a sheepskin collar, scuffed at the elbows. Keep the existing scene lighting: soft window light from camera right, warm interior tones.
```

**PURE RELIGHT · FILL MASK**

```text
Same room and composition, now at blue hour. Cool ambient light through the windows, a single warm tungsten practical lamp on the desk as key from frame left, gentle falloff into shadow, subtle haze. Moody, low-key grade.
```

## Sources

- [beeble.ai/features/switchx](https://beeble.ai/features/switchx)
- [docs.beeble.ai/beeble/switchx](https://docs.beeble.ai/beeble/switchx) (3.0)
- [switchx-2](https://docs.beeble.ai/beeble/switchx-2)
- [switchx-1](https://docs.beeble.ai/beeble/switchx-1)
- [docs.beeble.ai/help/credit-policy](https://docs.beeble.ai/help/credit-policy)
- [docs.beeble.ai/beeble/canvas](https://docs.beeble.ai/beeble/canvas)
- [docs.comfy.org – Beeble SwitchX node](https://docs.comfy.org/built-in-nodes/BeebleSwitchXVideoEdit)
- [invideo.io – Beeble SwitchX compositing](https://invideo.io/blog/beeble-switchx-compositing/) (third party; some details outdated)
