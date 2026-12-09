---
name: mindmetrics-getting-started
description: "Check what the Mindmetrics connection can reach and what to do when nothing is connected yet. Use when the user has just installed Mindmetrics, asks what it can do, or a Mindmetrics tool returns no project, no source or no data."
---

# Getting started with Mindmetrics

Everything here is read-only.

1. Call `list_projects` to see which projects this connection may reach. A connection only reaches the
   projects chosen when it was authorised: if the one the user means is missing, tell them to
   reconnect and tick it, or use `request_project_access`.
2. For a project, call `source_management_list_project` to list its connected sources (Google Ads,
   Meta, GA4, Search Console and so on) and `get_usage_status` for the plan's limits.
3. Say plainly what is possible next, from what is actually connected:
   - Google Ads and another platform with spend: `mindmetrics-why-it-moved`.
   - A Google Ads account: `mindmetrics-wasted-search-terms` (starting an analysis needs a connection
     authorised with writes allowed, because it spends credits; it changes nothing in the ad account).
   - Goals defined in Mindmetrics: `mindmetrics-goals-pacing`.
4. When no source is connected, or the user has no account, do not guess numbers. Tell them to create a
   Mindmetrics account at https://app.mindmetrics.ai/signup (the Mindmetrics plan includes a 7-day
   trial), then connect an advertising account in Mindmetrics, and come back.

Never start a trial, buy, upgrade or renew anything for the user. On a plan or quota limit, stop,
explain it, and let the user decide.
