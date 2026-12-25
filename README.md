# Notra Cursor plugin

[Notra](https://www.usenotra.com) shows you what ChatGPT, Claude, Gemini and other AI assistants say about you, finds the prompts you're missing and writes the content to fix it. It also turns shipped work (merged PRs, releases, commits, Linear issues) into draft changelogs, blog posts and social posts in your brand voice.

This plugin packages the [hosted Notra MCP server](https://www.usenotra.com/docs/devtools/mcp), skills, slash commands, an agent and a rule, so you can work with your Notra workspace from Cursor.

## What you get

| Component | Location | Purpose |
| --- | --- | --- |
| MCP | `mcp.json` | Hosted server at `https://mcp.usenotra.com/mcp` |
| Skills | `skills/` | Workflows for AI visibility, content, brand voice, writing skills and workspace setup |
| Commands | `commands/` | `/setup-notra`, `/check-visibility`, `/generate-changelog`, `/generate-blog`, `/generate-social`, `/review-drafts`, `/manage-skills` |
| Agent | `agents/notra-content.md` | Checks visibility, drafts content and keeps it unpublished until you ask |
| Rule | `rules/notra.mdc` | MCP first, confirm destructive and billed actions |

## Slash commands

Type these in Agent chat (do not pick **Create … skill**):

| Slash | What it does |
| --- | --- |
| `/setup-notra` | Check the workspace, GitHub and brand voice, generate a test changelog draft |
| `/check-visibility` | Show your mention rate, who is named instead of you and what to fix first |
| `/generate-changelog` | Draft a changelog from recent GitHub activity |
| `/generate-blog` | Draft a launch/blog post |
| `/generate-social` | Draft LinkedIn and Twitter posts |
| `/review-drafts` | List and edit drafts (publish only if you ask) |
| `/manage-skills` | Create/update Notra org writing skills such as `humanizer` |

If `/setup-notra` offers **Create /setup-notra skill**, the plugin is not loaded in that chat. Enable it in **Customize**, then **Developer: Reload Window**. Use the sidebar Agent chat in this repo, not a Cloud / New Agent that cannot see `~/.cursor/plugins/local`.

## Install

### Local (development)

```bash
mkdir -p ~/.cursor/plugins/local
ln -s /absolute/path/to/this-repo ~/.cursor/plugins/local/notra
```

Reload the window (**Developer: Reload Window**), then open **Customize** and confirm the Notra plugin, MCP server, and skills are enabled.

On Teams/Enterprise, **Allow Local Plugin Imports** must be on (Dashboard → Settings → Security & Identity → Marketplace and Plugins).

### Marketplace

When published, install it from **Customize** and sign in to Notra when Cursor asks.

## Configure

1. Open **Customize** and connect the **notra** MCP server.
2. Sign in to Notra in the browser and pick a workspace. There is no API key to create or store.

You need a Notra account. [Create one](https://app.usenotra.com) if you don't have one yet.

If you can't sign in with a browser, add the server to your own `mcp.json` with an API key instead, as shown in the [MCP docs](https://www.usenotra.com/docs/devtools/mcp).

## Skills

| Skill | When to use |
| --- | --- |
| `notra-geo` | AI visibility, competitors, content gaps, briefs, AI traffic |
| `setup-notra` | `/setup-notra` for the first connection |
| `generate-changelog` | `/generate-changelog` |
| `generate-blog` | `/generate-blog` |
| `generate-social` | `/generate-social` |
| `review-drafts` | `/review-drafts` |
| `manage-skills` | `/manage-skills` for Notra org writing skills |
| `notra` | Router: product overview, auth, which skill to load |
| `notra-generate-content` | Changelogs, blogs, LinkedIn, Twitter |
| `notra-brand-voice` | Tone, audience, website scrape |
| `notra-writing-skills` | Org writing skills such as `humanizer` |
| `notra-workspace` | Integrations, schedules, Autopilot approvals |

Notra **writing skills** (`list_skills`, `create_skill`, …) live in your Notra org and run during generation. They are separate from these Cursor skills.

## MCP tools

The server is [`@usenotra/mcp`](https://github.com/usenotra/notra-mcp). It covers AI visibility, competitors, content gaps, AI traffic and web analytics, posts, Notra Sites, brand identities, writing skills and Autopilot. AI visibility needs a plan that includes GEO.

Scans and content briefs use billed AI credits, so the agent asks before starting them.

Connecting integrations and creating schedules happens in the [dashboard](https://app.usenotra.com).

## Typical flow

1. `/setup-notra` checks the workspace, GitHub and brand voice.
2. `/check-visibility` shows where AI assistants name others and not you.
3. `/generate-changelog` or `/generate-blog` drafts a post about what you shipped.
4. `/review-drafts` edits the draft and publishes only when you say so.

Recurring drafts and GitHub release triggers are set up under **Schedules & alerts** in the dashboard.

## Docs

- Product: [www.usenotra.com/docs](https://www.usenotra.com/docs)
- Docs index: [llms.txt](https://www.usenotra.com/docs/llms.txt)
- MCP: [devtools/mcp](https://www.usenotra.com/docs/devtools/mcp)
- CLI: [devtools/cli](https://www.usenotra.com/docs/devtools/cli)
- Cursor plugins: [cursor.com/docs/plugins](https://cursor.com/docs/plugins)

Logo from [Notra brand guidelines](https://www.usenotra.com/brand).
