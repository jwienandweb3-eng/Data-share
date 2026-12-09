# MiniMax Prompting Guide

**MINIMAX · VIDEO GENERATION IN BEEBLE**

*Covers MiniMax H3 and H3 Max (Hailuo 3.0) · Researched 9 Dec 2026*

> **The short version:** MiniMax H3 was trained on a **structured prompt template** with separate fields for the picture, the sound and the music. Following it is the most reliable way to get what you want first time. Describe only what can be seen or heard, write camera moves in prose, and never use ban lists.

## 1. The H3 prompt template

```text
integrated_multimodal_description: [Shot 1] <style> + <opening composition>. <action>. <camera move>. (S1) says: <d>[English] Line.</d>
[Shot 2] At 00:04.000, the camera cuts to …
overall_soundscape: 1–4 sentences of ambience, sound effects, non-verbal sounds (N/A only for true silence)
non_diegetic_music: 1–3 sentences of instruments, tempo, dynamics, or N/A
```

- **Open Shot 1 with the style** (e.g. "Cinematic live-action", "2D anime") and the opening composition.
- **Describe only visible or audible events.** No intentions, backstory or mood labels.
- For music, describe **instruments, tempo and dynamics**, not mood words ("sad music" works less well than "sparse low cello, slow tempo, quiet").
- **In Beeble:** this template comes from MiniMax's official guide for the open model. Plain cinematic prose also works in Beeble's prompt box, but the field structure gives the most control, especially for dialogue and sound.

## 2. Timing & cuts

- Shot 1 has **no timestamp**. Each later shot starts with **"At mm:ss.sss, the camera cuts to …"**, e.g. "At 00:03.500, the camera cuts to a close-up of…".
- Cut times must increase strictly and stay inside the clip length. Don't use ranges like [5s–8s].
- If only the distance or angle changes, **don't cut**: keep one shot and move the camera.

## 3. Camera (write it in the sentence)

**Moves:** zoom in/out, push in/pull out, pan, truck, tilt, pedestal, arc shot, tracking shot, static shot, POV, roll, shake.

**Modifiers:** "with small/large amplitude" and "at slow/fast speed".

```text
The camera pushes in with small amplitude at slow speed toward her face.
```

> Don't stack camera labels at the end of a sentence. The older Hailuo 2.3 used bracket commands like [Push in]; H3 wants prose.

## 4. Dialogue & voices

- Speakers are **(S1)**, **(S2)**, or **(S1,S2)** when they speak together. Describe each voice the first time it appears: age, gender, pitch, timbre, accent.
- Dialogue goes inside **&lt;d&gt;[Language] words.&lt;/d&gt;**, word for word and untranslated.
- For an off-screen voiceover, say that the visible person's lips stay closed.
- `<cutoff>` marks a line cut off at the end of the clip, and `<scenetrans>` marks dialogue that carries across a cut.
- **Avoid** ellipses (…), repeated punctuation and emoji in lines, because they muddy the speech. End each line with one punctuation mark.

## 5. Image-to-video, first/last frame & references

| Mode | How to prompt |
| --- | --- |
| **Image-to-video** | Start with this line, then a blank line, then the fields: `For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.` Then describe only motion and change beyond the image. |
| **First + last frame** | Describe the **motion between** the two frames, not two still images. |
| **Reference** | Label inputs `<Picture N>`, `<Subject N>`, `<Audio N>`. To borrow only a voice's timbre, mark the audio as a "reference" and write new lines in &lt;d&gt;. |

## 6. Settings & credits in Beeble

| Model | Credits per second |
| --- | --- |
| MiniMax H3 Max | 480p 2 · 768p 3 · 1080p 6 |
| MiniMax H3 | 480p 2 · 768p 2 · 1440p (2K) 5 · 4K 6 |

- MiniMax is **cheap to test**: 2 credits/sec at 480p on both models.
- **Once a take works, upscale it rather than re-rendering at a new size.** Changing the canvas changes the dialogue timing and alignment.

## 7. What NOT to do

- **Don't** write ban lists ("no cars, no people"). H3 has no negative branch, and listing banned things can *add* them. Describe what you want instead.
- **Don't** use mood words for music. Describe the instruments and tempo.
- **Don't** cut just to change the angle. Move the camera instead.

## 8. Common problems & fixes

| Problem | Fix |
| --- | --- |
| The wrong person speaks | Tie each line to a visible event and speaker ID ("(S1), the nurse, says…"). |
| Muddy or garbled speech | Remove ellipses and repeated punctuation. Use shorter lines. |
| Unwanted content appears | Delete the ban list and describe the scene positively. |
| Too much motion | Use a static shot plus one action, and use the slow / small-amplitude modifiers. |

## 9. Example prompts

**TEXT-TO-VIDEO · H3 TEMPLATE WITH DIALOGUE**

```text
integrated_multimodal_description: [Shot 1] Cinematic live-action. Medium shot of a tired night-shift nurse in teal scrubs leaning on a vending machine in a dim hospital corridor. She presses her forehead to the glass. The camera pushes in with small amplitude at slow speed. A middle-aged woman with a low, hoarse voice (S1) says: <d>[English] Just one more hour.</d> [Shot 2] At 00:03.500, the camera cuts to a close-up of a can dropping into the tray. overall_soundscape: Fluorescent hum, the vending machine's motor whirring, a can clunking into the tray.
non_diegetic_music: N/A
```

**IMAGE-TO-VIDEO · H3 TEMPLATE**

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.
```

```text
integrated_multimodal_description: [Shot 1] The lighthouse keeper slowly turns the brass lamp; the beam sweeps across the fog. The camera trucks left with small amplitude at slow speed. He stays silent.
overall_soundscape: Waves breaking below, wind whistling through the railing, gears creaking. non_diegetic_music: Sparse low cello notes at a slow tempo, quiet throughout.
```

**PLAIN-PROSE VERSION (QUICK TEST)**

```text
Cinematic live-action. A street musician in a long grey coat plays violin under a railway bridge at night, rain dripping from the girders. The camera arcs slowly around him with small amplitude. Echoing violin, rain, a distant train passing. No music other than the violin.
```

## Sources

- [MiniMax – H3 video prompt writing guide (base)](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_base_en.md) (official)
- [MiniMax – H3 video prompt writing guide (references)](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/docs/VIDEO_PROMPT_WRITING_GUIDE_ref_en.md) (official)
- [ComfyUI – MiniMax H3 prompt guide](https://docs.comfy.org/tutorials/video/minimax/minimax-h3-prompt-guide)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy) (credit costs)

> No separate prompting guide was found for H3 Max. It is assumed to follow the same H3 format.
