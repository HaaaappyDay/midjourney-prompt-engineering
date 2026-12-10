# Parameters (official summary)

Place parameters **at the end** of the prompt. One space before `--`. No commas/periods inside parameter tokens. No text after parameters.

| Parameter | Role | Range / notes |
|-----------|------|----------------|
| `--ar` / `--aspect` | Aspect ratio | Default `1:1`; common `1:1` `4:3` `2:3` `16:9` `9:16`; **no decimals**—use `139:100` not `1.39:1` |
| `--v` / `--version` | Model version | Omit for the user’s configured model. Pin the version for a model-specific feature or on request. |
| `--niji` | Anime / Eastern aesthetics | Select the separate Niji model with e.g. `--niji 8` |
| `--s` / `--stylize` | Artistic flair | `0–1000`, default `100`; low = closer to prompt |
| `--raw` | Less auto-beautify | Strong for photography / literal control |
| `--c` / `--chaos` | Variety across four images | `0–100`, default `0` |
| `--w` / `--weird` | Quirky / experimental | `0–3000`, default `0`; not fully seed-compatible |
| `--no` | Exclude elements | `--no fruit, apple`; each term read independently—avoid ambiguous phrases like `--no modern clothing` |
| `--q` / `--quality` | GPU time / detail | Unsupported in V8.1, V8.2 and V9. V7 accepts `1` (default), `2`, or `4` for the first grid. |
| `--seed` | Reproducible tests | Same seed for fair A/B |
| `--iw` | Image Prompt weight | V8.1/V7: `0–3`, default `1`; Niji 7: `0–2` |
| `--sref` | Style reference | URL(s) or style code; `--sref random`; needs text |
| `--sw` | Style reference strength | `0–1000`, default `100` |
| `--sv` | sref algorithm version | Varies by model; incompatible with Moodboards |
| `--tile` | Seamless patterns | Repeats in both directions. On V9, use `--tile x` for horizontal repeats or `--tile y` for vertical repeats. |
| `--p` / `--profile` | Personalization / Moodboards | Account-side |
| `--hd` / `--sd` | Generation resolution | V8.1, V8.2 and V9 support SD and 2K HD. For 4K on V9, generate in SD or HD, then run the 4K upscaler on the result. |
| `--edit` | Edit Model | Edits of V9 images use the V8.2 Edit Model and produce V8.2 images. See [edit instructions and reference syntax](image-and-style.md#editing-an-existing-image). |
| `--thinking` | Thinking mode | Available on the initial V9 generation. V8.2 offers Thinking as a rerun action. |
| `--draft` | Draft (cheaper GPU) | Supported in V9 |
| `--fast` / `--relax` / `--turbo` | Speed modes | V9 supports Fast and Relax. Turbo is unavailable on V9. |
| `--stealth` / `--public` | Visibility | Website privacy |
| `--video` + motion/loop/end/bs | Video | Expand only for video tasks |

**V8.x note:** Official docs state Edit Model replaces Omni Reference / Character Reference / Retexture. Do not teach `--oref` / `--cref` as the default path.

Check model support in the [Version compatibility chart](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version) and parameter syntax in the [Parameter List](https://docs.midjourney.com/hc/en-us/articles/32859204029709-Parameter-List).
