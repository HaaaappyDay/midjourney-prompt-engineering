# Maintenance strategy

## When to bump versions

| Change | Action |
|--------|--------|
| Wording / examples only | Patch: `1.1.0` → `1.1.1` |
| New lexicon, revision rules, workflow step | Minor: `1.1.0` → `1.2.0` |
| Incompatible prompt structure or removed core params | Major: `1.x` → `2.0.0` |

Update frontmatter:

```yaml
metadata:
  version: "x.y.z"
  calibrated: "YYYY-MM-DD"
  official_default_model_at_calibration: "Vx.y"  # from Version page that day
```

## Recalibration checklist (do periodically or after MJ major releases)

1. Open [Version](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version) — note current default.  
2. Skim [Parameter List](https://docs.midjourney.com/hc/en-us/articles/32859204029709-Parameter-List) for new/retired flags.  
3. Patch `references/parameters.md` and any `--v` examples in `examples/`.  
4. Set `metadata.calibrated` to today.  
5. Keep `SKILL.md` lean; put long tables only under `references/`.

## Publishing layout (GitHub → skills.sh)

```
midjourney-prompt-engineering/
├── SKILL.md
├── README.md
├── LICENSE
├── references/
└── examples/
```

- Folder name **must** match frontmatter `name` (`midjourney-prompt-engineering`).
- Humans read `README.md`; agents follow `SKILL.md`.
- Install pattern: `npx skills add <owner>/<repo>` (skills.sh discovers via install telemetry).

## What not to commit

- Private style codes, personalization profile IDs, user images
- Verbatim copies of entire official help articles (link + short summary only)
