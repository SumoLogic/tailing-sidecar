# Claude Code skills

[Claude Code](https://docs.claude.com/en/docs/claude-code) skills for working on tailing-sidecar.

| Skill | What it does |
|---|---|
| [`upgrade-tailing-sidecar`](upgrade-tailing-sidecar/SKILL.md) | Releases a new version with the Prepare Release workflow, opens the development and production PRs in `Sanyaku/collections-gitops`, and files the SCR in Jira. |

## Install

Claude Code loads skills from `.claude/skills/` in the project or from `~/.claude/skills/` for your user. Link this folder into one of them:

```bash
# for this repo only (from the repo root)
mkdir -p .claude/skills
ln -s ../../skills/upgrade-tailing-sidecar .claude/skills/upgrade-tailing-sidecar

# or for every project
mkdir -p ~/.claude/skills
ln -s "$(pwd)/skills/upgrade-tailing-sidecar" ~/.claude/skills/upgrade-tailing-sidecar
```

Then run it in Claude Code:

```text
/upgrade-tailing-sidecar 0.21.2
```

## Requirements

- `gh` CLI authenticated with access to `SumoLogic/tailing-sidecar` and `Sanyaku/collections-gitops`
- Atlassian MCP server connected to `sumologic.atlassian.net`, for creating the SCR
