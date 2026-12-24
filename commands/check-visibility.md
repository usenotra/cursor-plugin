---
name: check-visibility
description: Show what AI assistants say about your brand, who they name instead, and what to fix first. Optional argument is a project name or a number of days.
---

# Check AI visibility

## Preflight

- Notra MCP available and a workspace is connected (`whoami`).
- `$ARGUMENTS` may name a project or a period such as "last 14 days". Default: the only project, last 30 days.

## Plan

Read existing results only. Do not start a scan, because scans use billed AI credits.

## Commands

1. `list_projects`. Ask which one if there are several and none was named.
2. `get_geo_snapshot` with `project_id`, plus `days` if the user named a period.
3. `get_geo_competitor_share` for the brands ahead.
4. `list_geo_content_gaps` for the prompts where the brand is missing.
5. `list_geo_whats_next` for the ranked to-do list.

If there are no results yet, say so and offer `create_geo_scan`. Start it only after a yes.

## Verification

- Every number comes from a tool result and names its period
- No scan, brief, or settings change ran without a yes

## Summary

```
## Result
- **Project**:
- **Period**:
- **Mention rate**: overall and per engine
- **Ahead of you**: competitors
- **Missing prompts**: top 3
- **Fix first**: top 3 next actions
```

## Next Steps

- Plan a content brief for a missing prompt (uses credits, ask first)
- Fix the site issues that `list_geo_whats_next` returns with a `codingPrompt`
- `/generate-blog` for a post about something you shipped
