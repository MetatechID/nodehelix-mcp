---
name: align-firewall-with-repo
description: Compares the firewall of a NodeHelix server with the ports the current repository really publishes, then lists ports to open and ports to close. Use when the user asks which ports to open, why a deployed app cannot be reached, whether a database is exposed, or to review firewall rules against docker-compose or nginx config. Changes rules only after approval.
---

# Align the firewall with the repository

## 1. List the ports the project publishes

Read `docker-compose*.yml`, `compose*.yml`, `Dockerfile`, and nginx, Caddy or Traefik config. Sort each port into one group and cite its file:

- **Public:** meant for visitors, usually 80 and 443.
- **Admin:** SSH and dashboards. Should be limited to known addresses.
- **Private:** databases, caches, queues, internal APIs. Should not be reachable from the internet.

`EXPOSE` alone does not publish a port. A compose entry such as `127.0.0.1:5432:5432` is already private.

## 2. Read the current rules

Find the server with `list_budget_vps` or `list_premium_vps`. If several match, ask which one. Then call `get_budget_vps_details` or `get_premium_vps_details` and read the firewall rules.

## 3. Show the difference

| Port | In the repository | In the firewall | Suggestion |
|---|---|---|---|

List private ports open to `0.0.0.0/0` first. Say when a rule has no matching service in the repository: it may belong to something else on the server, so ask instead of assuming.

## 4. Change rules after approval

Show the exact rules to add and remove, and wait for a yes.

- Add with `add_firewall_rule`, remove with `delete_firewall_rule`. Use `product: nodelight` for a Budget VPS and `product: corehelix` for a Premium VPS.
- Copy the rule to remove exactly as the server returned it.
- Do not remove or narrow the SSH rule unless the user confirms they have another way in. Add the new SSH rule before removing the old one.

Read the details again afterwards and report the rules that are now active.
