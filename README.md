# 🎬 cinematic-da

![cinematic-da](./assets/social-preview.jpg)

**A Claude Code skill that builds photorealistic art direction from real film stills — not from a model's imagination.**

Instead of asking an AI to *invent* a cinematic look, `cinematic-da` sources stills from real, actually-filmed movies, cleans them into empty plates, and locks every new generated angle to that reference's lighting, lens and color grade. Consistency comes from cinema, not from the model.

> 🇫🇷 Ce skill est écrit et pensé en français (le langage de travail de son auteur). Cette page l'explique en anglais pour la rendre accessible à plus de monde — le fichier [`SKILL.md`](./SKILL.md) que Claude charge réellement reste en français.

---

## The idea

Generative image/video models are great at rendering a scene, but bad at *deciding* what a scene should look like — left alone, they default to a generic, slightly artificial "AI look."

`cinematic-da` fixes that by treating art direction as **curation, not generation**:

1. Pull 4–5 stills from real films that already have the look you want (via [flim.ai](https://flim.ai)).
2. Clean each still into an empty plate — same lighting, lens, grain, color grade, just without the people/props.
3. Generate every new camera angle *from* that plate, with the reference image attached and an explicit "keep lighting/lens/color-grading" clause in the prompt.
4. Never let the model improvise a style — if a choice is ambiguous, stop and ask.

The result: a whole project (a scroll-driven 3D website, a generated short film, a sequence of hero images) that all reads as **one coherent, real-feeling world**, because it was all pulled from the same optical DNA.

## The pipeline

```mermaid
flowchart TD
    A[Step 0 — Brief\nlist scenes: decor / action / light] --> B[Step 1 — Source references\nreal film stills via flim.ai]
    B --> C[Step 2 — Clean plates\nremove people/props, keep light & lens]
    C --> G1{{"🛑 Gate 1\nbefore/after board → director picks"}}
    G1 --> D[Step 3 — New camera angles\nlocked to the validated plate]
    D --> E["Rule of 3: every angle tested\non 3 different plates"]
    E --> G2{{"🛑 Gate 2\nx3 board → director picks winner"}}
    G2 --> F["Step 4 — optional video extension\nangles become start frames of a shot chain"]
```

Two hard validation gates, always with a human in the loop: nothing gets generated past a gate without the director's pick.

## Why a "director" and not a "prompt"

The skill's golden rule: **the human decides every visual choice.** The agent's job is to prepare candidates, build comparison boards, and wait — never to pick a look on its own initiative. This is what keeps a multi-week, multi-scene project visually coherent instead of drifting scene by scene.

## Requirements

- **Claude Code** with skills enabled.
- A **[flim.ai](https://flim.ai)** account (or an equivalent real-film-still reference source), reachable via **Claude in Chrome** — the skill never asks for or handles your credentials, it just uses your already-logged-in browser session.
- Image-generation MCP access for cleanup/re-angling — the skill defaults to **Nano Banana 2 (2K)** via **Higgsfield**, with **Magnific** or **Seedream 5 Pro** as fallbacks. Any equivalent reference-based image editor works if you adapt the model names.
- Optionally, a video model (**Seedance 2**) if you extend validated angles into a moving camera sequence.

## Install

```bash
git clone https://github.com/dannyfort/cinematic-da.git ~/.claude/skills/cinematic-da
```

Claude Code auto-discovers skills under `~/.claude/skills/<name>/SKILL.md`. Restart Claude Code (or start a new session) and the skill becomes available — it self-triggers when you ask for a photorealistic cinematic DA, film-still references, plate cleanup, a new camera angle from a still, "frozen moment" shots, or photoreal assets for a scroll-world landing page.

## What it produces

```
da/
  brief.md                     ← the validated brief
  <scene>/
    ref-raw/                   ← raw flim.ai stills
    ref-clean/                 ← cleaned plates (the actual "DA")
    angles/                    ← new generated camera angles
    boards/                    ← before/after and x3 comparison boards
```

## Read the full method

The complete step-by-step process, prompts, and hard rules live in [`SKILL.md`](./SKILL.md) (French). A friendlier, example-driven walkthrough is in [`TUTORIAL.md`](./TUTORIAL.md).

## License

[MIT](./LICENSE) — use it, fork it, adapt it to your own reference source and image models.

---

<sub>Built by [Daniel Fortunato](https://github.com/dannyfort) for real production work, then open-sourced.</sub>
