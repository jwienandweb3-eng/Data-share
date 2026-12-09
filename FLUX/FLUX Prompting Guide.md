# FLUX Prompting Guide

**BLACK FOREST LABS · IMAGE GENERATION & EDITING IN BEEBLE**

*Covers FLUX 3, FLUX.2 Pro / Max / Flex / Klein (images) and FLUX 3 Max (video) · Researched 9 Dec 2026*

> **The short version:** put the most important thing first and write full sentences. **FLUX has no negative prompt:** describe what should fill the space instead ("an empty promenade", not "no crowds"). Attach hex colours to a named object, put any text in quotes, and refer to reference images by number ("image 1", "image 2").

## 1. Which FLUX to use

| Model | Best for | Beeble credits |
| --- | --- | --- |
| **FLUX 3** | Newest. Best prompt-following, text and multi-reference edits. Expands short prompts automatically. | 2 (1K) · 5 (2K) · 25 (4K) |
| **FLUX.2 Pro** | Reliable all-rounder for production stills | 3 |
| **FLUX.2 Max** | Highest FLUX.2 quality and detail | 6 |
| **FLUX.2 Flex** | Typography and fine control (guidance and steps adjustable) | 8 |
| **FLUX.2 Klein** | Fast, cheap drafts. Uses your prompt exactly as written, with no expansion. | 1 |

## 2. Prompt structure

```text
[Image type / medium] + [Subject + action] + [Setting] + [Lighting] + [Camera / framing] + [Style & mood]
```

- **Lead with what matters most.** Earlier words carry more weight.
- **Full sentences** beat keyword lists, because they tie details together ("light falls across her left cheek"). Short tags like "golden hour" are fine inside sentences.
- **Length:**
  - **FLUX 3:** start with one or two sentences, then add only what you need to control.
  - **FLUX.2:** 30–80 words for most images, 80+ for complex scenes.
  - Cut any sentence that doesn't describe something visible.
- **Klein** uses your prompt word for word, so write it like a novelist: descriptive prose, with the light's source, direction and softness. End with "Style: … Mood: …".
- Skip quality tags ("masterpiece", "8k", "highly detailed"). They do nothing.
- English gives the most precise results.

## 3. Colour, text and structure

- **Hex colours:** tie each code to one object, e.g. "the kettle body is #1C1C1C". Works for brand colours, text and gradients.
- **Text in the image:**
  - Put the exact words in **"quotes"**, with the casing you want.
  - Say where the text sits and describe the type: weight, case, colour, a font it resembles ("like Helvetica").
  - Keep strings short and proofread small print.
- **JSON prompts (FLUX.2):** fields like `scene`, `subjects`, `style`, `color_palette`, `lighting`, `camera`. They work as well as prose and are handy for repeatable templates.

## 4. Editing & reference images

- **How many references:** up to 10 on FLUX 3, up to 8 on FLUX.2 Pro/Max/Flex, up to 4 on Klein.
- Refer to each reference **by number and give it a role**: "the person from image 1, wearing the jacket from image 2, in the style of image 3".
- There is no mask. The prompt alone defines the edit, so write it as: **what to change, where, how, and what stays the same**.
- The aspect ratio follows image 1 when it's set to auto. Put the right-shaped image first, or set the ratio yourself.

```text
Change [target] in image 1 to [new look]. Keep [face / pose / background / lighting] unchanged.
```

## 5. What not to do

- **Don't** write negatives. "No people" tends to *add* people. Write "an empty street" instead, and "sharp focus throughout" instead of "no blur".
- **Don't** rely on exact counts, comparisons or "if" clauses. They're unreliable.
- **Don't** leave important things unsaid. Gaps become random variation between runs.

## 6. Problems & fixes

| Problem | Fix |
| --- | --- |
| Shot comes out wider than wanted | State the subject and framing before the environment ("close-up of…"). |
| Results vary too much | Specify what matters: positions, light, colours. |
| Odd art style ignored | Attach a style reference image. |
| Very wide or tall frame looks empty | Say what fills the width or height. |
| Composition changes at a different resolution | Draft and finish at the same resolution, or lock the layout with a reference. |

## 7. Example prompts

**FLUX 3 · PRODUCT PHOTO · 4:5, 2K**

```text
Editorial product photo of a matte black ceramic pour-over coffee set on a pale oak counter, morning window light from the left casting long soft shadows, 50mm lens at f/2.8, shallow depth of field. Muted palette of warm greys and cream; the kettle body is #1C1C1C. A small white sans-serif label on the carafe reads "NORTH".
```

**FLUX 3 · EDIT WITH TWO REFERENCES**

```text
Put the jacket from image 2 on the woman in image 1. Keep her face, hairstyle, pose, background and lighting unchanged; match the jacket's fabric folds to her posture.
```

**FLUX.2 KLEIN · FAST DRAFT**

```text
A lone lighthouse keeper climbs the spiral iron stairs of an old stone tower, a brass lantern in one hand throwing warm, hard light upward across the curved whitewashed walls while cold blue dusk seeps through a narrow window behind him. Style: cinematic film still, 35mm. Mood: quiet, solitary.
```

## 8. FLUX 3 Max video

FLUX 3 Max makes video from text or a start image, at 720p (7 credits/sec) or 1080p (12 credits/sec). It's very fast: about 12 s to render a 10 s clip. Audio is generated with the picture.

```text
[Camera + speed] shot of [subject] [main action, as ordered beats] in [environment]. [Secondary motion]. [Light change]. Sound: [3–4 specific sounds].
```

- Write it **like directing a scene**: concrete nouns and verbs the camera can see. Start short and add only what matters, because overstuffed prompts make motion less coherent.
- **One camera move per shot** (push-in, drift, locked-off, tracking, handheld).
- **Stillness:** use positive phrases such as "Nothing else moves." or "The camera holds." instead of negatives.
- **Multi-shot:** write "SHOT ONE: … HARD CUT. SHOT TWO: …", or use timecodes like "Shot 1 [0.0s–2.5s]". Repeat the subject description word for word in each shot. Max sometimes cuts on its own, so write "one unbroken shot" if you want a single take.
- **Image-to-video:** the image sets the look. Describe only the motion, and point at things in the image with "the" ("the lantern").
- **Dialogue:**
  - Quote the exact words and name a visible speaker.
  - For a voice from off-screen, write "voiceover" plus "no on-screen text or subtitles". Otherwise the line may appear as on-screen text.
  - Keep lines short for the clip length.
- **Sound:** name the sound sources rather than asking for "silence", which can produce static. For aerial shots, add "horizon stays level".

**FLUX 3 MAX · TEXT-TO-VIDEO**

```text
Low tracking shot of a vintage motorcycle racing along a desert highway at golden hour, heat shimmer on the asphalt, dust trailing behind. The rider leans into a long curve; a hawk lifts off a fence post. One unbroken shot, horizon stays level. Sound: engine roar rising, tyres hissing on hot road, wind buffeting, distant hawk cry.
```

**FLUX 3 MAX · IMAGE-TO-VIDEO (IMAGE: STEAMING RAMEN BOWL ON A COUNTER)**

```text
Slow push-in. Chopsticks lower into the frame and lift a tangle of noodles; steam curls upward like smoke from a chimney; the broth ripples. Nothing else moves. Sound: clink of chopsticks on ceramic, quiet kitchen hum, broth bubbling.
```

## Sources

- [BFL – Prompting summary](https://docs.bfl.ai/guides/prompting_summary)
- [BFL – FLUX.2 prompting guide](https://docs.bfl.ai/guides/prompting_guide_flux2)
- [BFL – Editing](https://docs.bfl.ai/guides/prompting_editing_overview) (official)
- [BFL – Video prompting](https://docs.bfl.ai/guides/prompting_video_overview)
- [BFL – Video audio](https://docs.bfl.ai/guides/prompting_video_audio)
- [fal – FLUX 3 Max guide](https://fal.ai/learn/tools/flux-3-max-prompting-guide)
- [Runware – FLUX 3.1 prompting](https://runware.ai/docs/models/bfl-flux-3-1-image/guides/prompting) (third party)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy)
