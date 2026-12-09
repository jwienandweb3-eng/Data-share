# Seedream Prompting Guide

**BYTEDANCE · IMAGE GENERATION & EDITING IN BEEBLE**

*Covers Seedream 5.5, 5.0 Pro, V5 Lite and V4.5 · Researched 9 Dec 2026*

> **The short version:** start with the **format** ("a magazine cover", "a product ad"), then the subject, composition, lighting, any text, and style. Use natural sentences, put the most important things first, and keep it tight. For edits, name the one change and pin everything that must stay.

## 1. Prompt structure

```text
[Format / use case] + [Subject] + [Composition / framing] + [Lighting] + [Text in "quotes" with font, weight, colour, placement] + [Style / finish]
```

- **Do** put the **format first**: "A magazine cover…", "Design a logo for…", "A 2x2 storyboard of…". It sets everything else.
- **Do** put the **most important elements early**. Seedream weighs the start of the prompt most.
- **Do** write natural sentences, not keyword lists.
- Every detail you skip is a decision you hand to the model. If you care about it, say it.

## 2. Prompt length

| Model | Sweet spot |
| --- | --- |
| Seedream 5.0 Pro / 5.5 | Clear and specific. Stay well under ~600 words (hard limit ~3000 characters). Longer prompts scatter attention, so sharpen vague phrases instead of adding more. |
| Seedream V4.5 | About 30–100 words. Long prompts confuse it (third-party advice from fal.ai). |

## 3. Editing without re-rolling 20 times

```text
[One change], keeping [pose / expression / silhouette / camera angle / backdrop / lighting] unchanged.
```

- **Name the one change, then pin what stays by name.** Anything you don't mention tends to drift.
- **Draw on the image:** put a red box or arrow on the input and say "place a painting where the red rectangle is, then remove the red marks".
- **Hard-to-describe changes:** give a before/after pair plus your target image, and say "apply the same change to image 3".
- **Seedream 5.5 is the best editor in the family.** ByteDance says untouched areas stay stable for up to 100 rounds of editing, so use it for long iterative edits.

## 4. Reference images & consistency

- Label inputs **"Image 1", "Image 2"**, **and** describe them by content: "Image 2, the tan leather journal". Using both is the safest.
- 5.0 Pro takes up to **10** reference images. Beeble accepts up to 16 per run depending on the model.
- **Consistent series:** ask for "a series of 4 images" or "a 2x2 storyboard", describe each panel, and add **"consistent character design"**.

## 5. Text in images

- Put exact text in **"double quotes"** and add typeface, weight, colour and placement.
- Name the language if it isn't English. Chinese, Japanese and Korean are well supported.
- 5.5 is much better at small text. 5.0 still makes occasional typos in small or non-Latin text, so proofread.

## 6. Settings in Beeble

| Model | Credits per image | Best for |
| --- | --- | --- |
| Seedream 5.5 | 4 (1K) · 6 (2K) | Newest. Best realism, small text, stable multi-round editing, transparent output. |
| Seedream 5.0 Pro | 4 (1K–2K) | High quality, up to 10 references. |
| Seedream V5 Lite | 2 (2K–4K) | Cheap high-resolution drafts. |
| Seedream V4.5 | 2 (2K–4K) | Older and cheap. Keep prompts short. |

- **Iterate on a cheaper model or lower resolution, then switch for the final.** V5 Lite at 2 credits is a good sketchpad.
- Very wide or tall ratios are supported (up to 16:1 on 5.0 Pro). Set the aspect ratio in settings.

## 7. What NOT to do

- **Don't** over-stuff the prompt. Clarity beats length.
- **Don't** expect a negative-prompt field. Use "keep … unchanged" pins and simple negations like "not cartoonish".
- **Don't** bury the subject at the end.

## 8. Common problems & fixes

| Problem | Fix |
| --- | --- |
| Wrong format (e.g. a photo instead of a poster) | Put the format as the very first words. |
| Generic look, or the brand or product drifts | Supply reference images of the product, style or brand. |
| The edit changed other things | Add a pin clause naming everything that must stay. Use 5.5 for multi-round edits. |
| Subject misread | Move the subject to the front and break it into simpler, clearer parts. |

## 9. Example prompts

**GENERATE · MAGAZINE COVER WITH TEXT**

```text
A magazine cover, 3:4. A young ceramicist in a linen apron holds a freshly glazed celadon bowl, waist-up, centred, soft north-window light from the left, warm cream backdrop. Masthead "CLAY" at the top in heavy geometric sans-serif, deep olive; cover line "The Slow Craft Issue" bottom left in thin italic serif. Natural film-photo look, subtle grain.
```

**EDIT · FURNITURE SWAP WITH TWO IMAGES**

```text
Image 1 is the living room, Image 2 is a mustard velvet armchair. Replace the grey armchair in Image 1 with the armchair from Image 2, matching the room's daylight and floor shadows. Keep the exact walls, rug, plants, camera angle and colour grade unchanged.
```

**CONSISTENT STORYBOARD**

```text
A 2x2 storyboard, consistent character design: a red-haired courier girl in a yellow raincoat.
Panel 1: she cycles through a rainy city street at dusk. Panel 2: she checks a parcel label under a shop awning. Panel 3: she climbs stairs in a dim apartment block. Panel 4: she hands the parcel to a smiling old man at his door. Soft cinematic lighting, muted teal and warm orange palette.
```

## Sources

- [ByteDance Seed – Introducing Seedream 5.5](https://seed.bytedance.com/blog/more-realistic-images-more-stable-editing-across-100-rounds-introducing-seedream-5-5)
- [Replicate – How to prompt Seedream 5](https://replicate.com/blog/how-to-prompt-seedream-5)
- [Runware – Seedream 5.0 Pro prompting guide](https://runware.ai/docs/models/bytedance-seedream-5-0-pro/guides/prompting.md)
- [fal.ai – Seedream V4.5 prompt guide](https://fal.ai/learn/devs/seedream-v4-5-prompt-guide) (third party)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy) (credit costs)

> ByteDance's official prompt guide pages couldn't be read, because they load by script. This guide uses ByteDance's own blog plus the Replicate, Runware and fal.ai guides.
