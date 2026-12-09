# GPT Image Prompting Guide

**OPENAI · IMAGE GENERATION & EDITING IN BEEBLE**

*Covers GPT Image 2, 2.5 and 2.6 · Researched 9 Dec 2026*

> **The short version:** GPT Image follows instructions very literally. Lead with the subject and what the image is for. For complex images, use labelled sections (Scene / Subject / Details / Text / Constraints). Put text in quotes, and end every edit with "Do not change anything else."

## 1. Prompt structure

```text
[Subject + intended use: product photo, ad, diagram…] + [Composition, framing, placement] + [Materials, lighting, colour, medium] + [Text in quotes, with position + typography] + [Constraints: what must not appear]
```

For complex images, use labelled sections. GPT Image handles them very well:

```text
Scene: …
Subject: …
Details: …
Text: "…" (where, what font)
Constraints: …
```

- **Do** say **"photorealistic"** explicitly if you want a photo. Otherwise it may choose an illustration or stock-photo look.
- **Do** spell out framing for people: "full body visible, feet included", where they look, what they hold.
- **Do** use whatever format is easiest for you to edit: prose, a bullet list, even JSON-like blocks all work.
- Camera and lens terms ("50mm, shallow depth of field") act as *style cues*, not an exact simulation.
- **Length:** there's no official limit. OpenAI's own examples run from one sentence to a short labelled block.

## 2. Editing without re-rolling 20 times

```text
Change only [X] to [Y]. Preserve [identity / face / pose / layout / lighting / labels / camera angle / surrounding objects] exactly. Do not change anything else.
```

- **List everything that must stay.** GPT Image tends to "improve" things you didn't mention, so name them.
- **To remove something:** name the object and add "keep everything else identical".
- **Restate your constraints every turn.** Drift builds up over repeated edits.
- **2.6 trick:** upload a markup image, a copy with the target circled, so it knows exactly where to edit.
- If one area must stay pixel-perfect (like a logo), composite the approved edit back onto the original in Photoshop.

## 3. Reference images & consistency

- **Number each input and give it a role:** "Image 1 = scene, image 2 = the dog, image 3 = clothing style".
- **Say how to combine them:** "Put the dog from image 2 into the scene of image 1, wearing the scarf from image 3."
- **Recurring character:** make one reference sheet with the defining details, then **repeat those details in words** in every prompt. "Same style as before" alone is not enough.

## 4. Text in images

- Put the copy in **"quotes"** and give its **position** and **typography**.
- **Spell unusual names letter by letter** ("K-A-I-R-O-S").
- Say how many times it should appear, and add **"no extra text"**.
- Small or dense text needs a higher quality setting.

## 5. Settings in Beeble

| Model | Credits per image | Notes |
| --- | --- | --- |
| GPT Image 2.6 | 1K/2K/4K: Low 1/3/4 · Medium 2/4/6 · High 5/5/8 · X-High 8/8/13 · Max 17/18/29 | Newest. Listed as "Flare" (faster) and "Sunburst" (quality, precise edits) at the same price. |
| GPT Image 2.5 | Low/Medium 1 · High 4 · X-High 6 · Max 13 (any resolution) | Flare / Sunburst variants. Cheap at high resolution. |
| GPT Image 2 | 4 · high quality 16 | Older generation. |

- **Work cheap first:** find the composition at Low or Medium quality, then switch to High or X-High for the final.
- Choose **Sunburst** for precise edits and final quality, **Flare** for speed while exploring.
- Use **High or above** whenever the image has small text, labels or diagrams.
- For a transparent background, check the result really has transparency, not a painted checkerboard.

## 6. What NOT to do

- **Don't** expect a negative-prompt field. Write exclusions plainly: "no watermarks, no logos, no extra text".
- **Don't** rely on mood words alone ("epic", "cinematic"). Describe scale, atmosphere, light and colour.
- **Don't** trust numbers on generated charts or slides. It can make them up.

## 7. Common problems & fixes

| Problem | Fix |
| --- | --- |
| Image drifts after several edits | Restate the full keep-list every turn. Go back to the last good version. |
| Misspelled text or labels | Raise the quality, quote the text, spell tricky words letter by letter. |
| Clip-art or generic stock-photo look | State the exact style and medium you want, e.g. "photorealistic editorial photo, natural light". |
| Fake transparency (checkerboard) | Check the alpha channel. Re-run asking for a transparent background, not a checkered one. |

## 8. Example prompts

**GENERATE · POSTER WITH TEXT (LABELLED SECTIONS)**

```text
Poster for a jazz festival, vertical 2:3.
Scene: rainy night street in 1950s New Orleans, neon reflections on wet cobblestones, deep teal and amber palette.
Subject: a saxophonist silhouetted under a streetlamp.
Text: headline "BLUE NOTE NIGHTS" in tall condensed Art Deco capitals across the top; "March 14–16" small at bottom centre.
Constraints: render each text once, no extra text, no logos.
```

**EDIT · CHANGE ONE THING**

```text
Change only the jacket colour of the woman in image 1 to deep burgundy wool. Preserve her face, hairstyle, pose, the background, lighting and camera angle exactly. Do not add or remove anything else.
```

**GENERATE · PRODUCT PHOTO**

```text
Photorealistic e-commerce product photo of a matte sage-green ceramic water bottle with a bamboo cap, standing upright, centred, on a seamless warm-white background. Soft large key light from the upper left, subtle contact shadow, no reflections on the background. Square 1:1. No text, no props.
```

**COMBINE REFERENCES**

```text
Image 1 is a cosy reading nook. Image 2 is a golden retriever. Put the dog from image 2 curled up asleep on the armchair in image 1, matching the warm lamp light and soft shadows of image 1. Keep the room, furniture and camera angle of image 1 unchanged.
```

## Sources

- [OpenAI – Image prompting guide](https://developers.openai.com/api/docs/guides/image-prompting)
- [OpenAI Cookbook – Image generation models prompting guide](https://developers.openai.com/cookbook/examples/multimodal/image-gen-models-prompting-guide)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy) (credit costs)
