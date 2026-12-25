---
name: notra-geo
description: "Track and improve AI visibility (GEO) in Notra: what ChatGPT, Claude, Gemini and other engines say about a brand, tracked prompts, competitors, sentiment, content gaps, briefs, agent readiness, and AI traffic. Use when the user mentions GEO, AI search visibility, share of voice, content gaps, or AI crawler traffic."
---

# Notra GEO

GEO tools act on the workspace picked at sign-in and need a plan that includes GEO. If a call fails with a plan or permission error, say so and stop retrying.

Always `list_projects` first. Most tools take `project_id`.

## Safety

Confirm with the user before:

- `create_geo_scan` and `rescan_geo_prompt` (billed)
- `plan_geo_content_brief` (billed, can take minutes)
- `approve_geo_content_brief` (starts the article writer)
- `generate_geo_personas` (billed)
- `start_geo_agent_readiness_scan`
- `update_geo_settings`. Send only the fields to change. List fields replace the whole list, so include the entries to keep

## Typical flows

### See where the brand is mentioned

```
list_projects → get_geo_snapshot
get_geo_visibility_overview           # mention rate per engine
get_geo_visibility_timeseries
get_geo_competitor_share
list_geo_prompt_result_summaries      # latest answer per prompt and engine, with the reason the brand lost
get_geo_prompt_result_detail          # one full answer
get_geo_sentiment
```

### Decide what to do next

```
list_geo_whats_next                   # ranked to-do list; site fixes carry a codingPrompt
```

### Track a new prompt or competitor

```
create_geo_prompt / import_geo_prompts
upsert_geo_competitor / suggest_geo_competitors / import_geo_competitors
```

### Run a scan

```
create_geo_scan → get_geo_scan until it completes
```

### Close a content gap

```
list_geo_content_gaps                 # prompts and searches where the brand is missing
plan_geo_content_brief                # research and plan (billed)
get_geo_content_brief
approve_geo_content_brief             # only after the user accepts the brief
```

### Install AI traffic and web analytics

```
get_geo_ingest_setup                  # ready-to-run install prompts, pass framework to narrow it
request_geo_tracking_token            # puts the token into the env file without showing it in chat
get_geo_tracking_status               # confirms events arrive after deploying
```

Never print, commit, or ask for the tracking token.

### Read AI traffic

```
get_geo_traffic_overview
get_geo_traffic_log
list_geo_traffic_pages
list_geo_traffic_journeys / get_geo_traffic_journey
```

### Agent readiness

```
get_geo_agent_readiness
start_geo_agent_readiness_scan        # confirm first
```

Prompt sequences, persona runs, and deleting a project are done in the dashboard.

Tool map: [tools.md](../notra/tools.md)
