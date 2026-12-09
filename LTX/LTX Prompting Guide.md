# LTX Prompting Guide

**LIGHTRICKS · VIDEO GENERATION IN BEEBLE**

*Covers LTX 2.3 Pro and LTX 2.3 Fast · Researched 9 Dec 2026*

> **The short version:** write **one flowing paragraph** in present tense, in the order things happen, in 4– 8 sentences. No tags, no shot lists. Describe the camera move relative to the subject, and say what the frame looks like when the move ends.

## 1. Prompt structure

Lightricks' official order:

```text
[Shot type + genre] → [Setting: light, palette, textures, mood] → [Action, in order] → [Characters: age, hair, clothing] → [Camera move + where it ends] → [Audio: ambience, sound effects, speech]
```

- **Do** write it as one chronological paragraph, like a paragraph from a novel or screenplay.
- **Do** use strong action verbs and physical emotion cues ("she exhales and drops her shoulders").
- **Do** keep **one consistent lighting logic** and **few characters**.
- **Length:** 4–8 descriptive sentences, 200 words or fewer. Every sentence should add something you can see or hear.

## 2. Camera

- **Moves:** follows, tracks, pans across, circles around, tilts upward, pushes in, pulls back.
- **Framing:** overhead view, handheld, over-the-shoulder, wide establishing, static frame.
- **Pacing:** slow motion, time-lapse, lingering shot, freeze-frame, fade-in / fade-out.
- **Always say where the move ends:** "the camera slowly pushes in, ending on a close-up of her hands".

## 3. Image-to-video

- LTX treats image-to-video as **one continuous take** from your opening frame. Only describe a cut if you want one.
- Describe the **motion that follows** from the image. Don't re-describe what's already in it.

## 4. Audio & dialogue (generated with the video)

- Describe ambience, music, speech and singing in the same paragraph.
- **Quote spoken lines** and name the language or accent: *she murmurs in Portuguese, "Perfeito."*
- Volume words set the delivery: whisper, mutter, shout.
- Write "no music" when you want only natural sound.

## 5. Settings & credits in Beeble

| Model | Credits per second | Use for |
| --- | --- | --- |
| LTX 2.3 Pro | 1080p 3 · 1440p 6 · 4K 12 | Final renders, very cheap 4K |
| LTX 2.3 Fast | 1080p 2 · 1440p 4 · 4K 8 | Quick tests at full HD |

**LTX is the cheapest route to 1080p and 4K in Beeble.** Test on Fast at 1080p, then render the final on Pro.

## 6. What NOT to do

- **Don't** paste prompts written for other models, especially shot lists, brackets or tags. LTX wants one paragraph.
- **Don't** crowd the frame or mix many light sources.
- **Don't** ask for chaotic physics (explosions of debris, tangled crowds).
- **Don't** rely on exact on-screen text. Add titles in post.
- **Don't** change costumes or locations without explaining it.

## 7. Common problems & fixes

| Problem | Fix |
| --- | --- |
| Action feels rushed or the timing is off | Write the pauses in ("she pauses, then…"), or set the duration explicitly. |
| The camera move ends somewhere random | Describe the final framing of the move. |
| Muddy lighting | Name one clear key light and stick to it. |
| Characters blend or warp | Fewer characters, clear clothing and hair descriptions, slower motion. |

## 8. Example prompts

**TEXT-TO-VIDEO · ONE FLOWING PARAGRAPH WITH SOUND**

```text
A cinematic medium-wide shot inside a small Lisbon bakery at dawn. Warm tungsten light from a single pendant spills over flour-dusted counters and blue azulejo tiles. A baker in her sixties with silver hair in a bun and a white apron slides a tray of golden pastries from the oven, pauses to inhale the steam, and smiles. The camera slowly pushes in, ending on a close- up of her flour-covered hands arranging the pastries. Oven door creak, crackling crust, and soft street noise outside; she murmurs in Portuguese, "Perfeito."
```

**IMAGE-TO-VIDEO · MOTION THAT FOLLOWS THE FRAME**

```text
The skateboarder bends his knees and kicks off down the empty concrete ramp, wheels rattling. The camera tracks alongside at hip height, then pulls back to a wide shot as he carves up the far wall and lands smoothly. Late-afternoon sun flares into the lens. Echoing wheel roar and a distant dog bark; no music.
```

**ATMOSPHERIC SINGLE SHOT**

```text
A slow, lingering overhead view of a misty pine forest at first light. Pale golden sun breaks through the fog in soft beams. A lone hiker in a red jacket walks along a narrow trail from the bottom of the frame toward the centre. The camera tilts slowly upward, ending on the sun rising above the treeline. Birdsong, wind in the pines, crunching footsteps; no music.
```

## Sources

- [LTX – Prompting guide](https://docs.ltx.io/open-source-model/usage-guides/prompting-guide) (official)
- [Lightricks – LTX-2 GitHub](https://github.com/Lightricks/LTX-2)
- [fal.ai – How to use LTX-2.5](https://fal.ai/learn/tools/how-to-use-ltx-2-5)
- [Runware – LTX-2.5 Pro prompting](https://runware.ai/docs/models/lightricks-ltx-2-5-pro/guides/prompting)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy) (credit costs)

> Beeble offers LTX 2.3. Lightricks has since released LTX-2.5, which adds native multi-shot. The prompting style is the same paragraph-based approach.
