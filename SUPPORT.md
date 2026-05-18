# Support

Start with [`homelab-control`](https://github.com/dyl-homelab/homelab-control)
for system maps, service inventory, runbooks, decisions, and current work.

## Where Work Belongs

| Work | Repo |
| --- | --- |
| System inventory, runbooks, decisions, cross-repo planning | `homelab-control` |
| Gateway, dashboard, Caddy routes, Tailscale Serve | `homelab-network` |
| Uptime Kuma, Pi-hole, and host-network service Compose lifecycle | `homelab-services` |
| Task and notes app behavior | `taskbase` |
| Strength tracker behavior | `liftbase` |

## Triage Rules

- Use issues for ideas, tasks, incidents, and follow-up work.
- Use PRs for concrete changes.
- When app runtime facts change, update the app's `.homelab/service.yml`.
- When multi-container infrastructure service facts change, update `.homelab/services/` in the owning repo.
- When routes change, update `homelab-network` and the control-plane inventory.
- When data, backup, or restore behavior changes, update the relevant runbook.
