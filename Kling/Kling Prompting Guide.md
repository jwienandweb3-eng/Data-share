# Kling Prompting Guide

**KUAISHOU · VIDEO GENERATION IN BEEBLE**

*Covers Kling 4.0, Kling 3 Omni and Kling 3 · Researched 9 Dec 2026*

> **The short version:** write it like scene direction, not a list of objects. Set the scene and sound first, then the characters, then the action beats in order. Name every speaker the same way every time. Give every reference one job.

## 1. Prompt structure

The Kling 4.0 formula:

```text
[Purpose: ad / UGC / narrative] → [Subject] + [Action] + [Setting] + [Camera] + [Lighting] + [Pacing] + [Sound]
```

- **Do** decide the **purpose** first, e.g. a 15-second product ad versus a moody short film. It sets the pacing.
- **Do** open with the setting, ambience and sound, then introduce the characters, then the action beats in sequence.
- **Do** describe each character **identically in every shot**.
- **Do** use linking words to control rhythm: "Immediately,", "After a pause,", "Then…".
- **Length:** one short paragraph per shot. Longer clips need prompts that describe how things progress over time. Kling 4.0 accepts very long prompts, up to 8,000 tokens.

## 2. Camera

- **Understood terms:** push-in, slow dolly push-in, pan, tilt, tracking shot, following, low-angle reveal, whip pan, rear tracking, lateral tracking, POV, macro close-up, profile shot, shot-reverse-shot.
- **Shot sizes:** extreme close-up, medium close-up, full body, establishing wide. Composition: centred, rule of thirds.
- **Describe the camera relative to the subject over time:** "the camera tracks her as she walks; holds when she pauses".

## 3. Multi-shot

| Model | How it works |
| --- | --- |
| Kling 3 / 3 Omni | Up to **6 shots** in one generation of up to 15 s. Either let the prompt drive it, or set duration, shot size and camera move per shot. |
| Kling 4.0 | 3–30 s, up to 10 keyframes. Write cuts in prose: "Transition to…", "The scene abruptly shifts to…". |

```text
Master prompt: [world, light, mood]
Shot 1 (4s): [framing], [subject], [action], [camera]
Shot 2 (3s): [framing], [subject], [action], [camera], [dialogue]
Shot 3 (3s): …
```

## 4. Image-to-video & references

- **Image-to-video:** the image fixes identity, layout and text. Describe only **how the scene evolves**: subtle movement, camera, changes in the environment. An optional end frame is supported.
- **Omni / Elements:** refer to elements as **@Element1**, each built from a front image plus 1–3 references, and optionally a video or voice.
- **Kling 4.0** takes up to 15 references: 10 images, 5 videos (30 s or less in total), 7 subjects, plus voice.
- **Give every reference one job:** "Video 1 = motion and timing, Image 1 = identity, Image 2 = product/logo". Mixed jobs cause confusion.

## 5. Audio & dialogue (native on 3 and 4.0)

```text
[action that comes before the line]. [Character name, voice description]: "Line." Immediately, [Other character, voice description]: "Reply."
```

- **Label speakers consistently** and put the voice tone in the tag: `[Detective, controlled serious voice]`. Never use pronouns or generic tags like "[Man]".
- Put the **action before the line**, and add ambient sound in plain text ("rain tapping on the roof").
- Kling 3 supports Chinese, English, Japanese, Korean and Spanish. 4.0 adds stereo sound and better lip-sync.

## 6. Settings & credits in Beeble

| Model | Credits per second | Use for |
| --- | --- | --- |
| Kling 4.0 | 720p 7 · 1080p 10 (video edit/reference: 4 / 6) | Long clips up to 30 s, best lip-sync, many references |
| Kling 3 Omni | 720p 4 · 1080p 5 · 4K 15 (video edit: 5 / 6) | Multi-element references, multi-shot |
| Kling 3 | 720p 4 · 1080p 6 · 4K 15 | Solid multi-shot at a lower price |

**Iterate with 5-second clips at 720p**, then render the final length and resolution. If you don't need sound, turn audio off where the option exists.

## 7. What NOT to do

- **Don't** list objects ("man, room, lamp, cigarette"). Write scene direction.
- **Don't** describe motion vaguely. Unclear subject or camera motion causes artifacts.
- **Don't** give one reference several jobs.

## 8. Common problems & fixes

| Problem | Fix |
| --- | --- |
| Two speakers' voices merge | Add a switching cue ("Immediately,") between lines. |
| The wrong person acts or speaks | Tie every line and action to a named character tag. |
| Generic voice | Use descriptive voice labels instead of "[Man]". |
| Product or logo warps | Add "the product shape and label stay unchanged; motion must not warp them". |
| Identity drifts between shots | Use references and repeat the exact same character description in every shot. |

## 9. Example prompts

**TEXT-TO-VIDEO · KLING 3 MULTI-SHOT WITH DIALOGUE (~10 S)**

```text
Master prompt: A cramped 1970s police interrogation room, one buzzing fluorescent tube, cigarette haze, cold green-grey tones.
Shot 1 (4s): Wide establishing shot, static. A grey-haired detective in a rumpled tweed jacket sits across from a young man in a leather jacket. The tube buzzes.
Shot 2 (3s): Medium close-up, slow push-in on the detective. He slides a photo across the table. [Detective, low controlled voice]: "Tell me about the night of the ninth."
Shot 3 (3s): Reverse shot, close-up on the suspect. Immediately, [Suspect, defensive shaky voice]: "I already told you everything." He looks away.
```

**IMAGE-TO-VIDEO · PRODUCT IMAGE AS START FRAME**

```text
The perfume bottle stays fixed at centre as morning light slowly sweeps across the glass, casting moving caustics on the marble. Fine mist drifts behind it. Slow 30-degree orbit to the right, ending on the label. Soft ambient room tone, a single glass chime at the end. The bottle shape and label text remain unchanged.
```

**KLING 4.0 · 15 S AD WITH REFERENCES**

```text
A 15-second energetic sneaker ad. @Image 1 is the runner (identity), @Image 2 is the shoe (product, keep the logo exact), @Video 1 sets the motion and timing. Dawn on an empty city bridge, low golden sun. The runner laces up in close-up, then sprints; the camera whip pans to a rear tracking shot, then a low-angle slow-motion stride as the shoe hits a puddle. Punchy electronic beat, footsteps and splash. The shoe shape and logo stay unchanged.
```

## Sources

- [Kling – Prompt guide](https://kling.ai/blog/kling-ai-prompt-guide)
- [Kling 3 multi-shot guide](https://kling.ai/blog/kling-video-3-multi-shot-guide)
- [Kling 3 Omni reference workflows](https://kling.ai/blog/kling-video-3-omni-reference-workflows-multi-element)
- [Kling 4.0](https://kling.ai/blog/kling-4-ai-video-model)
- [fal.ai – Kling 3.0 prompting guide](https://blog.fal.ai/kling-3-0-prompting-guide)
- [fal.ai – Kling 4 prompting guide](https://fal.ai/learn/devs/kling-4-prompting-guide)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy) (credit costs)
