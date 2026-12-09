# Qwen Image Prompting Guide

**ALIBABA QWEN · IMAGE GENERATION & EDITING IN BEEBLE**

*Covers Qwen Image 2.1 · Researched 9 Dec 2026*

> **The short version:** Qwen Image's big strength is **accurate text**, in both Chinese and English, and **precise editing**. Write layered, descriptive sentences and **state positions and counts explicitly**, because anything you leave out the model decides for you. For edits, image 1 is the one being changed: say what changes and what stays.

## 1. Prompt structure

```text
[Subject + purpose] + [Camera angle] + [Composition: what's left / centre / right] + [Details & props] + [Lighting] + [Style]
```

- **Descriptive sentences**, not keywords. Long, detailed prompts work well.
- State **positions and counts**: "three cups in a row, left to right".
- For wide frames, describe them **left → centre → right** so no subject gets dropped.

## 2. Text in images (its strongest feature)

- Wrap each string in **"double quotes"**, exactly as it should be printed.
- Describe its position, size, weight and alignment.
- A Chinese headline with an English subline works well. Characters and punctuation come through exactly.
- End with "**No other text anywhere**" to stop stray text.

## 3. Editing with reference images

- Attaching images switches Qwen to **edit or composite mode**. It takes up to 10 references.
- **Image 1 is the image being edited.** Give every other image a role ("use the lemon from image 2").
- Name what changes **and** what stays the same.
- Make one or two changes per pass, and chain edits rather than stacking many in one prompt.
- You can mark the area to edit by drawing a circle or arrow on the image before uploading it.
- The identity of people and products is kept well across edits.

```text
In image 1, [change]. [Add / use X from image 2]. Keep [shape / lighting / background / face] unchanged.
```

## 4. Settings

- **Size:** native about 2K. Going much higher (e.g. 4K) loses accuracy.
- **Prompt extend / rewriter:** helps short prompts. Turn it **off** for repeatable results, because with it on, the same seed won't give the same image.
- **Negatives:** there's no separate field in hosted versions. Short inline exclusions ("no logos, no people") work.
- **Transparent background:** say so at the start and end with "background is transparent".
- **Credits:** 8 per image (1K–2K).

## 5. Problems & fixes

| Problem | Fix |
| --- | --- |
| Text lands in random places | Quote it and give its position. |
| Subjects missing in a wide frame | Describe left → centre → right. |
| Can't reproduce a result | Turn prompt extend off and keep the seed. |
| Edit changes too much | Add "keep … unchanged", and split it into smaller edits. |

## 6. Example prompts

**BILINGUAL MENU BOARD · 3:4**

```text
A minimalist tea-shop menu board, 3:4, flat lay on warm walnut wood. Top centre: large black brush-style headline "春日新茶" with an English subline below in thin grey sans-serif, "Spring Tea Selection". Three rows below, left-aligned: "Longjing — ¥38", "Bi Luo Chun — ¥42", "White Peony — ¥35" in medium-weight serif. A small ceramic cup at the bottom right. Soft diffused daylight from above. No other text anywhere.
```

**EDIT · TWO IMAGES**

```text
In image 1, replace the label text on the bottle with "CITRUS NO.3" in the same font, colour and position, and place the lemon from image 2 beside the bottle on the left. Keep the bottle shape, lighting, shadows and background unchanged.
```

## Sources

- [QwenLM – Qwen-Image 2.1](https://github.com/QwenLM/Qwen-Image-2.1) (official)
- [Runware – Qwen Image 2.1 prompting](https://runware.ai/docs/models/alibaba-qwen-image-2-1-pro/guides/prompting)
- [ComfyUI – Qwen Image 2.1](https://docs.comfy.org/tutorials/image/qwen/qwen-image-2-1)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy)

> Beeble lists Qwen Image 2.1 only in its FAQ, so check it's available in the Image Generator before planning around it.
