# dyl-homelab

Personal homelab control plane, service catalog, and project tracker.

This organization collects the systems that run on the home server, the docs that explain how they fit together, and the work queue for improving them over time.

## Main Repositories

| Repo | Purpose |
| --- | --- |
| [`homelab-control`](https://github.com/dyl-homelab/homelab-control) | Planning hub, documentation, inventory, runbooks, and decisions |
| [`homelab-network`](https://github.com/dyl-homelab/homelab-network) | Gateway, shared routing, Tailscale Serve, and network entrypoint |
| [`taskbase`](https://github.com/dyl-homelab/taskbase) | Private task and notes dashboard |
| [`liftbase`](https://github.com/dyl-homelab/liftbase) | Private strength workout tracker |

## Operating Model

- Issues capture ideas, bugs, chores, and current work.
- Pull requests capture concrete changes to apps, config, docs, and runbooks.
- `homelab-control` is the map of the system and the first place to look when something changes.
- App repos own their own build, deploy, and runtime details.
- Shared infrastructure repos own cross-service routing, network, and operational conventions.

## Current Direction

Build a small GitOps-style control layer for personal infrastructure: documented, repeatable, recoverable, and easy to reason about from GitHub.
