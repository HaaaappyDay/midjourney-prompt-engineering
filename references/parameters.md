# Parameters (official summary)

Place parameters **at the end** of the prompt. One space before `--`. No commas/periods inside parameter tokens. No text after parameters.

| Parameter | Role | Range / notes |
|-----------|------|----------------|
| `--ar` / `--aspect` | Aspect ratio | Default `1:1`; common `1:1` `4:3` `2:3` `16:9` `9:16`; **no decimals**—use `139:100` not `1.39:1` |
| `--v` / `--version` | Model version | Follow live official default; lock only when needed |
| `--niji` | Anime / Eastern aesthetics | e.g. `--niji 7` |
| `--s` / `--stylize` | Artistic flair | `0–1000`, default `100`; low = closer to prompt |
| `--raw` | Less auto-beautify | Strong for photography / literal control |
| `--c` / `--chaos` | Variety across four images | `0–100`, default `0` |
| `--w` / `--weird` | Quirky / experimental | `0–3000`, default `0`; not fully seed-compatible |
| `--no` | Exclude elements | `--no fruit, apple`; each term read independently—avoid ambiguous phrases like `--no modern clothing` |
| `--q` / `--quality` | GPU time / detail | V7 docs: `1` (default), `2`, `4`; first grid only |
| `--seed` | Reproducible tests | Same seed for fair A/B |
| `--iw` | Image Prompt weight | V8.1/V7: `0–3`, default `1`; Niji 7: `0–2` |
| `--sref` | Style reference | URL(s) or style code; `--sref random`; needs text |
| `--sw` | Style reference strength | `0–1000`, default `100` |
| `--sv` | sref algorithm version | Varies by model; incompatible with Moodboards |
| `--tile` | Seamless patterns | Textures / tiles |
| `--p` / `--profile` | Personalization / Moodboards | Account-side |
| `--hd` / `--sd` | V8.x resolution tier | HD costs more GPU |
| `--edit` | Edit Model | V8.x; written instructions + up to four refs |
| `--draft` | Draft (cheaper GPU) | Draft Mode related |
| `--fast` / `--relax` / `--turbo` | Speed modes | Account GPU mode |
| `--stealth` / `--public` | Visibility | Website privacy |
| `--video` + motion/loop/end/bs | Video | Expand only for video tasks |

**V8.x note:** Official docs state Edit Model replaces Omni Reference / Character Reference / Retexture. Do not teach `--oref` / `--cref` as the default path.

Re-verify against: [Parameter List](https://docs.midjourney.com/hc/en-us/articles/32859204029709-Parameter-List).
