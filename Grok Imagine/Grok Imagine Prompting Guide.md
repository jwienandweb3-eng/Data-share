# Grok Imagine Prompting Guide

**XAI · IMAGE & VIDEO GENERATION IN BEEBLE**

*Covers Grok Imagine image (incl. Imagine Quality), Grok Imagine video and Grok Imagine 1.5 · Researched 9 Dec 2026*

> **The short version:** describe **one photograph or one shot** in plain prose, with the subject first. For images, keep to about 8 hard requirements or fewer, because extra ones get silently dropped. For video, give **one camera move**, describe the action with strong verbs, and finish with a sound line. For image-to-video, **describe only what changes**.

## Part A · Images

1 credit per image for both Grok Imagine and Imagine Quality. Since November 2026, xAI serves "Quality" requests with its main image model, so expect the two to look similar.

### Prompt order (keep it identical across a series)

1. **Subject:** its form, what it sits on, the setting.

2. **Key details:** materials, count, camera angle.

3. **Art direction:** colour fields and two or three named props.

4. **Light:** source, direction, hardness.

5. **Colours:** subject and background stated separately.

6. **Composition:** crop, what the frame cuts off, what stays sharp.

- **Format and length:** prose describing one photo, about 4–6 sentences. Not keywords, not commands.
- Name every key element with its material, form and count. State what makes it different from similar objects, or a plate may turn into a pan.
- Mention each texture **once**. Repeated texture words spread to the wrong surfaces.
- **Text:** spell out every word in reading order, largest line first, and name the treatment and surface ("foil-stamped on a carton face").

### Editing

- Edit only when the subject and layout are already right and one to three details need to change. If the subject is wrong, regenerate instead.
- Lead with the specific changes, then one sentence keeping the subject, angle, crop and props.
- **Don't** open with "keep everything", which gives you almost no change.
- **Don't** paste a whole new prompt, which restages the scene and duplicates props.
- For two changes, do two passes.

### Avoid

- Long lists of things to avoid. They can add exactly those objects.
- Asking for flaws (dust, lens fringing). They get drawn.
- "Underexposed" or "crushed shadows". They darken the subject.
- Instruction phrasing like "make the coat darker" in a new generation. Describe the result instead.

**IMAGE · FOOD STILL**

```text
A cast-iron skillet with a cream enamel outer wall sits on a weathered butcher-block counter in a sunlit farmhouse kitchen. Inside are three fried eggs with glossy yolks, seen from a 45- degree angle above. Two props frame it: a linen towel in sage green and a small bowl of flaky salt. Hard morning sun from the right throws crisp shadows to the left. The skillet is black with a cream exterior; the background is warm off-white. Tight crop that cuts the handle at the right edge, eggs in sharp focus.
```

**IMAGE · EDIT**

```text
Change the linen towel to deep terracotta and replace the salt bowl with a sprig of rosemary. Keep the skillet, eggs, camera angle, crop and lighting exactly as they are.
```

## Part B · Video

| Model | Limits | Beeble credits / sec |
| --- | --- | --- |
| **Grok Imagine 1.5** | Native 1080p for text- and image-to-video. Adding a last frame, keyframes or references drops it to 720p. | 480p 3 · 720p 5 |
| **Grok Imagine (video)** | Up to 720p | 480p 2 · 720p 3 |

Both make 1–15 s clips with audio on by default. Image-to-video uses the image's aspect ratio.

### Prompt structure

```text
[Subject + action + ONE camera move, in the first 20–30 words]. [Mood and detail]. (0–4s) [beat]. (4–8s) [beat, with any "quoted line"]. [Sound effects and ambience]. No music.
```

- **One camera move per clip:** push in, pull back, pan, tilt, orbit, track or crane. Stacked moves make the motion muddy.
- **Timecoded beats** like "(0–4s) … (4–8s) …" are followed more reliably than loose prose. Tie each spoken line to a beat.
- **Dialogue:** keep lines short and in quotes. Lip-sync is better in text-to-video than with a fixed first image.
- **Image-to-video:** describe only the motion and change, and keep it short. The model holds the subject from the image closely.
- There is no negative-prompt field. Put "no music" and similar in the text.
- Bad on-screen text? Leave space in the frame and add titles in your edit.

> xAI publishes no official video prompting guide. The video advice comes from xAI's own examples and from host guides (fal, Scenario).

**VIDEO · TEXT-TO-VIDEO WITH DIALOGUE**

```text
A weathered astronaut sits alone in a dim spaceship galley, turning a dented coffee cup in her hands. Slow push-in from medium to close-up. (0–4s) She stares at the cup. (4–8s) She looks up at the camera and says, "Nobody's answering." Soft hum of life support, faint metallic creaks, no music.
```

**VIDEO · IMAGE-TO-VIDEO (IMAGE: RED SPORTS CAR ON A CLIFF ROAD AT DUSK)**

```text
The car's headlights flick on and it pulls away along the curve; dust lifts from the shoulder. Camera tracks alongside at wheel height. Engine rumble building, tyres on gravel, wind. No music.
```

## Problems & fixes

| Problem | Fix |
| --- | --- |
| Image: right background, wrong subject | Put the subject first and describe its form and material precisely. |
| Image: requirements ignored | Cut to 8 or fewer hard requirements. |
| Image: duplicated props after an edit | Write a short change list, not a full new prompt. |
| Video: muddy motion | Use one camera move and one main action. |
| Video: image-to-video drifts from the image | Describe the change only. |
| Video: weak lip-sync | Use text-to-video for dialogue shots. |

## Sources

- [xAI – Image prompting guide](https://docs.x.ai/docs/model-capabilities/images/prompting-guide)
- [xAI – Video generation](https://docs.x.ai/docs/model-capabilities/video/generation)
- [xAI – Grok Imagine Video 1.5](https://x.ai/news/grok-imagine-video-1-5) (official)
- [fal – Grok Imagine](https://fal.ai/learn/tools/how-to-use-grok-imagine)
- [Scenario – Grok Imagine Video](https://help.scenario.com/articles/5410526625-grok-imagine-video-a-guide-to-ai-motion-creation) (third party)
- [Beeble – Credit policy](https://docs.beeble.ai/help/credit-policy)
