# Wan Prompting Guide

**ALIBABA · VIDEO GENERATION IN BEEBLE**

*Covers Wan 3.0, 2.7, 2.6 and Happy Wan · Researched 9 Dec 2026*

> **The short version:** Wan needs you to direct the camera and the look. Prompts without camera and style words come out flat and static. Use the formula Entity + Scene + Motion + Aesthetics + Style. In image-to-video, write only the motion and camera move. Put dialogue in quotes.

## 1. Prompt structure

Alibaba's official formulas:

```text
Basic: [Entity] + [Scene] + [Motion]
Advanced: [Entity + description] + [Scene + description] + [Motion] + [Aesthetics: light, shot size, angle, lens, composition, colour tone] + [Stylization]
```

- **Do** always add camera and aesthetic words. This is the biggest difference between a flat Wan clip and a cinematic one.
- **Do** write the entity, scene and motion as sentences. Short keyword fragments are fine for the aesthetics part ("side light, low saturation, high contrast").
- Wan 2.7 accepts long prompts, up to about 5,000 characters, but specific beats long.

## 2. Camera & look vocabulary (official)

| Category | Terms Wan understands |
| --- | --- |
| Moves | camera pushes in, pulls out, moves left/right, tilts up/down, orbiting camera movement, **fixed camera** |
| Angles | low-angle, high-angle, top-down, eye-level, over-the-shoulder, aerial |
| Shot sizes | extreme full shot → full shot → medium → close-up; establishing shot, two-shot |
| Lens | long-focus, ultra-wide fisheye, tilt-shift, time-lapse |
| Light | daylight, firelight, overcast, dusk; soft, hard, side, rim, back, practical light |
| Tone / style | warm, cool, low saturation, high contrast; claymation, 3D cartoon, pixel, felt, stop-motion |

**Keep orbits under 45°.** Bigger arcs distort the space.

## 3. Multi-shot

```text
Overall: [world, light, mood]. Shot 1 [0–3s] [framing + action]. Shot 2 [3–6s] Hard cut, [framing + action]. Shot 3 [6–10s] …
```

- **Wan 2.7 / 3.0** decide on their own whether to cut. To force one continuous take, write **"Generate single shot."**
- Avoid rapid scene changes inside a single-shot clip.

## 4. Image-to-video & references

- **Image-to-video formula: Motion + Camera movement only.** The image already supplies the subject, scene and style. Use "fixed camera" if the camera shouldn't move.
- **Reference-to-video (2.7 / 3.0):** reference identifier + action + scene + lines (optional) + background music (optional).
- Number references per type in upload order, e.g. "the cat in **Image 1** plays in the room in **Image 2**". Wan 2.6 uses `character1`, `character2` instead, up to 3 characters.

## 5. Audio & dialogue

```text
Voice: [Who] says, "[line]" in a [emotion] tone, [speed], [timbre], [accent].
SFX: [source] + [action] + [ambience]
Music: [genre] + [mood]
```

- Example: *A man says, "Keep going." in a calm tone, moderate speed, warm timbre, British English.*
- **Quote lines exactly.** On 2.7 and 3.0, unquoted speech gets invented.
- Write **"No dialogue."** or **"No background music."** to switch them off.

## 6. Settings & credits in Beeble

| Model | Credits per second | Notes |
| --- | --- | --- |
| Wan 3.0 | 480p 2 · 720p 4 · 1080p 7 | Newest, clips up to 30 s, editing and extension |
| Happy Wan | 480p 3 · 720p 5 · 1080p 9 | Wan variant offered in Beeble (no separate guide found) |
| Wan 2.7 | 720p 4 · 1080p 5 (reference: 4) | 2–15 s, reference-to-video |
| Wan 2.6 | 720p 4 · 1080p 5 | 2–15 s, character1/character2 references |

**Wan 3.0 at 480p (2 credits/sec) is one of the cheapest ways to test a prompt** before committing to 1080p.

## 7. What NOT to do (official list)

- **Don't** use real people's names.
- **Don't** ask for exact on-screen text. Add titles in post.
- **Don't** write long choreography or many actions in one clip.
- **Don't** rely on exact word-for-word lip-sync.

## 8. Common problems & fixes

| Problem | Fix |
| --- | --- |
| Static, flat-looking clip | Add a camera move plus light, angle and shot-size words. |
| Space warps during an orbit | Keep the arc under 45°. |
| Unwanted cuts (2.7 / 3.0) | Add "Generate single shot." |
| Characters say random lines | Quote every line, or write "No dialogue." |

## 9. Example prompts

**TEXT-TO-VIDEO · MULTI-SHOT WITH DIALOGUE (2.7 / 3.0)**

```text
Overall: A quiet reunion at a snowy rural train station, dusk, cool blue tones with warm practical light. Shot 1 [0–4s] Wide establishing shot, fixed camera: a woman in a red wool coat waits on a bench, breath fogging. Shot 2 [4–7s] Hard cut, medium close-up, camera slowly pushes in as she looks up. Shot 3 [7–10s] Medium shot, side light: a man steps off the train and they embrace. She says softly, "You came back." Ambient train hiss, distant bell. No background music.
```

**IMAGE-TO-VIDEO · MOTION + CAMERA ONLY**

```text
The fisherman slowly coils wet rope, then lifts his head toward the horizon as wind tugs his coat; gulls cross the frame. Camera pulls out slowly to reveal the boat. Waves lapping, creaking wood, no dialogue.
```

**STYLIZED · SINGLE SHOT**

```text
Claymation style. A small felt fox in a knitted scarf builds a snowman in a cosy village square at night, patting the snow with both paws. Low-angle medium shot, camera slowly orbits 30 degrees to the left. Warm lamplight, soft falling snow, low saturation. Generate single shot. Gentle music box melody, no dialogue.
```

## Sources

- [Alibaba Cloud Model Studio – Video prompt guide](https://www.alibabacloud.com/help/en/model-studio/text-to-video-prompt) (official)
- [Alibaba Cloud – Text-to-video guide](https://www.alibabacloud.com/help/en/model-studio/text-to-video-guide/)
- [Wan 2.6 / 2.5 blog](https://www.alibabacloud.com/blog/602776)
- [Alibaba – Wan 3.0 launch](https://alibabacloud.com/blog/alibaba-unveils-wan3-0-with-twice-as-long-video-outputs-from-a-richer-variety-of-inputs_603439)
- [Magnific – Wan 2.7 docs](https://docs.magnific.com/api-reference/text-to-video/wan-2-7/overview)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy) (credit costs)
