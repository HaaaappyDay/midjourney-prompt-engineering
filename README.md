# midjourney-prompt-engineering

Agent skill that writes and refines **Midjourney** prompts using practices summarized from [official Midjourney docs](https://docs.midjourney.com/hc/en-us/categories/32013335627533-Documentation).

> **Not affiliated with Midjourney, Inc.** “Midjourney” is a trademark of its respective owner. This skill is a community helper for prompt structure and parameters.

Repository: https://github.com/HaaaappyDay/midjourney-prompt-engineering

## Install

```bash
npx skills add HaaaappyDay/midjourney-prompt-engineering
```

Or copy the `midjourney-prompt-engineering/` folder into your agent’s skills directory.

## What’s inside

| Path | Purpose |
|------|---------|
| `SKILL.md` | Agent instructions (when to use, workflow, output rules) |
| `references/` | Parameters, image/sref, lexicons, revision playbook, sources, maintenance |
| `examples/` | Input → output samples |
| `LICENSE` | MIT |

## Design choices

- **Optional detail** after the first prompt. When the user wants to explore further, the skill offers scene-specific choices such as viewpoint, lighting, or composition.
- **References on demand** so the main skill stays small in context.
- **Revision playbook** for common user feedback (scale, cameras in frame, aesthetic vs raw, Chinese classical, etc.).

## Calibrated against

See `metadata` in `SKILL.md` and [references/sources.md](references/sources.md). Re-check Midjourney’s Version and Parameter pages after major releases.

## License

MIT — see [LICENSE](LICENSE).
