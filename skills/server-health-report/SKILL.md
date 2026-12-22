---
name: server-health-report
description: Gives a read-only health report for the user's NodeHelix servers, covering status, CPU, memory and disk use, firewall exposure, snapshots and expiry dates. Use when the user asks how their servers are doing, what needs attention, whether a server is close to its limits, or when it expires. Never changes anything.
---

# Server health report

Use read tools only. Do not start, stop, renew, resize or delete anything in this skill.

1. Call `get_workspace_overview` to list the servers.
2. For each server call `get_budget_vps_details` with `include_monitoring: true`, or `get_premium_vps_details` with `include_metrics: true`.
3. Report one row per server, with the most urgent first:

| Server | Status | CPU | Memory | Disk | Expires | Needs attention |
|---|---|---|---|---|---|---|

Flag these:

- Server stopped, or expiring within 7 days
- Disk above 80 percent, or memory above 90 percent over the period returned
- SSH, database or cache ports open to `0.0.0.0/0`
- No snapshot, or only an old one

Write "no data" when a metric is missing. Do not guess a value. Give the time range the numbers cover.

End with at most three suggested actions. Carry one out only if the user asks for it, and show the price first for anything that costs money.
