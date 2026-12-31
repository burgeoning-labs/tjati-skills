# Tjati skills

Public skills and plugins for [Tjati](https://tjati.com), the place where your areas, goals, projects, tasks, habits and
notes live together.

| Plugin | For | What it adds |
| --- | --- | --- |
| [`tjati`](./plugins/tjati) | Claude Code and the Claude apps | A connection to your Tjati account, and the skills `review`, `notes` and `fix-task` |

## Install in Claude Code

```text
/plugin marketplace add burgeoning-labs/tjati-skills
/plugin install tjati@tjati
```

Then run `/mcp`, choose `tjati` and sign in. You need a Tjati account with a paid plan.

## Use the command line instead

[`tjati`](https://docs.tjati.com/developers/cli/) is Tjati in a terminal. The skill
[`tjati-cli`](./skills/tjati-cli/SKILL.md) teaches it to a coding agent. The program brings the skill along and puts it
where Claude Code, Codex, Cursor, Gemini CLI and GitHub Copilot look:

```sh
brew install burgeoning-labs/tap/tjati
tjati auth login
tjati skill install
```

Guides for other apps are at <https://tjati.com/agent/>. Questions and problems: <support@tjati.com>.

MIT licensed. See [LICENSE](./LICENSE).
