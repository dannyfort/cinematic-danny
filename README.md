# 🎬 cinematic-danny

![cinematic-danny](./assets/social-preview.jpg)

**A Claude Code skill for AI images and video that look shot, not generated: the look comes from real film stills, the direction comes from the director.**

`cinematic-danny` (formerly `cinematic-da`) is a director's method in two halves. First, the art direction: stills from real, actually-filmed movies, sourced on [FILMGRAB](https://film-grab.com), cleaned into empty plates, then turned into new camera angles locked to that reference's lighting, lens and color grade. Second, the directing: the video model gets a small, sober kit of references (character and product sheets on white, empty set plates) and **everything else goes into the prompt**. Consistency comes from cinema and from the director, never from the model's imagination.

> 🇫🇷 This skill is written in French, its author's working language. This page explains it in English; the [`SKILL.md`](./SKILL.md) file Claude actually loads, and its references, stay in French.

---

## The idea

Generative image and video models are great at rendering a scene, but bad at *deciding* what it should look like. Left alone, they default to a generic, slightly artificial "AI look". And a video model copies everything it is given, flaws included: feed it a busy, composed still and it freezes every scale and material error into the whole shot.

So `cinematic-danny` treats art direction as **curation, not generation**, and directing as **writing, not image-stacking**:

1. Pull 4–5 stills per scene from real films that already have the look you want, on [film-grab.com](https://film-grab.com) (free, no account).
2. Clean each still into an empty plate: same lighting, lens, grain and color grade, without the people and props.
3. Generate every new camera angle *from* that plate, with the plate attached and an explicit "keep lighting / lens / color-grading" clause in the prompt. Every angle is tested on 3 different plates.
4. For video, give the model only sober references (one sheet per character, one plate per sequence, products on white) and write the rest: shots, cuts, gestures, camera, sound, continuity.
5. Never let the model improvise a style. If a choice is ambiguous, stop and ask the director.

## The pipeline

```mermaid
flowchart TD
    A[Brief\nscenes, decor, light, client cues] --> B[Source references\nreal film stills on film-grab.com]
    B --> C[Clean plates\nremove people and props, keep light and lens]
    C --> G1{{"🛑 Gate 1\nbefore/after board → director picks"}}
    G1 --> D[New camera angles\nlocked to the validated plate]
    D --> E["Rule of 3: every angle tested\non 3 different plates"]
    E --> G2{{"🛑 Gate 2\nx3 board → director picks winner"}}
    G2 --> K["Video kit\ncharacter and product sheets on white, set plates"]
    K --> V["Video prompt\none prompt per scene, cuts inside,\nor a burst frame for angles and storyboard"]
```

Two hard validation gates, plus a third rule: **every input is shown to the director before the first paid video take.** Nothing gets generated past a gate without the director's pick (unless the director waives it).

## What's inside

| Part | What it covers |
| :--- | :--- |
| **A. The look** | Brief and client cues, sourcing on film-grab.com, plate cleanup, new angles with the lock clause, real-world proportions in centimeters, framing by the frame's edges, the rule of 3 |
| **B. The directing** | The four objects never to confuse (film still, intention image, kit, storyboard), the sober kit, one prompt per scene, burst frame (many consistent angles from one generation), what to regenerate vs. patch, how to show work, model choices |

References (French):

- [`references/film-grab.md`](./references/film-grab.md): how to find the right films on FILMGRAB, browse galleries, download full-resolution stills.
- [`references/prompt-video.md`](./references/prompt-video.md): the three-reference method, the role and the "don't" of each reference, the anatomy of a prompt that worked, fixes for common failures.
- [`references/burst-frame.md`](./references/burst-frame.md): the burst frame technique (credits to its authors), prompt structure, timings, pitfalls, frame extraction with ffmpeg.
- [`references/planches-multi-angles.md`](./references/planches-multi-angles.md): multi-angle character, outfit and product sheets for Seedance 2.0 and 2.5.

## Why a "director" and not a "prompt"

The skill's golden rule: **the human decides every visual choice.** The agent prepares candidates, builds comparison boards and waits. It never picks a look on its own initiative. This is what keeps a multi-week, multi-scene project visually coherent instead of drifting scene by scene.

## Requirements

- **Claude Code** with skills enabled.
- A browser Claude can drive (the built-in browser or Claude in Chrome) to browse [film-grab.com](https://film-grab.com). No account is needed; the skill never logs in anywhere for you.
- Image-generation MCP access for cleanup and re-angling: **Nano Banana 3** and **GPT Image 2.5 / 2.6** via **Magnific** or **Higgsfield**. Any reference-based image editor works if you adapt the model names.
- Optionally, a video model (**Seedance 2.5**, **Kling**) for the directing half.

## Install

```bash
git clone https://github.com/dannyfort/cinematic-danny.git ~/.claude/skills/cinematic-danny
```

Claude Code discovers skills under `~/.claude/skills/<name>/SKILL.md`. Start a new session and the skill is available. It triggers when you ask for a photorealistic cinematic look, film-still references, plate cleanup, a new camera angle from a still, a video kit or character sheets, a Seedance prompt, a burst frame, or photoreal assets for a scroll-world page.

The skill keeps a private feedback journal (`references/journal-des-regenerations.md`). It is git-ignored on purpose: it holds your clients' words and never gets pushed.

## What it produces

```
da/
  brief.md                     ← the validated brief, client cues, picks
  <scene>/
    ref-raw/                   ← raw film-grab stills
    ref-clean/                 ← cleaned plates (the actual "DA")
    angles/                    ← new generated camera angles
    boards/                    ← before/after and x3 comparison boards
```

## Read the full method

The complete process, prompts and hard rules live in [`SKILL.md`](./SKILL.md) (French). A friendlier, example-driven walkthrough is in [`TUTORIAL.md`](./TUTORIAL.md).

## License

[MIT](./LICENSE). Use it, fork it, adapt it to your own reference source and models. Film stills found on FILMGRAB belong to their films' rights holders: use them as internal look references, never as deliverables.

---

<sub>Built by [Daniel Fortunato](https://github.com/dannyfort) for real production work, then open-sourced.</sub>
