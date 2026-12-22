---
name: plan-server-from-repo
description: Works out what server the current repository needs (runtime, memory, disk, public ports) from its own files, then matches it to a live NodeHelix VPS plan and shows the price. Use when the user asks where or how to host this project, what size of VPS it needs, or to deploy it to NodeHelix. Creates a server only after the user approves the exact plan and price.
---

# Plan a server from the repository

Steps 1 and 2 need no NodeHelix account. Stop after step 2 if the user only wants to know what the project needs.

## 1. Read the repository

Look for these, and note the file and line behind every conclusion:

| Need | Where to look |
|---|---|
| Services | `docker-compose*.yml`, `compose*.yml`, `Dockerfile`, `Procfile` |
| Runtime and version | `package.json` engines, `.nvmrc`, `pyproject.toml`, `go.mod`, `Gemfile`, `composer.json` |
| Memory limits | `mem_limit`, `deploy.resources`, `--max-old-space-size`, worker counts |
| Public ports | published `ports:`, `EXPOSE`, reverse proxy config |
| Data that must survive | volumes, database services, upload folders |
| Settings to supply | `.env.example` (names only) |

Never open `.env` or other secret files, and never send file contents to NodeHelix.

## 2. Tell the user what the project needs

Give a short table: services, minimum memory, disk, public ports, and what must be backed up. Cite the file for each row. Mark anything you estimated as an estimate. Databases and caches should stay private unless the repository shows a reason to publish them.

## 3. Match a live plan

1. Ask which region is closest to the users if they have not said. `list_regions` has the choices.
2. Call `list_budget_vps_plans` for that region and pick the smallest plan that fits, plus the next size up.
3. Call `list_budget_vps_blueprints` for the system image. If the project uses Docker, prefer an image that already has it.
4. Call `get_wallet_balance`.

Use only prices these tools return. Do not quote prices from memory.

## 4. Get approval before spending

Creating a server charges the user's prepaid balance. Show the plan, region, image, server name, number of months and total price, then wait for a clear yes to those details. An earlier "deploy it" is not approval of a price the user has not seen. If the balance is too low, say so and point to https://nodehelix.io/dashboard/billing.

## 5. Create the server

1. Find the user's key with `list_ssh_keys` (`type: nodelight`). If there is none, offer to register their **public** key with `import_ssh_public_key`. Never read or upload a private key.
2. Call `deploy_budget_vps` with the approved values and an `idempotency_key`. If the call fails or times out, check `list_budget_vps` before trying again.
3. Call `get_budget_vps_details` and report the address and status it returns.
4. Write the remaining steps for this repository (copy the code, set the variables from `.env.example`, start the services). Let the user run them, or run them only when asked.

To open the public ports, use the `align-firewall-with-repo` skill.
