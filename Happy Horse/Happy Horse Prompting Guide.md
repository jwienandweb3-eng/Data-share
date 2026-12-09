# Happy Horse Prompting Guide

**ALIBABA · VIDEO GENERATION IN BEEBLE**

*Covers Happy Horse 1.0 · Researched 9 Dec 2026*

> **The short version:** keep prompts **short, about 20 words**, in plain English: subject, action, setting, time of day, then **one camera cue at the end**. Longer prompts make faces, hands and walking worse. Use a timecoded shot list for anything with several steps.

*Happy Horse 1.0 is Alibaba's model (released April 2026). Hosts are marking it as legacy, and one host plans to switch it off in Feb 2027, with Wan 3.0 as the suggested replacement. Alibaba's own API docs weren't reachable, so this guide is based on host documentation and testing guides.*

## 1. Modes & limits

- **Modes:** text-to-video; image-to-video (one image as the first or last frame); reference-to-video (1–9 images, not combined with frame images).
- **Length and size:** 3–15 s. 720p or 1080p. 16:9, 9:16, 1:1, about 4:3 or 3:4.
- **Prompt:** up to 2,500 characters. A seed is supported, but there's no negative-prompt field.
- **Beeble credits:** 720p 5 · 1080p 10 per second.

## 2. Prompt structure

```text
[Subject] [action] [setting], [time of day]; [sound]; [one camera cue].
```

- **About 20 words** is the sweet spot. Go to 40–60 words only for shots driven by camera or lighting.
- Subject and action first. **The camera cue at the end carries the most weight.**
- **Plain English prose.** Keyword lists, JSON, weighting syntax and Mandarin prompts did worse in testing.
- For a detailed single shot, short labelled sections (Subject, Action, Setting, Camera, Lighting, Mood) work. Leave out any section you have nothing concrete for.
- **Camera:** plain terms such as tracking, Steadicam, slow dolly-in, orbit, aerial, wide establishing, macro close-up. Use 2–3 cues at most.
- Describe a look by its technique ("handheld, grainy 16mm, warm practical lights"). Director names alone barely register.

## 3. Several actions: use a shot list

In plain prose, separate actions merge into one motion. Write timecoded beats instead:

```text
Shot 1 (wide, 0–3s): …
Shot 2 (mid tracking, 3–6s): …
Shot 3 (close-up, 6–8s): …
```

## 4. Image-to-video & references

- Image-to-video: describe **the motion**, not what the image already shows. Watch for small drift in eye details.
- Reference-to-video: use clean images with one subject each, and say what each one is for.

## 5. Audio & dialogue

- Sound is generated with the picture. Add explicit sound cues ("crunching footsteps, distant temple bell").
- **Dialogue: test first.** Sources disagree on whether it lip-syncs a script. If you need it, keep lines short, in quotes, and name the speaker.

## 6. Problems & fixes

| Problem | Fix |
| --- | --- |
| Faces or hands degrade | Shorten the prompt to about 20 words. |
| Several actions blend together | Use a timecoded shot list. |
| "1000fps" doesn't freeze the action | Write a normal "slow-motion shot". |
| Clothing changes in fast motion | Keep wardrobe detail for static or slow shots. |
| Garbled on-screen text | Keep on-screen text to 2–3 words. |
| Still failing after several tries | Cut back to about 20 words and rebuild. |

- **Don't** use hype words ("stunning", "masterpiece") or pile up synonyms.
- Add a negative only for a real, specific risk ("no people in frame").

## 7. Example prompts

**TEXT-TO-VIDEO · ~30 WORDS**

```text
A lone surfer paddles out through glassy turquoise swells at sunrise, spray catching gold light, gulls overhead; sound of rolling surf and wind; slow aerial drone pull-back revealing the empty bay.
```

**IMAGE-TO-VIDEO (IMAGE: GIRL HOLDING A PAPER LANTERN IN A SNOWY ALLEY)**

```text
The girl lifts the lantern and steps forward as snowflakes swirl around its glow; her breath fogs in the cold; crunching footsteps, distant temple bell; slow dolly-in to medium close-up.
```

**SHOT LIST · 8 S**

```text
A chef in a busy restaurant kitchen at night.
Shot 1 (wide, 0–3s): she slides a pan across the flaming burner.
Shot 2 (mid tracking, 3–6s): she plates the dish and wipes the rim.
Shot 3 (close-up, 6–8s): the finished plate under warm pass lights; sizzling, ticket printer, clatter of plates.
```

## Sources

- [Runware – Happy Horse 1.0](https://runware.ai/docs/models/alibaba-happyhorse-1-0)
- [fal – Prompting Happy Horse](https://fal.ai/learn/tools/prompting-happy-horse)
- [fal – Happy Horse review](https://fal.ai/learn/tools/happyhorse-1-0-review)
- [Arcads – Happy Horse prompting guide](https://intercom.help/arcads/en/articles/14782448-happy-horse-prompting-guide)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy)
