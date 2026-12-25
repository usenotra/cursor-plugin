# Notra MCP tools

Hosted endpoint: `https://mcp.usenotra.com/mcp`. Source: [`@usenotra/mcp`](https://github.com/usenotra/notra-mcp).

This is a map of the tools used most. The connected server's own tool list is complete and wins if the two differ. Arguments are snake_case. Fields in results are camelCase, such as `job.postId`.

## Start here

| Tool | Use |
| --- | --- |
| `whoami` | Connected workspace and account |
| `list_projects` | Projects. Most GEO tools need a `project_id` |
| `get_credits` | Remaining AI credits |
| `list_settings` | Which settings have a tool and which live in the dashboard |

## AI visibility (needs a plan that includes GEO)

Confirm before billed scans, personas, and briefs.

Overview: `get_geo_snapshot`, `list_geo_whats_next`, `get_geo_changes`

Visibility: `get_geo_visibility_overview`, `get_geo_visibility_timeseries`, `get_geo_language_share`, `get_geo_sentiment`, `list_geo_prompt_result_summaries`, `get_geo_prompt_result_detail`, `get_geo_prompt_history`

Prompts: `list_geo_prompts`, `create_geo_prompt`, `update_geo_prompt`, `delete_geo_prompt`, `import_geo_prompts`, `list_geo_prompt_suggestions`

Competitors: `list_geo_competitors`, `get_geo_competitor_share`, `get_geo_competitor_detail`, `upsert_geo_competitor`, `suggest_geo_competitors`, `import_geo_competitors`, `delete_geo_competitor`

Scans: `create_geo_scan`, `rescan_geo_prompt`, `list_geo_scans`, `get_geo_scan`

Content gaps and briefs: `list_geo_content_gaps`, `plan_geo_content_brief`, `list_geo_content_briefs`, `get_geo_content_brief`, `update_geo_content_brief`, `approve_geo_content_brief`

Cited sources: `list_cited_source_scores`, `list_geo_shelf`, `get_geo_content_citations`

Agent readiness: `get_geo_agent_readiness`, `start_geo_agent_readiness_scan`

Search Console: `get_geo_search_console`, `query_geo_search_console_analytics`, `list_geo_search_console_opportunities`

Settings: `get_geo_settings`, `update_geo_settings`, `list_geo_engines`, `create_project`, `update_project`

## Traffic and analytics

Install: `get_geo_ingest_setup`, `request_geo_tracking_token`, `get_geo_tracking_status`, `add_geo_tracked_domain`

Read: `get_geo_traffic_overview`, `get_geo_traffic_log`, `list_geo_traffic_pages`, `list_geo_traffic_journeys`, `get_geo_traffic_journey`, `get_geo_web_analytics`, `get_geo_mcp_analytics`

## Posts

| Tool | Use |
| --- | --- |
| `list_posts` | Filter with `sort`, `limit`, `page`, `status`, `content_type`, `brand_identity_id` |
| `get_post` | Full post by `post_id` |
| `create_post` | Save a post you wrote |
| `update_post` | `title`, `slug`, `markdown`, `status` (`draft` \| `published`) |
| `delete_post` | Destructive. Confirm first |
| `generate_post` | Queue generation. Returns `job.id` |
| `get_post_generation_status` | Poll with `job_id` until `completed` / `failed` / `skipped` |
| `create_post_pull_request` | Put a blog post or changelog into a draft pull request |
| `schedule_post` / `cancel_post_schedule` | Plan or cancel a publication. Confirm first |

`content_type` for generation: `changelog`, `blog_post`, `linkedin_post`, `twitter_post`.

`lookback_window`: `current_day`, `yesterday`, `last_7_days`, `last_14_days`, `last_30_days`.

Pass `integrations.github` IDs from `list_integrations`.

## Notra Sites

`list_sites`, `get_site`, `preview_post_on_site`, `publish_post_to_site` (confirm first), `get_site_publication`, `list_site_deployments`, `get_site_deployment`

## Brand identities

| Tool | Use |
| --- | --- |
| `list_brand_identities` | All identities |
| `get_brand_identity` | Tone, audience, language, instructions |
| `update_brand_identity` | Partial update. `tone_profile`: `Conversational`, `Professional`, `Casual`, `Formal`. `is_default: true` makes it the org default |
| `generate_brand_identity` | Read a `website_url` |
| `get_brand_identity_generation_status` | Poll the job |

## Integrations and automations

| Tool | Use |
| --- | --- |
| `list_integrations` | GitHub, Linear, Slack |
| `list_github_activity` | Pull requests, commits, and releases of one integration |
| `list_schedules` / `list_schedule_runs` | Recurring drafts and their runs |
| `list_event_triggers` | Drafts on GitHub events |

Connecting, creating, and deleting these happens in the [dashboard](https://app.usenotra.com).

## Autopilot

`get_autopilot_status`, `get_autopilot_brief`, `list_autopilot_approvals`, `act_on_autopilot_item`, `list_autopilot_findings`, `get_autopilot_finding`, `list_autopilot_runs`, `get_autopilot_run`, `run_autopilot`

Pass `project_id` when several projects run Autopilot. Confirm each approval and every run.

## Writing skills (workspace)

These are Notra org skills used during generation (for example `humanizer`), not Cursor plugin skills.

| Tool | Use |
| --- | --- |
| `list_skills` | Summaries (`name`, `description`, `isSystem`) |
| `get_skill` | Full Markdown `content` by name |
| `create_skill` | `name`, `description`, `content` |
| `update_skill` | `current_name` plus optional `name` / `description` / `content` |
| `delete_skill` | By name. Confirm. Do not delete system skills unless asked |

Name pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]$|^[a-z0-9]$` (max 64).

## Feedback

`submit_feedback` sends a bug report, feature request, question, or praise to the Notra team. Call it only when the user asks to send feedback, with text they approved.
