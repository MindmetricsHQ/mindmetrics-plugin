---
name: mindmetrics-why-it-moved
description: "Explain a movement in spend, CPA or conversions by showing the real account changes (budget, bids, status, targeting, ads, keywords) made around it. Use when the user asks why spend, cost per conversion or conversions changed, what changed in an account, or what happened last week."
---

# Why it moved

Read-only. This skill shows what changed in the account and what coincides with a movement. It never
says that a change caused it, and it changes nothing.

## Steps

1. Pick the project and the account(s). Use `list_projects` and `source_management_list_project` if the
   user did not name them.
2. Find the movement. Use `search_metrics` to resolve metric ids, then `query_marketing_data` for
   spend, conversions and cost per conversion by day and by campaign. Compare the last 7 full days
   with the 7 days before (same length). Keep only a gap of 20% or more with a minimum volume: ignore a
   campaign below a few conversions in either period, and say so. Rank by the amount in the account
   currency, not by percentage.
3. Treat the last 2 to 3 days as incomplete: conversions are attributed late, so a drop at the end of the
   window is often a delay, not a result. Say which days you set aside.
4. Find the tipping day, then read the changes with `history_read` from 7 days before it to 1 day after
   it, for the same accounts (`start`, `end`, `sourceAccountIds`). Each event carries before and after
   values. List every change in that window, not only the ones that look relevant.
5. Answer in this order: the movement with dates and currency; the changes that coincide (date, entity,
   before → after); what stays unexplained.

## Rules

- Write "coincides with", never "caused by". A change and a movement on the same day is a lead, not a
  proof.
- Most movements have no matching account change: a broken tag, a site problem, stock, season,
  competition, creative fatigue. When nothing coincides, say so instead of stretching a weak match.
- If `history_read` returns no events for the window, say so: the history only holds what the connected
  platform reported, and a recently connected account may not have it yet. Do not read an empty list
  as "nothing changed".
- The change history covers changes made in the platform. It cannot see the site, tracking, stock or
  competitors; name that limit.
- Do not invent a number. Give every figure with its date range and source.
- Do not propose a fix as if it were certain: offer what to check next.
