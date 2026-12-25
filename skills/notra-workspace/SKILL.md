---
name: notra-workspace
description: "Set up and check a Notra workspace: sign-in, GitHub and Linear integrations, schedules, and Autopilot. Use for first-time setup, connecting repos, recurring drafts, or approving Autopilot work."
---

# Notra workspace

## First-time setup

```
- [ ] Signed in, and whoami shows the right workspace
- [ ] A project exists, so Notra can track AI visibility
- [ ] GitHub repo connected
- [ ] Brand identity exists (from a website or manual)
- [ ] One test changelog generated and left as draft
```

The plugin signs in with OAuth. If the server asks for it, the user connects **notra** in **Customize** and picks a workspace in the browser. To switch workspaces, disconnect and sign in again.

## GitHub and Linear

`list_integrations` shows what is connected. Its IDs are what `generate_post` needs. `list_github_activity` shows what shipped.

The user connects or removes integrations under **Integrations** at [app.usenotra.com](https://app.usenotra.com). GitHub uses the Notra GitHub App, for public and private repos. Never ask for a GitHub token.

## Schedules and release triggers

Read them with `list_schedules`, `list_schedule_runs`, and `list_event_triggers`. The user creates and changes them under **Schedules & alerts** in the dashboard. Recommend leaving publishing off so drafts can be reviewed.

## Autopilot

```
get_autopilot_status
get_autopilot_brief               # today's brief
list_autopilot_approvals          # what waits for a yes
act_on_autopilot_item             # one item at a time, with the action you just read
list_autopilot_runs / get_autopilot_run
```

If several projects run Autopilot, pass `project_id` from `list_projects`. Confirm each item before `act_on_autopilot_item`. `merge` publishes on the live site and `write` uses AI credits. Confirm before `run_autopilot` too.

## CLI fallback

```bash
npx notra auth login
npx notra integrations list
npx notra brands generate --website-url https://acme.com --wait
```
