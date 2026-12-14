# Riff for Claude, Codex and Cursor

Plan, make, publish and review Meta ads and Instagram posts from your AI, with
[Riff](https://riff-ai.fly.dev).

The plugin connects your AI to your Riff workspace and adds playbooks for the work
around the tools.

## Install

In Claude Code:

```
/plugin marketplace add withriff/skills
/plugin install riff@riff
```

In Codex:

```bash
codex plugin marketplace add withriff/skills
```

then type `/plugins` in `codex` and install Riff.

Cursor and other agents: see [INSTALL.md](./INSTALL.md).

The first time your AI uses Riff, your browser opens to sign in to your workspace.

## What you get

**The Riff connection.** Brands, creatives, videos, the Meta ad account, the content
planner and performance, as tools your AI can use. Ads are always created paused, and
anything that spends money asks you first.

**Skills.** Your AI picks them up when the task calls for one.

| Skill | Use it for |
| --- | --- |
| `plan-meta-test` | Structuring campaigns and ad sets, and splitting budget between angles |
| `review-performance` | A weekly review: what to scale, what to stop, what to make next |
| `trial-reels` | Testing videos with non-followers and reading the results |

## Try it

- "Review how Oneteam's ads did the last two weeks and tell me what to pause."
- "Plan a test for two new angles without raising the total budget."
- "Post this video as a trial reel tomorrow at 9, with three different hooks."

## Requirements

A Riff workspace with a Meta login connected (Settings, Meta login) and the brand's
ad account picked (Settings, Brand Meta setup).
