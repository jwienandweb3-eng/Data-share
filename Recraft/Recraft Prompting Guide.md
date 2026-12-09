# Recraft Prompting Guide

**RECRAFT · DESIGN-FOCUSED IMAGE GENERATION IN BEEBLE**

*Covers Recraft V4.1 Pro, Utility and Utility Pro · Researched 9 Dec 2026*

> **The short version:** Recraft is built for design work: logos, icons, posters, product mockups and illustration. **Name the medium first** ("A flat vector logo of…"), then layer details from most to least important. Put every piece of text in quotes. For predictable, flat assets use **Utility**; for expressive images use **Pro**.

## 1. Which Recraft to use

| Model | Best for | Credits |
| --- | --- | --- |
| **V4.1 Pro** | Expressive, makes its own creative choices: editorial and brand campaigns, dramatic lighting | 8 |
| **Utility** | Cheap and predictable: flat lighting, front-facing, simple scenes. Mockups, product shots, icon sets. | 2 |
| **Utility Pro** | The same flat look at final-render quality | 8 |

> Workflow: draft on Utility (2 credits), then re-render the keepers on Utility Pro. Don't ask Utility for moody or dramatic light; it stays flat by design.

## 2. Prompt structure

```text
[Medium / format] of [subject] + [environment] + [framing / pose] + [details] + [lighting] + [camera] + [mood]
```

- **Order matters:** go from global to local, most important first.
- **Short prompts (under about 15 words)** make Recraft improvise the composition and mood. That's good for exploring, but unpredictable.
- **Long, layered prompts** are followed accurately. Use them when you know what you want.

## 3. Prompting by type of work

| Type | What to describe |
| --- | --- |
| **Logo / vector** | Graphic type, shape logic, a strict palette, line weight, layout. Add constraints like "no gradients, no shadows". Avoid texture or material words. |
| **Illustration** | Drawing logic: line behaviour, colour logic, surface treatment (not camera terms) |
| **3D** | Render type, materials, lighting and camera, as you would for a render engine |
| **Poster** | Format, background layer, graphic layer, type hierarchy, where each piece of text goes |
| **Photoreal** | Concrete detail ("85mm f/1.8, soft overcast light") rather than piled-up dramatic adjectives |

## 4. Text and brand colours

- **Quote every string.** Unquoted words are read as scene description.
- Describe the hierarchy: headline size and position, secondary lines, and what surface the text is printed on.
- **Brand colours:** name a strict palette in the prompt ("strict two-colour palette of deep teal and cream") and assign each colour to an element. If Beeble shows a colour picker or palette control, use it too.

## 5. Problems & fixes

| Problem | Fix |
| --- | --- |
| Generic or flat result | Add layers: environment, details, lighting. |
| Unpredictable creative choices | Switch to Utility, or write a longer and more specific prompt. |
| Muddy, textured vectors | Remove material words and describe geometry and line weight. |
| Text in the wrong place | Quote it and state its position and size. |

## 6. Example prompts

**LOGO · PRO**

```text
Minimal flat vector logo mark for a cycling café: a single continuous-line bicycle wheel that doubles as a coffee cup rim, geometric circles, uniform stroke weight, strict two-colour palette of deep teal and cream, centred on a plain background, no gradients, no shadows, no text.
```

**PRODUCT MOCKUP · UTILITY PRO**

```text
Front-facing studio shot of a white aluminium water bottle with a bamboo cap on a light grey seamless backdrop, even flat lighting, label in bold sans-serif reading "TIDE", centred with generous margins.
```

**POSTER · PRO**

```text
A screen-printed style festival poster, portrait format. Background: warm sand colour with subtle paper grain. Graphic layer: three overlapping orange and magenta sun circles above a stylised desert horizon. Top: large bold condensed headline "MIRAGE" in deep navy; bottom: smaller line "DESERT SOUND · 14–16 MAY".
```

## Sources

- [Recraft – Prompting with V4](https://www.recraft.ai/docs/prompt-engineering-guide/prompting-with-recraft-v4) (official)
- [Runware – Recraft V4.1 prompting](https://runware.ai/docs/models/recraft-v4-1/guides/prompting)
- [Vercel – Recraft V4.1 Utility Pro](https://vercel.com/ai-gateway/models/recraft-v4.1-utility-pro)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy)

> Recraft's own app has style and colour-palette controls. Beeble may not show them all, but the prompt rules above still apply.
