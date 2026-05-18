# dyl-homelab

Private home-server apps, gateway config, operational docs, and project planning
for a small Tailscale-accessible homelab.

The goal is simple: keep the system understandable from GitHub. Repos should
answer what exists, where it runs, how it is deployed, how it is recovered, and
what is changing next.

## Start Here

| Need | Start with |
| --- | --- |
| Understand the system | [`homelab-control`](https://github.com/dyl-homelab/homelab-control) |
| Change routing or the dashboard | [`homelab-network`](https://github.com/dyl-homelab/homelab-network) |
| Manage Uptime Kuma or Pi-hole | [`homelab-services`](https://github.com/dyl-homelab/homelab-services) |
| Work on tasks and notes | [`taskbase`](https://github.com/dyl-homelab/taskbase) |
| Work on strength tracking | [`liftbase`](https://github.com/dyl-homelab/liftbase) |

## Repository Map

| Repo | Role | Source of truth |
| --- | --- | --- |
| [`homelab-control`](https://github.com/dyl-homelab/homelab-control) | Planning hub, service inventory, runbooks, decisions, and generated service-contract inventory | System map and operational truth |
| [`homelab-network`](https://github.com/dyl-homelab/homelab-network) | Caddy gateway, route fanout, Tailscale Serve entrypoint, and dashboard | Shared network edge |
| [`homelab-services`](https://github.com/dyl-homelab/homelab-services) | Uptime Kuma and Pi-hole Docker Compose lifecycle, service docs, and service contracts | Host-network service operations |
| [`taskbase`](https://github.com/dyl-homelab/taskbase) | Private task and Markdown notes app | App code, deploy workflow, and `.homelab/service.yml` |
| [`liftbase`](https://github.com/dyl-homelab/liftbase) | Private strength workout tracker | App code, deploy workflow, and `.homelab/service.yml` |

## Operating Model

- Use issues for ideas, chores, incidents, research, and planned work.
- Use pull requests for changes to apps, gateway config, docs, inventory, and runbooks.
- Keep app-owned operational facts in each app repo's `.homelab/service.yml`.
- Keep multi-service infrastructure contracts in `.homelab/services/` inside the owning repo.
- Keep shared routing and dashboard behavior in `homelab-network`.
- Keep Uptime Kuma and Pi-hole lifecycle docs in `homelab-services`.
- Keep system maps, restore notes, deploy conventions, and cross-repo planning in `homelab-control`.
- Do not commit secrets, production env files, database dumps, or raw backups.

## Maintenance Rhythm

- Review current work and open issues.
- Validate service contracts from `homelab-control`.
- Update service inventory after route, volume, deploy, or backup changes.
- Add or update a runbook after anything painful or manual.
- Record decisions when the shape of the homelab changes.
