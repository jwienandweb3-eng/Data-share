# Ideogram Prompting Guide

**IDEOGRAM · TEXT-HEAVY & DESIGN IMAGE GENERATION IN BEEBLE**

*Covers Ideogram 4.5 · Researched 9 Dec 2026*

> **The short version:** Ideogram is the go-to model for **images with words in them**: posters, banners, packaging, social graphics. Say what the image is **for** first, quote every piece of text near the start, and place each block on the canvas ("top 30%", "bottom strip"). Turn **Magic Prompt off** once your prompt is finished.

## 1. Prompt structure

```text
[Format / deliverable] + [Subject] + [Setting] + [Text blocks: "exact words", position, type style] + [Lighting] + [Camera] + [Palette]
```

- Start with the **deliverable**: "Vertical 4:5 Instagram poster for…", "16:9 hero banner for…". Words near the start carry the most weight.
- **Full sentences** beat tag lists, because they show how elements relate.
- A long, specific prompt is followed closely, but a focused one is easier to control.

## 2. Text

- **Quote every string**, list the strings in reading order, and give each its own position and style.
- Describe the typeface by its traits: serif or sans, weight, width, case, letter spacing.
- Keep copy **short**: headlines, labels, prices, buttons. Set paragraphs of body text in your own layout tool.
- For non-Latin scripts, paste the text in its native script and state the direction (vertical Japanese, right-to-left Arabic).
- Add "**No other text in the frame**" to stop stray words appearing.

## 3. Layout, copy space and brand colours

- Anchor blocks to regions: "top 60%", "left third", "footer strip".
- **Copy space:** say where the subject sits, how much of the frame is empty, and what the empty area looks like ("the left 45% is plain pale-grey sky").
- **Brand colours:** list hex codes with plain names, and add "palette strictly limited to …".

## 4. Settings that matter

| Setting | Advice |
| --- | --- |
| **Magic Prompt** | Expands short prompts, but can add props or change your layout. **Off** for finished briefs and A/B tests; on for quick ideas. |
| **Quality** | Low 2 · Medium 3 · High 10 credits. Draft on Low (brand names still render cleanly), then finish on High. |
| **Aspect ratio** | Set it in the controls. Writing "16:9" in the prompt does nothing. |
| **Seed** | Keep it fixed when you compare wording changes. |
| **References** | Up to 4 images. Number them, take one specific thing from each, and make one edit per prompt. |

## 5. What not to do

- **Don't** write negatives: "an empty street", not "no people".
- **Don't** use Midjourney or Stable Diffusion syntax. `::1`, `(important)` and `--ar` get read as literal words.
- **Don't** write "transparent PNG" or "16:9" in the prompt. Use the settings.

## 6. Problems & fixes

| Problem | Fix |
| --- | --- |
| Letters dropped in long lines | Shorten the line, or give it more room on the canvas. |
| Layout rewritten or extra props | Turn Magic Prompt off. |
| Extra headings or made-up text | Add "the frame contains only this copy", and proofread numbers. |
| Subject covers the text area | Describe the empty copy space and where the subject sits. |

## 7. Example prompts

**EVENT POSTER · MAGIC PROMPT OFF · 4:5**

```text
Vertical 4:5 Instagram poster for a jazz night. Top 30%: large condensed bold sans-serif headline "BLUE HOURS" in cream, wide letter spacing. Centre: a saxophonist silhouetted against a deep navy (#0B1F3A) backdrop with a single amber spotlight from above. Bottom strip: smaller cream text "FRI 12 DEC · 9PM · THE CELLAR". Palette strictly limited to navy #0B1F3A, cream #F3E9D2, amber #E8A33D. No other text in the frame.
```

**WEB BANNER WITH COPY SPACE · 16:9**

```text
16:9 hero banner for an outdoor-gear website. A hiker in a red jacket stands on a rocky ridge in the right third, 85mm lens, soft overcast light, misty valleys below. The left 45% of the frame is calm, plain pale-grey sky with nothing in it, reserved for copy. No text.
```

**PACKAGING**

```text
Front view of a matte kraft-paper coffee bag on a white background, soft studio light. Centred black serif label "SLOW MORNING" in uppercase, with a smaller line below in thin sans-serif "Single Origin · Ethiopia · 250g". A small line drawing of a coffee plant above the title. No other text.
```

## Sources

- [Ideogram – Prompting tips](https://docs.ideogram.ai/using-ideogram/prompting-tips)
- [Ideogram – Magic Prompt](https://docs.ideogram.ai/using-ideogram/generation-settings/magic-prompt) (official)
- [Runware – Ideogram 4.5 prompting](https://runware.ai/docs/models/ideogram-4-5/guides/prompting)
- [Runware – Text and design](https://runware.ai/docs/models/ideogram-4-5/guides/text-and-design)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy)
