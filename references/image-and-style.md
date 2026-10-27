# Image Prompt and Style Reference

## Image Prompt

- Discord: image URL(s) at the **start**; extensions `.png` `.gif` `.webp` `.jpg` `.jpeg`.
- One image requires text; multiple images may omit text (Blend-like).
- Text describes the desired final scene, not “please edit this image.”
- Image-only prompts are incompatible with `--stylize` / `--weird`.
- Crop the reference close to the target `--ar` when possible.
- Weight with `--iw` (see parameters table).

## Style Reference `--sref`

- Borrows colors, medium, texture, lighting—not the subject.
- Always pair with text that describes **content**.
- Can combine with Image Prompts and Edit Model refs.
- Discord per-URL weights: `--sref URL1::2 URL2::1`.
- Style codes / `--sref random` / `--sw` / `--sv`: see official Style Reference article.

Sources: [Image Prompts](https://docs.midjourney.com/hc/en-us/articles/32040250122381-Image-Prompts), [Style Reference](https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference).
