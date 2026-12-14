# Install Riff

The plugin has two parts:

- **The Riff connection** (an MCP server at `https://riff-ai.fly.dev/mcp`). It gives
  your AI the Riff tools: brands, creatives, videos, your Meta ad account, the content
  planner and performance. The first time it is used, your browser opens to sign in to
  your Riff workspace.
- **Three skills** that tell your AI how to do the work around those tools:
  `plan-meta-test`, `review-performance` and `trial-reels`.

The skills need the connection. Without it they have nothing to call.

## Claude Code

Inside Claude Code:

```
/plugin marketplace add withriff/skills
/plugin install riff@riff
```

This installs the connection and the three skills.

## Codex

Add the marketplace, then install Riff from the plugin browser:

```bash
codex plugin marketplace add withriff/skills
```

Then run `codex`, type `/plugins` and install **Riff**. Codex asks you to sign in when
the plugin is installed.

## Cursor

Connect Riff from the Riff app: open **Connect AI** in the sidebar and pick Cursor. It
opens Cursor with the Riff connection filled in.

## Any other agent

Add the connection to your agent's MCP settings:

```json
{ "mcpServers": { "riff": { "url": "https://riff-ai.fly.dev/mcp" } } }
```

To add the skills too, for agents that read `SKILL.md` files:

```bash
npx skills add withriff/skills
```

## Check it works

Ask your agent:

> "List my Riff brands."

It should call Riff and show your brands. If it asks you to sign in, finish that in the
browser and ask again.

## Updating

| Where | Update |
| --- | --- |
| Claude Code | `/plugin marketplace update riff`, then `/plugin update riff@riff` |
| Codex | `codex plugin marketplace upgrade riff` |
| `npx skills` | run `npx skills add withriff/skills` again |

## Requirements

A Riff workspace with a Meta login connected (Settings, Meta login) and the brand's ad
account picked (Settings, Brand Meta setup).
