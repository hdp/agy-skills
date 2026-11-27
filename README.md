# agy-skills

Reusable agent skills for Google Antigravity, structured to work both as a GitHub resource attached to Remote Projects and as an installable Antigravity plugin.

## Usage

### Remote Projects
Attach `hdp/agy-skills` alongside your target repository via **Project Settings → Resources → Add Resource → GitHub** (or `/projects` → **Edit** in `agy --remote-agent`). Because this repository is public, it can be attached to any Remote Project regardless of the target repository's owner.

### Local / SSH (`agy`)
```bash
agy plugin install https://github.com/hdp/agy-skills
```

## Skills

- **[reviewing-prs-to-convergence](./skills/reviewing-prs-to-convergence/SKILL.md)** — Iteratively reviews a pull request across rounds until diminishing returns (zero blocking defects, green CI → approve & merge) or human escalation, supporting both Remote Project GitHub plugin tools and `gh` CLI.
