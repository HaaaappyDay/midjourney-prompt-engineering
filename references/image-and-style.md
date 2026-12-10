# Image Prompt and Style Reference

## Image Prompt

- Discord: image URL(s) at the **start**; extensions `.png` `.gif` `.webp` `.jpg` `.jpeg`.
- One image requires text; multiple images may omit text (Blend-like).
- Text describes the desired final scene, not “please edit this image.”
- Image-only prompts are incompatible with `--stylize` / `--weird`.
- Crop the reference close to the target `--ar` when possible.
- Weight with `--iw` (see parameters table).

## Editing an existing image

For a targeted edit, attach the source image and describe the change directly, for example `Change the red umbrella to blue`. On Discord, put up to four source URLs after `--edit`, as in `Change the red umbrella to blue --edit IMAGE_URL`. Replace the placeholder with the source URL. V9 images are edited by the V8.2 Edit Model and the edited images are V8.2. [Edit Model](https://docs.midjourney.com/hc/en-us/articles/48495453462797-Edit-Model) · [Version](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version)

## Style Reference `--sref`

- Borrows colors, medium, texture, lighting—not the subject.
- Always pair with text that describes **content**.
- Can combine with Image Prompts and Edit Model refs.
- Discord per-URL weights: `--sref URL1::2 URL2::1`.
- Style codes / `--sref random` / `--sw` / `--sv`: see official Style Reference article.

Sources: [Image Prompts](https://docs.midjourney.com/hc/en-us/articles/32040250122381-Image-Prompts), [Style Reference](https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference).
