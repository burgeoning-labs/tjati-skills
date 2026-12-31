# Tjati for Claude

[Tjati](https://tjati.com) keeps your areas, goals, projects, tasks, habits and notes in one place. This plugin connects
Claude to your Tjati account and adds three skills that use it well. It works in Claude Code and in the Claude apps.

You need a Tjati account with a paid plan.

## Skills

| Skill | What it does | Try |
| --- | --- | --- |
| `review` | Looks at your day or your week and helps you choose what to do next. | "What should I focus on today in Tjati?" |
| `notes` | Saves, finds, reads and adds to your Tjati notes. | "Save what we decided as a Tjati note." |
| `fix-task` | Reads a task with its screenshots and files, does the work in your current project, then records the result on the task. | "Fix the Tjati task about the login error." |

## Install in Claude Code

```text
/plugin marketplace add burgeoning-labs/tjati-skills
/plugin install tjati@tjati
```

Then run `/mcp`, choose `tjati` and sign in. Claude Code opens the Tjati sign-in page in your browser. No password or
token is stored in this plugin.

To connect Claude Code without the skills:

```text
claude mcp add --transport http --scope user tjati https://api.tjati.com/mcp
```

## What Claude can see and change

The plugin connects to one server, `https://api.tjati.com/mcp`, which Tjati runs. Claude sends it only what a request
needs, such as a search or the text of a note, and gets your Tjati data back. The plugin runs no code of its own and sends
nothing anywhere else.

You choose the permissions when you sign in:

- **Read your work**: tasks, habits, areas, goals, projects, notes and attached files.
- **Create new items** and **Suggest changes**.
- **Update your work**: edit, complete and delete items. Tjati does not ask you again before a change, so Claude's own
  confirmation is the last check. Deleted tasks, goals, projects, habits and notes go to the trash and can be restored.
- **Read your calendar**: off unless you turn it on.

Change the permissions or disconnect at any time in Tjati, under **Settings → Connected AI apps**. Claude cannot send email
through Tjati or change your calendar.

## Help

- Setup guides: <https://tjati.com/agent/>
- Privacy: <https://tjati.com/privacy/>
- Support: <https://tjati.com/support/> or <support@tjati.com>

MIT licensed. See [LICENSE](./LICENSE). Claude is a trademark of Anthropic. Tjati is not affiliated with Anthropic.
