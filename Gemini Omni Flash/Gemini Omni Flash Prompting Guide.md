# Gemini Omni Flash Prompting Guide

**GOOGLE · VIDEO GENERATION IN BEEBLE**

*Covers Gemini Omni Flash 1.2, 1.1 and the original · Text-, image- and reference-to-video · Researched 9 Dec 2026*

> **The short version:** Omni needs **less detail than you think**. State the intent and let its world knowledge fill the gaps. Be specific about **motion and camera**, quote dialogue with a named speaker, and add **"single continuous shot"** if you don't want cuts. Short exclusion sentences ("No music.") go at the end. For editing existing video, see the separate *Gemini Omni Flash Video-to-Video Guide*.

## 1. Modes & limits

- **Text-to-video**; **image-to-video** (first frame, optional last frame); **reference-to-video** (images and short clips); extend.
- **Length:** 3–15 s (default 10). Up to 10 s with an end frame or more than one reference video.
- **Output:** 360p, 720p (default), 1080p or 4K. 1080p and 4K are upscaled. 16:9 or 9:16 only.
- **References:** up to 6 images (up to 3 per character, for 2 characters) and up to 3 video clips of 3 s or less.
- No negative-prompt field and no seed, so run 2–4 takes and keep the best.
- **Beeble credits (1.2):** per second, 360p 1 · 720p 3 · 1080p 5 · 4K 9. Version 1.1 costs slightly more, and the original is 4/sec at 720p.

> Version 1.1 is being redirected to 1.2. No source describes prompting differences between versions, so this advice applies to all three.

## 2. Prompt structure

```text
[Shot framing + camera move] of [subject] [action] in [location]. [Style]. [Lighting]. [Dialogue: Name says, "…"]. [Sound / music]. [Exclusions: No subtitles.]
```

- **2–5 sentences** is typical. Sentences and comma-separated clauses both work.
- Describe a complex action **once**, not frame by frame.
- Be specific about motion. "Make it move" gives weak results.

## 3. Camera & shots

- **Framing:** wide, medium, close-up, over-the-shoulder. **Static:** "static", "locked off". **Moves:** push in, punch in, dolly zoom, tilt, widen.
- **Looks:** "natural smartphone zoom", "film camera", "webcam style".
- Moves can be chained in order: "close-up on the shoes, tilt up to a medium shot, then widen".
- Omni may cut between shots by itself. For one take, write **"single continuous shot, no scene cuts"** together with a camera move.
- **Sequences:** one beat per line, with timecodes like `[0-4s]` back to back, or "cut to". Omni can also follow a storyboard image panel by panel.

## 4. Image-to-video & references

- A **first frame** becomes the literal opening frame. **Reference images** are rebuilt inside the shot and never appear as an exact frame.
- Frames and references are **separate modes**. You can't send both in one request.
- Describe each input by what it shows ("the woman in the portrait"), not with tags.
- Give each reference **one job** and say what to keep from it (face, product label). Don't repeat details the image already shows.
- Keep characters out of style reference images.
- For a stable likeness, use a short reference video where the face turns through a few angles.

## 5. Audio & dialogue

- Sound is generated in sync with the picture. **Write all audio into the prompt**, because audio in reference videos is ignored.
- **Quote every line and name the speaker.** For a voiceover, say the speaker is off-screen and the person on screen doesn't speak.
- Give music a genre and mood ("soft piano, the music swells"), and place ambience behind the action.
- English is fully supported. Other languages vary.

## 6. Problems & fixes

| Problem | Fix |
| --- | --- |
| Unwanted cuts | Add "single continuous shot, no scene cuts". |
| Random camera moves | Add an explicit camera clause. |
| Generic music | Direct each audio layer, or add "No music." |
| Wrong person speaks | Name the speaker, or mark the voice as off-screen. |
| Garbled on-screen text | Quote short strings and say where they appear, or add "No on-screen text." |
| Likeness drifts | Use a turning-head reference video. |
| Different every time | There's no seed. Batch takes and pick the best. |

## 7. Example prompts

**TEXT-TO-VIDEO · DIALOGUE**

```text
Medium tracking shot, handheld, following a young courier in a yellow raincoat as she weaves her bike through a crowded night market in Taipei. Neon signs reflect in puddles; steam rises from food stalls. Single continuous shot, no scene cuts. She glances back and calls out, "Almost there!" Ambient crowd chatter, sizzling woks, bicycle bell; no music. No subtitles.
```

**IMAGE-TO-VIDEO (FIRST FRAME: OLD FISHERMAN ON A DOCK)**

```text
The fisherman slowly lifts his head toward the horizon as wind tugs his collar; gulls cross behind him. Slow push-in from medium to close-up, one continuous shot. He says quietly, "Storm's coming." Waves lapping the pilings, distant gulls, low wind. No music.
```

**REFERENCE-TO-VIDEO (IMAGES: A WOMAN'S PORTRAIT + A RED TRENCH COAT)**

```text
The woman from the portrait, wearing the red trench coat, walks across a rain-soaked Paris bridge at dusk, umbrella in hand. Wide shot, slow push-in. Keep her face and the coat's colour and cut exactly. Soft rain, distant traffic, a lone accordion.
```

**MULTI-SHOT SEQUENCE**

```text
[0-4s] Wide shot: a kettle on an old stove in a sunlit kitchen, steam beginning to rise. [4-7s] Cut to close-up: a hand pours boiling water into a teapot.
[7-10s] Cut to medium shot: an old man sits by the window and takes a first sip, smiling. Kettle whistle, gentle pouring, birdsong outside. No music.
```

## Sources

- [Google – Gemini Omni docs](https://aistudio.google.com/docs/omni)
- [DeepMind – Gemini Omni prompt guide](https://deepmind.google/models/gemini-omni/prompt-guide/) (official)
- [Runware – Omni Flash 1.2 prompting](https://runware.ai/docs/models/google-gemini-omni-flash-1-2/guides/prompting)
- [Runware – Reference-driven video](https://runware.ai/docs/models/google-gemini-omni-flash-1-2/guides/reference-driven-video)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy)
