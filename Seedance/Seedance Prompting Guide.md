# Seedance Prompting Guide

**BYTEDANCE · VIDEO GENERATION IN BEEBLE**

*Covers Seedance 2.5, 2.5 Flash, 2.0 Standard, 2.0 Fast and 2.0 Mini · Researched 9 Dec 2026*

> **The short version:** write a short shot brief in full sentences: who, doing what, where, how it's shot, what it sounds like. Use one camera move per shot. Write multi-shot clips as a storyboard ("Shot 1… Cut to…"). Give it enough detail, because Seedance fills gaps with things you didn't ask for.

## 1. Prompt structure

ByteDance's official order:

```text
[Subject] + [Action] + [Scene] + [Lighting / colour] + [Camera] + [Style] + [Image quality] + [Constraints: no subtitles, no logos…]
```

- **Do** write full sentences, like a short shot brief.
- **Do** describe motion precisely: name the body part plus speed and force ("slowly raises her right hand"), and describe the transitions between actions.
- **Do** show emotion through physical cues ("fingers clutching her sleeve") instead of labels ("sad").
- **Length:** about 60–150 words per shot works well. Too short and Seedance 2.5 invents characters, text and effects. Don't paste a whole script either.

## 2. Camera

- **Reliable terms:** wide shot, medium shot, close-up, slow push-in, dolly, pan, tilt, crane, lateral tracking, rack focus, fixed / locked-off shot. 2.5 also handles gimbal tracking, arcs, pull-backs, top-down views and whip pans.
- **One move per shot.** Stacking a push, pan and move together makes the result unstable. This is ByteDance's own advice.
- **Avoid** vague phrases like "epic cinematic camera". Name the actual move.

## 3. Multi-shot & timing

```text
Shot 1: [framing], [subject + action], [camera]. <sound>
Shot 2: Cut to a [framing]. [action + expression]. [camera]. She says {line}
Shot 3: …
```

- Writing **"Cut to"** between shots is followed more reliably than letting the model invent its own shot list.
- **Seedance 2.5** understands timestamp segments ("0–5s: …, 5–10s: …") and **"single continuous take"** for one-take shots. On 2.0, don't force exact timestamps, because timing control is unstable.

## 4. Text-to-video vs image-to-video vs references

| Mode | How to prompt |
| --- | --- |
| **Text-to-video** | The full structure above: describe everything. |
| **Image-to-video** | Describe only **motion and change**. Re-describing what's already in the image makes it restage the scene. Add "keep her face and clothing unchanged". |
| **Reference-to-video** | Refer to assets in upload order: **@Image 1, @Video 1, @Audio 1**. Bind each character: "the woman in the red dress in @Image 1 = Subject 1". Give each subject 2–3 stable traits. |
| **Edit / extend** | "In Video 1, replace X with Y, keeping everything else unchanged." / "Extend Video 1 forward: …". Don't write "reference Video 1" for edits, or it may be treated as a reference task. |

- **Best asset mix:** 4–5 in total, e.g. 1–2 character images, 1 scene, 1 camera-motion video, 1 audio clip. More than 4 reference characters lowers stability.
- Use a **headshot plus a full-body image** per character, not three-view character sheets.
- To borrow a move: "Reference the camera movement in @Video 1 to…". 2.5 accepts up to 30 images, 10 videos and 10 audio clips.

## 5. Audio & dialogue (generated with the video)

| Bracket | Use for | Example |
| --- | --- | --- |
| `( )` | Music | (soft piano) |
| `< >` | Sound effects | &lt;dog barking far off&gt; |
| `{ }` | Dialogue | She says {We leave at dawn.} |
| `[ ]` | Subtitles / on-screen text | [Chapter One] |

- Name the delivery ("she whispers", "he shouts"). Keep lines short and use one language per line.
- Write **"no music"** or **"no voiceover"** when you want silence.

## 6. Settings & credits in Beeble

| Model | Credits per second | Use for |
| --- | --- | --- |
| Seedance 2.5 | 480p 4 · 720p 10 · 1080p 20 · 4K 53 | Finals, long takes up to 30 s, references |
| Seedance 2.5 Flash | 480p 3 · 720p 8 | Faster 2.5 drafts |
| Seedance 2.0 Standard | 480p 3 · 720p 6 · 1080p 13 · 4K 42 | Clips up to 15 s |
| Seedance 2.0 Fast | 480p 2 · 720p 5 | Cheap tests |
| Seedance 2.0 Mini | 480p 2 · 720p 3 | Cheapest tests |

**Test at 5 seconds and 480p/720p on a cheap model first.** When the prompt works, run the final on Seedance 2.5 at full length and resolution. A 10 s clip at 4K on 2.5 costs 530 credits, so you don't want to iterate there.

## 7. What NOT to do

- **Don't** expect a negative-prompt field. Write constraints in the prompt: "no subtitles, no logos, no watermark".
- **Don't** stack several camera moves in one shot.
- **Don't** ask for chaotic, fast action with many people. It's the main cause of morphing.

## 8. Common problems & fixes

| Problem | Fix |
| --- | --- |
| Face changes over the clip | Put a close-up headshot reference first in the list. |
| Unwanted subtitles appear | Add "no subtitles", remove text from input images, prefer landscape. |
| Style drifts toward realistic | State the style explicitly ("2D cel animation", "claymation"). |
| Duplicate characters | Label each character with its reference and add "no duplicate characters". |
| Jump at the join when extending | Trim about 6 frames off the end of the previous clip. |
| Crowd scenes fall apart | Keep to 4 or fewer people. Make the group as an image first, then use image-to-video. |
| Lip-sync drifts | Use shorter lines, and cut to the speaker. |

## 9. Example prompts

**TEXT-TO-VIDEO · TWO SHOTS WITH SOUND**

```text
Shot 1: Wide shot of a rain-soaked night market in Taipei, neon reflections on wet asphalt. A young courier in a yellow raincoat weaves slowly between stalls, pushing a bicycle. Fixed camera. <rain on tarps, sizzling woks>
Shot 2: Cut to a medium close-up. She stops, wipes rain from her eyes and looks up at a flickering sign. Slow push-in. She says quietly {Last delivery.}
Natural colours, soft neon lighting, 35mm film look, rich detail. No subtitles, no logos, no watermark.
```

**IMAGE-TO-VIDEO · @IMAGE 1 IS A CERAMICIST AT A WHEEL**

```text
The woman in @Image 1 slowly presses her thumbs into the spinning clay; the rim rises and wobbles, then steadies. Dust drifts through the window light. Slow push-in toward her hands, single continuous take. <wheel hum> (faint radio jazz). Keep her face and clothing unchanged. No subtitles.
```

**REFERENCE-TO-VIDEO · CHARACTER + BORROWED CAMERA MOVE**

```text
The man in @Image 1 (grey beard, navy peacoat) walks along a foggy harbour pier at dawn, hands in pockets, then stops at the edge and looks out to sea. Reference the camera movement in @Video 1. Cool blue tones, soft diffused light. <gulls, lapping water> No music, no subtitles.
```

## Sources

- [BytePlus – Seedance 2.0 prompt guide](https://docs.byteplus.com/docs/en/modelark/seedance-2-0-prompt-guide.md) (official)
- [ByteDance Seed – Introducing Seedance 2.5](https://seed.bytedance.com/en/blog/one-take-creation-flexible-referencing-introducing-seedance-2-5)
- [fal.ai – Seedance 2.0 prompting guide](https://fal.ai/learn/tools/seedance-2-0-prompting-guide)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy) (credit costs)

> No official Seedance 2.5 prompt guide was found. The 2.5 details come from ByteDance's launch blog and press coverage. The @Image tag syntax may look slightly different in Beeble's prompt box.
