# Eve Skillpacks

Public skill packs for Eve Horizon. Dev-only packs live in the eve-horizon repo under `private-eve-dev-skills/`.

## Install

Add to your `skills.txt`:
```
https://github.com/eve-horizon/eve-skillpacks
```

Then run `eve skills install` to install every skill in the repo for your local coding agent. Without the Eve CLI, run:
```
skills add https://github.com/eve-horizon/eve-skillpacks -a claude-code -y --all
```

These are developer skills. Eve jobs do not get `skills.txt` sources, and this repo keeps its skills outside a `skills/` directory, so it cannot be used as an AgentPack in `x-eve.packs`. To give jobs one of these skills, copy it into a local pack (`packs/<pack>/skills/<name>/`). See [Fast job starts](eve-work/eve-read-eve-docs/references/skills-system.md#fast-job-starts).

## Packs

- `eve-work` - Productive work patterns (includes `eve-orchestration`)
- `eve-se` - Platform-specific skills for deploys, manifests, pipelines, and agent runtime + chat ops
- `eve-design` - Architecture & design thinking (agent-native design principles)
