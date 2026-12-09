# Z-Image Prompting Guide

**TONGYI (ALIBABA) · IMAGE GENERATION IN BEEBLE**

*Covers Z-Image Turbo and Z-Image Base · Researched 9 Dec 2026*

> **The short version:** Z-Image likes **long, detailed, descriptive prompts** written like directions to a photographer. Always state the style; otherwise the model picks its own. It's very good at **Chinese and English text**. Turbo ignores negative prompts, so describe what you want instead.

## 1. Turbo or Base?

| Model | What it's like | Credits |
| --- | --- | --- |
| **Turbo** | Very fast, high quality. Different seeds look alike. **Negative prompts do nothing**. | 1 |
| **Base** | Slower, with more variety between results. Follows secondary details better and **supports negative prompts**. | 2 |

> Use Turbo for quick, cheap iterations. Switch to Base when you need variety, a negative prompt, or small details it keeps missing.

## 2. Prompt structure

```text
[Subject with concrete attributes + action] + [Environment] + [Style] + [Composition: angle, lens, framing] + [Lighting]
```

- Write **descriptive sentences**. The official examples are long, detailed paragraphs.
- **Length:** around 80–250 words, built around 3–5 key visual ideas. Prompts over about 300 words may lose coherence.
- Use **concrete words** instead of vague ones: "weathered copper", not "beautiful".
- **Always name the style** (documentary photo, watercolour, 3D render…).
- Don't mix contradictory styles (photoreal and cartoon).

## 3. Text in images

- Turbo renders complex **Chinese and English** text accurately.
- Put each string in **"quotes"** and say where it sits and what the lettering looks like ("bold brush calligraphy", "thin white sans-serif").
- You can write Chinese strings directly inside an English prompt.

## 4. Negatives

- **Turbo:** no negatives. Write "sharp focus" rather than "no blur".
- **Base:** a short negative list works, e.g. `blurry, low detail, watermark, extra objects`.

## 5. Problems & fixes

| Problem | Fix |
| --- | --- |
| Every Turbo result looks the same | Change the prompt wording, or use Base for variety. |
| Small details ignored | Cut to fewer key ideas, or switch to Base. |
| Model invents its own look | State the style and the lighting explicitly. |
| Short prompt gives a bland image | Expand it into 3–5 full descriptive sentences. |

> Z-Image is a generation model. For editing with reference images, use FLUX, Qwen Image, Nano Banana or Seedream.

## 6. Example prompts

**TURBO · STREET PHOTO WITH BILINGUAL SIGN**

```text
A night-market food stall in Chengdu photographed at eye level with a 35mm lens. An elderly vendor in a navy apron ladles red chili oil over dumplings; steam rises into warm tungsten light from a bare bulb. A red lacquered sign above the stall reads "老王抄手" in bold brush calligraphy, with a small white line below reading "Since 1988". Shallow depth of field, busy blurred crowd behind, documentary colour photography, natural film grain.
```

**BASE · ILLUSTRATION WITH NEGATIVE PROMPT**

```text
Isometric 3D illustration of a tiny greenhouse library, wooden shelves of books between potted ferns, a reading chair by the glass wall, soft morning light, pastel mint and peach palette, clean render.
Negative: blurry, low detail, text, watermark, extra objects
```

## Sources

- [Tongyi-MAI – Z-Image-Turbo model card](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo)
- [Z-Image (Base) model card](https://huggingface.co/Tongyi-MAI/Z-Image) (official)
- [fal – Z-Image Turbo prompt guide](https://fal.ai/learn/devs/z-image-turbo-prompt-guide) (third party)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy)

> Word-count guidance is from a third-party guide. The official docs only say long, detailed prompts work best.
