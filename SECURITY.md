# Security Policy

This organization contains private homelab systems and operational notes.

## Expectations

- Do not commit secrets, production `.env` files, database dumps, raw backups,
  private keys, tokens, cookies, or session files.
- Document secret names and file locations without documenting secret values.
- Keep production secrets outside repositories.
- Treat tailnet hostnames, routes, server paths, volume names, and backup paths
  as operational context rather than credentials.
- Prefer pull requests for changes that affect routes, deploys, secrets,
  volumes, backups, or restore behavior.

## If A Secret Is Exposed

1. Remove the secret from the affected repo.
2. Rotate the secret at the source.
3. Update the relevant runbook or issue with the mitigation, without including
   the secret value.
4. Check backup, deploy, and service-contract docs for stale references.

## Reporting

This is a personal homelab organization. Open a private issue or use the
existing personal contact path for anything sensitive.
