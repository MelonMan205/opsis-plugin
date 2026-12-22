# Opsis plugin

[Opsis](https://opsis.app) keeps track of your work across your apps: what is in progress, what needs you next, and what was said in your meetings. This plugin gives your agent that, so you can say "fix the bug from Priya's thread" or "what needs me today" without pasting anything in.

You need an Opsis account. The first time a tool runs, your browser opens so you can sign in and choose what the agent may do.

## Install

**Claude Code**

```
/plugin marketplace add MelonMan205/opsis-plugin
/plugin install opsis@opsis
```

Then run `/mcp`, choose `opsis` and sign in.

**Cursor**: add this to `~/.cursor/mcp.json`, then sign in from Cursor's MCP settings. This adds the tools without the two skills.

```json
{
  "mcpServers": {
    "opsis": { "url": "https://mcp.opsis.app/mcp" }
  }
}
```

**Any other app that takes a remote MCP server**: use `https://mcp.opsis.app/mcp`.

## What you can ask

- "What needs me today?"
- "Show me the reply Opsis drafted for Priya."
- "What did we agree on yesterday's pricing call?"
- "Fix the checkout bug from the Slack thread this morning."
- "Add to Opsis: send Daniel the release notes by Thursday."
- "Save this plan to Opsis."

## What is in it

- **MCP server** `opsis`, at `https://mcp.opsis.app/mcp`. It is a remote server: the plugin runs no code on your computer, and has no hooks or scripts.
- **Skill `opsis-context`**: when to look in Opsis before starting on a task that depends on your work.
- **Skill `opsis-handoff`**: how to save an outcome or add a task to Opsis when you ask for it.

| Tool | What it does |
|---|---|
| `get_current_work` | Your work in progress, with where each piece stands |
| `list_tasks`, `get_task` | The tasks waiting on you, and what Opsis prepared for one |
| `list_goals` | Your goals and the tasks under each |
| `search`, `fetch` | Finds an email, document, chat, issue, meeting or saved note, and opens it |
| `get_person` | What you have going on with someone |
| `list_meetings`, `get_meeting` | Your meetings, their notes and transcripts |
| `add_task`, `complete_task` | Adds a task for Opsis to prepare, or marks one done |
| `save_to_opsis`, `delete_saved` | Saves a note, or removes one |
| `remember`, `list_memory` | Keeps a fact about you when you ask, and lists what Opsis remembers |
| `whoami` | Which Opsis account is connected |

`add_task`, `complete_task`, `save_to_opsis`, `remember` and `delete_saved` work only if you turned on "Save to Opsis when you ask" when connecting. No tool can send a message, book a meeting or approve anything: you do that in the Opsis app.

## Privacy

The agent reads only what you allowed when connecting. The raw text Opsis read on your screen stays out unless you turn it on in Opsis Settings → AI apps, where you can also disconnect the agent. Opsis keeps the notes, tasks and facts about you that you ask it to, and nothing else from your conversation. What the agent reads goes to the company that runs it, under your account with them. Details: https://mcp.opsis.app/privacy

## Help

Documentation: https://mcp.opsis.app/docs. Email: support@opsis.app
