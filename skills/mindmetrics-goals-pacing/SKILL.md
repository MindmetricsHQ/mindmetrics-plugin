---
name: mindmetrics-goals-pacing
description: "Show where a project stands against the goals defined in Mindmetrics (spend, conversions, CPA) and whether the period is on track. Use when the user asks if they are on target, how a goal is going, or whether the budget is on pace this month."
---

# Goals and pacing

Read-only.

1. Call `objectives_read` for the project to list its goals. If there are none, say so: goals are set
   up in Mindmetrics (Objectives & alerts), and this skill does not invent one.
2. For each goal the user cares about, read its values and series with the `objectives_read_*` tools
   (the hosted server gives their exact inputs) and compare what was reached with what the period
   asks for.
3. Report per goal: the target, the value so far, the projection to the end of the period when the
   server gives one, and the gap, with dates and currency. Say when the data is incomplete for the last
   days.
4. Do not create, change or delete a goal or an alert unless the user asks. Where they do, state what
   will change first and use the matching Mindmetrics tool with their agreement.
