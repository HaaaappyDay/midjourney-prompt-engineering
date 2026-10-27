---
name: midjourney-prompt-engineering
description: >-
  Write, refine, or rewrite Midjourney prompts from official Midjourney docs.
  Use when the user wants a new MJ prompt, parameter help (--ar, --s, --c, --no,
  --sref, --raw), subject/medium/lighting/composition drafting, aesthetic or
  colossal scenes, Chinese classical looks, or a paste-ready Imagine/Discord prompt.
license: MIT
metadata:
  version: "1.1.0"
  calibrated: "2026-10-27"
  official_default_model_at_calibration: "V8.2"
---

# Midjourney Prompt Engineering

Executable recipe grounded in [Midjourney official documentation](https://docs.midjourney.com/hc/en-us/categories/32013335627533-Documentation).

**Rules of authority**

- Prefer live official docs over this skill when they disagree.
- Do not treat community rumors, outdated “always `--v 5/6`”, or long instructional prose as norms.
- Model default at last calibration: see frontmatter `metadata` (was V8.2). Before locking `--v`, skim [Version](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version) if the task is version-sensitive.

Load reference files **only when needed** (keeps context small):

| Need | Read |
|------|------|
| Parameter ranges / formatting edge cases | [references/parameters.md](references/parameters.md) |
| Image Prompt / `--sref` | [references/image-and-style.md](references/image-and-style.md) |
| Aspect presets | [references/aspect-and-presets.md](references/aspect-and-presets.md) |
| Lexicons (colossal / Chinese classical / aesthetic) | [references/lexicons.md](references/lexicons.md) |
| User feedback → rewrite moves | [references/revision-playbook.md](references/revision-playbook.md) |
| Official source links | [references/sources.md](references/sources.md) |
| How to maintain this skill | [references/maintenance.md](references/maintenance.md) |
| Input → output samples | [examples/](examples/) |

## When to use

- Write new Midjourney prompts, refine existing ones, or batch by use case
- Explain or choose parameters such as `--ar`, `--s`, `--c`, `--no`, `--sref`, `--raw`
- Turn a brief (any language) into a paste-ready English prompt for Imagine or Discord

**Non-goals:** other models’ native syntax (Flux, DALL·E, etc.); guaranteeing likeness of real people; copying copyrighted artist styles on request.

## Output rules

1. **Prompt body in English.** Explanations to the user in their language.
2. Deliver: **one copy-pasteable full prompt** + optional one-line parameter note + 1–2 variants when useful.
3. Fixed order: `[optional image URL(s)] + text description + parameters`.
4. **Short and precise.** Official guidance favors short phrases over long instruction lists.
5. Never put words like `camera`, `camcorder`, `photographer`, `handheld shot` in the text unless the user wants a camera **as a subject**—those words often materialize gear in-frame. Prefer `ultra wide view`, `aerial view`, `establishing shot` without “camera”.

### Official bad → good

- Bad: `Show me a picture of lots of blooming California poppies, make them bright, vibrant orange, and draw them in an illustrated style with colored pencils`
- Good: `Colored pencil illustration of bright orange California poppies`

## Prompt-writing workflow

### 1. Gather intent (at most 1–3 critical questions)

Use this checklist mentally; **do not fill every cell** unless the user cares:

| Dimension | Examples |
|-----------|----------|
| Subject | person, animal, character, place, object |
| Medium | photo, painting, illustration, sculpture, doodle |
| Environment | indoors, outdoors, city, underwater |
| Lighting | soft, neon, overcast, studio lights |
| Color | vibrant, muted, pastel, monochrome |
| Mood | calm, energetic, gloomy, playful |
| Composition | portrait, closeup, birds-eye, wide shot |
| Use / aspect | avatar 1:1, vertical 9:16, landscape 16:9, print 2:3 |

Defaults when unspecified: leave Midjourney’s style room (fewer details → more variety, less control). Typical delivery defaults: photography → `--raw` + lower `--s`; aesthetic / classical → higher `--s`, often no `--raw`.

### 2. Build the text

- Specific synonyms (`enormous`, not just `big`); specific counts (`three cats`).
- Describe what you want in the body; exclusions go in `--no`.
- With Style Reference: describe content; never “copy this style.”
- For scale, add **anchors** (tiny people, ships, jets, skyscrapers)—see lexicons.
- For Chinese classical vs Japanese looks, use the Chinese lexicon and `--no kimono, torii` when needed.

### 3. Attach parameters

1. After the text  
2. One space before `--`  
3. No punctuation inside parameters  
4. No prompt text after parameters  

Correct: `vibrant California poppies --ar 2:3`

Common starters: `--ar` + optional `--v` (current official) + `--raw`/`--s` as needed + `--no camera, camcorder, photographer, text, watermark` when photoreal scenes keep growing gear/UI.

Full table → [references/parameters.md](references/parameters.md).

### 4. Deliver

```text
colored pencil illustration of three bright orange California poppies, soft daylight --ar 2:3 --v 8.2
```

If the user iterates, apply [references/revision-playbook.md](references/revision-playbook.md) instead of restarting from scratch.

## Quick refine checklist

1. Strip imperatives into noun-phrase scene description.  
2. Move “without / no / don’t” into `--no`.  
3. Check parameter placement and spacing.  
4. More literal → lower `--s` or `--raw`; more adventurous → higher `--s` or light `--c`.  
5. Locked A/B → same `--seed`.

## Maintenance (summary)

Bump `metadata.version` on behavior changes; update `metadata.calibrated` when re-checking official Version/Parameter pages; keep long tables in `references/`. Details: [references/maintenance.md](references/maintenance.md).
