# Plan: pin acms-api v4 and acms-ui v2.23.0

## Context and goal
- Ticket: artcom/acms-compose#2 (part of #1); spec: `pin-acms-api-v4.spec.md`.
- Pin acms-api `v4.0` and acms-ui `v2.23.0`; document the upgrade-together rule and CORS.
- No CLAUDE.md or `.claude/rules/` in the worktree; no extra constraints.
- Only `docker-compose.yml` and `README.md` change.

## Acceptance criteria
1. `docker compose config` shows `artcom/acms-api:v4.0`; the other images stay `acms-assets:v1.5`, `acms-config:v1.10`.
2. `git diff` touches only `docker-compose.yml` and `README.md`.
3. README wget URL and tar file name use `v2.23.0` / `acms-ui-v2.23.0.tar.gz`; no `2.17.8` remains.
4. README says acms-api `v4` rejects whole-tree saves (409) from older acms-ui; upgrade both together.
5. README says the UI reads `Git-Commit-Hash`; cross-origin UI needs `SET_CORS_HEADERS=true` on acms-api OR the gateway CORS section, never both.
6. README never recommends enabling both CORS options.
7. `gateway/nginx.conf` CORS block unchanged and still allows `PUT`, `OPTIONS`, `content-type`, and exposes `git-commit-hash`.
8. `SET_CORS_HEADERS` is not added to `docker-compose.yml`; the same-origin default needs no new config.
9. The `docker-compose-gateway.yml` typo in the basic-auth command is untouched.

## Design: exact edits
- `docker-compose.yml:5`
  - `image: artcom/acms-api:v3.13` becomes `image: artcom/acms-api:v4.0`.
- `README.md:25`
  - `wget https://github.com/artcom/acms-ui/releases/download/v2.23.0/acms-ui-v2.23.0.tar.gz`
- `README.md:27`
  - `tar -xvzf acms-ui-v2.23.0.tar.gz -C ui`
- `README.md`, after the config.json block (line 36), add under "Install the ACMS UI web page":
  - `**Upgrade note:** acms-api v4 rejects whole-tree saves (HTTP 409) from older acms-ui versions. Upgrade acms-api (v4) and acms-ui (v2.23.0 or newer) together.`
- `README.md:90-92`, "CORS" section: keep the existing bullet and add:
  - `- the ACMS UI reads the `Git-Commit-Hash` response header of acms-api; behind the gateway (same origin) nothing is needed`
  - `- if the UI is served from another origin, expose the header in exactly one place:`
  - `  - either set `SET_CORS_HEADERS=true` in the `acms-api` environment`
  - `  - or uncomment the `CORS` section in `gateway/nginx.conf``
  - `- never use both, this sends duplicate `Access-Control-*` headers`
  - Reword the existing bullet to "alternatively to `SET_CORS_HEADERS=true`, uncomment..." so it does not read as unconditional.

## Implementation steps
1. Edit the image tag in `docker-compose.yml:5`.
2. Edit the UI version in `README.md:25` and `README.md:27`.
3. Add the upgrade note under the UI install section.
4. Rewrite the CORS section in `README.md`.
5. Run the manual checks below.

## Manual verification (no real hosts, no `up`)
- `docker compose config`: only the acms-api image differs; compare with the pre-change output.
- `docker compose --env-file .env.http.example -f docker-compose.yml -f docker-compose-gateway-http.yml config`: still valid.
- `git diff --stat`: exactly two files.
- `grep -n "2.17.8\|v3.13" README.md docker-compose.yml`: no hits.
- `gh release view v2.23.0 -R artcom/acms-ui`: asset `acms-ui-v2.23.0.tar.gz` listed.
- Read the README CORS text: both options are presented as alternatives.

## Risks and open questions
- Risk: `artcom/acms-api:v4.0` is unconfirmed on Docker Hub; the external pipeline may not have published it.
  - A pull would fail until it exists; do not run one here.
- Open questions: none.
