# Nano Banana Prompting Guide

**GOOGLE · IMAGE GENERATION & EDITING IN BEEBLE**

*Covers Nano Banana 3, Pro, 2, 2.1 and 2 Lite (Gemini image models) · Researched 9 Dec 2026, Nano Banana 3 added 11 Dec 2026*

> **The short version:** write a full-sentence creative brief, not a list of keywords. Give the subject, what it's doing, where, how it's framed, and the style. For edits, say exactly what to change and then what to keep, and make one change per turn.

## 1. Prompt structure

Google's recommended order:

```text
[Subject] + [Action] + [Location / context] + [Composition / camera] + [Style / lighting / technical specs] + (optional) Avoid: [short list]
```

- **Do** write natural sentences. Nano Banana is a language model that draws, so it reads a brief like a person would.
- **Do** say what the image is **for**, e.g. "a hero image for a coffee brand website". Purpose steers the whole look.
- **Do** write photorealism like a photographer's brief: camera, lens, film stock, the direction and quality of light, surface texture.
- **Do** split complex scenes into ordered steps ("First…, then…, finally…").
- **Length:** Google sets no limit. In practice, 1–5 specific sentences work well. Be precise rather than long.

## 2. Editing without re-rolling 20 times

```text
[Change] + [exact target] + [new material / colour, with HEX if it matters] + Keep [list what stays]. Change nothing else.
```

1. **Point at one element unambiguously**: by position ("the lamp on the left"), by image number ("in image 2"), or draw a red circle or box on a copy of the image and say "the object circled in red".

2. **Always add a keep clause**: "Keep the lighting, rug and camera angle unchanged. Change nothing else."

3. **One change per turn.** Several edits in one prompt is the main cause of unwanted changes.

4. **Branch from an approved master image.** Quality softens over long edit chains, so go back to your best version instead of editing the edit of the edit.

## 3. Reference images & consistency

| Model | Object refs | Character refs | Style refs |
| --- | --- | --- | --- |
| Nano Banana Pro | up to 6 | up to 5 | up to 3 |
| Nano Banana 2 / 2.1 | up to 10 | up to 4 | — |
| Nano Banana 3 | up to 10 | up to 4 | — |

> Google allows up to 14 images in total. The Nano Banana 3 split (10 objects, 4 characters) comes from Google's docs summary, not a stated table: check in the node. Beeble's Image Generator accepts up to 16 per run, depending on the model.

- **Number each image and give it a role:** "Image 1 = the model (talent), image 2 = colour palette, image 3 = the location".
- **Say what NOT to copy** from a reference, so its background or lighting doesn't bleed in: "use only the jacket from image 3, ignore its background".
- **Character consistency:** feed your best previous output back in as a reference when you generate new angles or scenes.

## 4. Text in images

- Put every exact string in **"quotes"** and give each one a role: headline, stat, call to action.
- Quote every line you want. Unspecified text invites filler copy.
- Name a standard font ("bold geometric sans-serif like Futura") and use HEX colours.
- Dense or curved text is where it fails most. Always proofread small text and translations.

## 5. Settings in Beeble

| Model | Credits per image | Best for |
| --- | --- | --- |
| Nano Banana Pro | 4 (1K/2K) · 8 (4K) | Highest quality, complex scenes, text, multi-reference |
| Nano Banana 2 | 4 (1K/2K) · 6 (4K) | Strong all-rounder |
| Nano Banana 2.1 | 2 (1K) · 3 (2K) · 5 (4K) | Cheapest at high resolution |
| Nano Banana 2 Lite | 2 (1K) | Fast drafts and ideas |
| Nano Banana 3 | 2 (1K) · 3 (2K) · 7 (4K) · 18 (8K) | Newest: precise edits, layers, transparent backgrounds, up to 8K |
| Nano Banana 3 Layers | 20 per run (up to 5 layers) | Splits a flat image into layers |

- **Draft at 1K, then upscale or re-run at 2K/4K** once the composition is right. This saves credits and attempts.
- Set the **aspect ratio** in the settings rather than describing it, and also mention the format ("vertical 4:5 poster") in the prompt.
- Google's API has a "thinking level" (high helps dense text and layouts). Beeble may not expose this control, so I couldn't confirm whether you can set it there.

## 6. Nano Banana 3: what's new and how to prompt it

Released 8 Dec 2026. Google calls it its "most precise image model yet" and now says to use it for new projects.

- **Same brief style as the others.** Google's photoreal template: *A photorealistic [shot type] of a [subject] in a [setting]. [Light]. Shot from a [camera angle] with a [lens type].* The more specific, the more control.
- **Edit one object only.** It finds the object's exact outline from a description, a tap or a doodle, and edits it alone. Name the object precisely and still add the keep clause: "Keep everything else exactly the same."
- **Hex colours and named fonts.** "Recolour the jacket to #2E1A47", "set the headline in Futura Bold". Put the exact text in quotes, as before.
- **Transparent background.** Describe only the subject, or write "isolated on a transparent background". Don't write "white background" or "checkerboard". For glass or smoke, say it is semi-transparent.
- **Layers** (Beeble: Nano Banana 3 Layers). Name each element you want as a layer (background, the person, the car, the title text) instead of only "split into layers". Ask it not to re-centre or crop.
- **Crowded scenes:** draw a red box on a copy of the image and send the clean original with it.
- **Resolution:** native 1K and 2K, upscale to 4K and 8K. Draft at 1K (2 credits), finish at 4K or 8K.
- **New wide and tall formats:** 1:4, 4:1, 1:8 and 8:1, as well as the usual ratios.
- **Better consistency** of the same subject over several edits and across reference images, and better text in other languages.
- Every image carries SynthID and C2PA content credentials.

## 7. What NOT to do

- **Don't** use keyword soup ("woman, beach, 8k, ultra detailed, masterpiece"). Sentences work better.
- **Don't** rely on negatives. There's no negative-prompt field. Say it positively: "an empty street", not "no cars". Save "no…" for short exclusions like "no logos, no extra text".
- **Don't** stack several edits in one turn.

## 8. Common problems & fixes

| Problem | Fix |
| --- | --- |
| The edit changed things you didn't ask for | Add a keep clause. If that's not enough, circle the target in red on a copy of the image. |
| Plastic, airbrushed skin | Describe pores, freckles, film grain and how light falls on the skin. Add "Avoid: airbrushed skin, HDR". |
| Random extra light sources | Name every light source in the scene. |
| Object moved when cut out or replaced | Add "keep the exact original position and size". |
| Wrong facts in infographics or diagrams | Always check the numbers and labels yourself. |

## 9. Example prompts

**GENERATE · PHOTOREAL PORTRAIT**

```text
A photorealistic medium shot of an elderly fisherman mending a bright orange net on a weathered wooden pier at dawn. Low sun from camera left casts long shadows; mist over the harbour behind him. Shot on an 85mm lens at f/2, Kodak Portra 400 tones, visible skin texture. Vertical 4:5. Avoid: HDR look, airbrushed skin.
```

**EDIT · PRODUCT SWAP WITH TWO IMAGES**

```text
Using image 1, replace the blue ceramic mug on the desk with the matte black thermos from image 2, matching the desk's lighting and reflections. Keep the laptop, plant, window light and camera angle exactly as they are. Change nothing else.
```

**GENERATE · POSTER WITH TEXT**

```text
A vertical 2:3 event poster for a summer night market. A lantern-lit street food alley, warm orange and deep navy palette (#F28C28, #1B2A4A), steam rising from the stalls. Headline "NIGHT BITES" in bold condensed sans-serif across the top, and "Fridays · 6PM–Midnight" small at the bottom centre. No other text, no logos.
```

**NANO BANANA 3 · ONE-OBJECT EDIT WITH HEX COLOUR**

```text
In image 1, recolour only the leather jacket the man is wearing to deep aubergine #3B1F3F, matte finish, same creases and stitching. Keep his face, hair, pose, the background and the lighting exactly the same. Change nothing else.
```

**NANO BANANA 3 · TRANSPARENT ASSET**

```text
A vintage brass pocket watch, lid open, polished with fine scratches, isolated on a transparent background. Soft studio light from the upper left, a crisp edge all round. Square 1:1, 4K.
```

**REFERENCE SHEET FOR A CONSISTENT CHARACTER**

```text
Image 1 is the character. Create a character turnaround sheet of her on a plain light-grey background: front, three-quarter, side and back views in a row, same outfit, hairstyle and proportions in every view. Flat even studio lighting. No text.
```

## Sources

- [Google Cloud – Ultimate prompting guide for Nano Banana](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana)
- [Google – Prompting tips for Nano Banana Pro](https://blog.google/products/gemini/prompting-tips-nano-banana-pro/)
- [Google – Nano Banana 3 launch](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) (8 Dec 2026)
- [Google AI Studio – Image generation docs](https://aistudio.google.com/docs/image-generation)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy) (credit costs)
