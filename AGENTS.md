# Vibes Group deploy

Docker Compose and Caddy deployment for apps on one server through reusable GitHub Actions workflows.

Add a rule here only when an agent makes a mistake on clean code and a better name, type,
structure, lint rule, hook or test cannot prevent it. Don't repeat what the code, manifests
or `README.md` already say.

## Documentation

- Keep `README.md` short. Introduce the project, point to requirements and ADRs, and cover what
  the code and manifests don't show, such as external services, environment variables and deployment.
- Keep each fact in one place and link to it elsewhere. Update docs in the same commit as the behavior.
- Document the current state. Keep plans, history, TODOs on shipped features, model names and
  personal tools or workflows out of project docs.

## Code and dependencies

- Ask before adding fields, values or behavior outside the requirements or specs.
- Check built-ins and installed packages first. Pin versions exactly, container images by digest
  and GitHub Actions by commit SHA.
- Adopt releases at least 7 days old, including transitive dependencies. Use younger releases
  only to fix an actively exploited vulnerability or with explicit owner approval.

## Security and git

- Treat the repository, commits, issues and PRs as visible beyond you. Keep secrets, `.env`
  contents, credentials, personal data, private notes, dotfiles and agent config out of them.
  Use `~` or relative paths for home paths and placeholders or env config for real hosts,
  IP addresses and domains.
- Use English for code, docs and commits. Follow conventional commits (`feat:`, `fix:`,
  `docs:`, `refactor:`, `chore:`).

## Deploy model

- Use `apps/<app>/compose.yml` for app stacks and `caddy/` for the reverse proxy.
  Changes under `caddy/` trigger the Caddy deployment workflow.
- App repos write the host's `.env` with `.github/actions/write-env`. The reusable `deploy.yml`
  installs the Compose file, pulls images, starts services and waits for health.
  Use `deploy-static.yml` to publish a static SPA.
- This repo deploys onto an existing host with the external network `vibes_net`, `/opt/vibes`
  and `/usr/local/sbin/vibes-reboot-if-idle`. Caddy rollout uses the guard to avoid interrupting
  calls. Each site imports optional host-local additions from `/etc/vibes/caddy.d/<site>/*.caddy`.

## App contract

- For the reusable app workflow, define the main Compose service as `<app>-app`, give it a
  healthcheck, attach it to the external `vibes_net` network and require `${IMAGE_TAG:?...}`
  for the app image tag.
- Add a site in `caddy/Caddyfile` using `{$<APP>_HOST}` and proxy to `<app>-app:8080`. Set the
  public domain in the `<APP>_HOST` organization secret scoped to the deploy and app repos.
- In the app repo, run `build`, then `write-env` with the shared action, then `deploy` with the
  reusable workflow.

## Server ops

Roll back an app by rebuilding and deploying an earlier ref.

```sh
gh workflow run <build-workflow>.yml --ref <old-sha-or-tag> --repo vibes-group/<app>
```
