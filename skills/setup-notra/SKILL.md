---
name: setup-notra
description: Connect Notra, check AI visibility, GitHub and brand voice, then generate a test changelog draft. Use when the user runs /setup-notra or asks to set up Notra.
---

# /setup-notra

Connect this workspace to Notra, then leave one changelog as a draft.

## Preflight

- MCP **notra** server connected. If it asks for sign-in, the user connects it in **Customize** and signs in to Notra in the browser. Do not ask for an API key.
- Note the current git remote `owner/repo` if this workspace is a GitHub project — offer it as the default integration.

## Plan

State that you will: check the workspace, show the current AI visibility if a project exists, check GitHub and the brand identity, then generate one `changelog` draft for `last_7_days` without publishing.

## Commands

1. `whoami`. Tell the user which workspace is connected.
2. `list_projects`. With a project, call `get_geo_snapshot` and report the mention rate and the first recommended next action. Without one, offer to set it up in the dashboard and continue.
3. `list_integrations` and `list_brand_identities`.
4. If no GitHub integration: ask the user to install the Notra GitHub App under **Integrations** at [app.usenotra.com](https://app.usenotra.com), then call `list_integrations` again. Never ask for a GitHub token.
5. If no brand identity: ask for a website URL and run `generate_brand_identity` + poll `get_brand_identity_generation_status`. Let the user confirm tone/audience, then `update_brand_identity` if needed.
6. `generate_post` with `content_type: changelog`, `lookback_window: last_7_days`, `integrations.github` IDs.
7. Poll `get_post_generation_status`, then `get_post`.

Keep status `draft`.

## Verification

- The user confirmed the workspace
- At least one GitHub integration listed
- At least one brand identity, with a default
- Test post exists as `draft`

## Summary

```
## Result
- **Action**: workspace setup
- **Status**: success | partial | failed
- **Workspace**: name
- **AI visibility**: mention rate or no project
- **GitHub**: owner/repo or missing
- **Brand**: name / tone / default
- **Test post**: id, title, status
```

## Next Steps

- `/check-visibility` to see where competitors are named and you are not
- `/generate-changelog` for the weekly draft
- `/generate-blog` for a named feature
- `/review-drafts` to edit copy
- Recurring drafts and GitHub release triggers: **Schedules & alerts** in the dashboard
