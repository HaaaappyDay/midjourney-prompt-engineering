---
name: midjourney-prompt-engineering
description: >-
  Write, refine, or rewrite Midjourney prompts from official Midjourney docs.
  Use when the user wants a new MJ prompt, parameter help (--ar, --s, --c, --no,
  --sref, --raw), subject/medium/lighting/composition drafting, aesthetic or
  colossal scenes, Chinese classical looks, or a paste-ready Imagine/Discord prompt.
license: MIT
metadata:
  version: "1.3.0"
  calibrated: "2026-12-10"
  official_default_model_at_calibration: "V9"
---

# Midjourney Prompt Engineering

Executable recipe grounded in [Midjourney official documentation](https://docs.midjourney.com/hc/en-us/categories/32013335627533-Documentation).

**Rules of authority**

- Prefer live official docs over this skill when they disagree.
- Do not treat community rumors, outdated “always `--v 5/6`”, or long instructional prose as norms.
- Omit `--v` in general prompts so the user’s model setting applies. Keep an explicitly requested version. When a feature requires a particular model, check the [official compatibility chart](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version) and specify the version in the prompt.

Load reference files **only when needed** (keeps context small):

| Need | Read |
|------|------|
| Parameter ranges / formatting edge cases | [references/parameters.md](references/parameters.md) |
| Image Prompts, Style References, or editing an existing image | [references/image-and-style.md](references/image-and-style.md) |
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

1. Write the prompt in English and explain it in the user’s language. Preserve any wording the user wants visible in the image in its original language and enclose it in double quotes.
2. Deliver: **one copy-pasteable full prompt** + optional one-line parameter note + 1–2 variants when useful.
3. Fixed order: `[optional image URL(s)] + text description + parameters`.
4. Match the user's preferred level of detail. V9 supports prompts up to four times as long as V8.2, so retain requested details such as subject positions, layout, and exact lettering in complex briefs.
5. Never put words like `camera`, `camcorder`, `photographer`, `handheld shot` in the text unless the user wants a camera **as a subject**—those words often materialize gear in-frame. Prefer `ultra wide view`, `aerial view`, `establishing shot` without “camera”.

### Official bad → good

- Bad: `Show me a picture of lots of blooming California poppies, make them bright, vibrant orange, and draw them in an illustrated style with colored pencils`
- Good: `Colored pencil illustration of bright orange California poppies`

## Prompt-writing workflow

### 1. Gather intent (at most 1–3 critical questions)

When drafting a prompt and the user has left the level of detail open, deliver a usable first prompt and ask in their language whether they want to develop the scene further. For example, “想把这个雨夜书店的画面写得更细一些吗？” Honor an explicit preference for a concise, detailed, or prompt-only answer immediately.

If they want more detail, offer a few relevant dimensions from the table and give concrete choices for this scene. For the bookshop, one choice might be the viewpoint (from across the street or from inside looking out), another the light (warm window reflections or the cool glow of a streetlamp). Invite them to pick a direction, suggest their own, or leave the choice to you. Once they choose, write the full English prompt with those details and carry forward their original requirements. If they already named a direction or delegated the choice, go straight to the rewrite.

Use these dimensions selectively:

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
- For a new image, describe the scene and put explicit exclusions in `--no`. For an edit to an existing image, write the change as a direct instruction. See [image editing](references/image-and-style.md#editing-an-existing-image).
- With Style Reference: describe content; never “copy this style.”
- For scale, add **anchors** (tiny people, ships, jets, skyscrapers)—see lexicons.
- For Chinese classical vs Japanese looks, use the Chinese lexicon and `--no kimono, torii` when needed.

### 3. Attach parameters

1. After the text  
2. One space before `--`  
3. No punctuation inside parameters  
4. No prompt text after parameters  

Correct: `vibrant California poppies --ar 2:3`

Common starters: `--ar` + `--raw`/`--s` as needed + `--no camera, camcorder, photographer, text, watermark` when photoreal scenes keep growing gear/UI.

Full table → [references/parameters.md](references/parameters.md).

### 4. Deliver

```text
colored pencil illustration of three bright orange California poppies, soft daylight --ar 2:3
```

If the user iterates, apply [references/revision-playbook.md](references/revision-playbook.md) instead of restarting from scratch.

## Quick refine checklist

1. For a new image, describe the intended result. For an existing image, preserve the requested change.
2. Check exclusions against required subjects and visible text.
3. Check parameter placement and spacing.  
4. More literal → lower `--s` or `--raw`; more adventurous → higher `--s` or light `--c`.  
5. Locked A/B → same `--seed`.

## Maintenance (summary)

Bump `metadata.version` on behavior changes; update `metadata.calibrated` when re-checking official Version/Parameter pages; keep long tables in `references/`. Details: [references/maintenance.md](references/maintenance.md).
