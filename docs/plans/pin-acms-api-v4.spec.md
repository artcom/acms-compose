# Pin acms-api v4 and acms-ui v2.23.0

### Intent
- Pin the stale-tab fix release in acms-compose: acms-api `v4` in `docker-compose.yml`, acms-ui `v2.23.0` in the README install steps (artcom/acms-compose#2, part of #1).
- Tell operators that both must be upgraded together, and what the new UI needs from acms-api (`Git-Commit-Hash` header over CORS).

### Done when
- `docker-compose.yml` runs `artcom/acms-api:v4.0` (floating minor tag, like `v3.13` today) → `docker compose config` shows the new image and nothing else changed.
- README install steps use `acms-ui-v2.23.0.tar.gz` from the `v2.23.0` release (wget URL, tar file name) → the link points at an existing release asset.
- README says acms-api `v4` rejects whole-tree saves (409) from older acms-ui versions → readers know to upgrade both together.
- README says the UI reads `Git-Commit-Hash` and, for a UI on another origin, how to expose it → either `SET_CORS_HEADERS=true` on acms-api or the gateway CORS section, not both.
- Gateway CORS section still allows `PUT`, `OPTIONS`, `Content-Type` and exposes `git-commit-hash` → checked, no gateway edit needed.

### Failed when
- Any other service image tag, gateway file, `ui/config.json` or `.env` example changes → out of scope.
- The README suggests enabling both `SET_CORS_HEADERS=true` and the gateway CORS section → duplicate `Access-Control-*` headers.
- The default same-origin setup (UI behind the gateway) needs new configuration to keep working → it must not.
- The README names a tag or asset that does not exist.

### Limits
- Only `docker-compose.yml` and `README.md` change. No tests, no deployment, no contact with real hosts.
- Same-origin default stays as is: `SET_CORS_HEADERS` is not added to `docker-compose.yml` (not set today, not needed behind the gateway).
- The unrelated README typo (`docker-compose-gateway.yml` in the basic-auth command) is not touched.
- Tag convention: floating minor tag (`v4.0`), as for `acms-assets:v1.5` and `acms-config:v1.10`.
- Not verified: Image `artcom/acms-api:v4.0` / `v4.0.0`: the tag build runs in an external pipeline (the GitHub workflow only triggers it, and succeeded). Docker Hub listed no `v4*` tags at the time of writing, so the image is not confirmed.
- Verified: the acms-ui `v2.23.0` release asset `acms-ui-v2.23.0.tar.gz` exists (`gh release view`).
- Not verified: A real `docker compose up` run (acceptance criterion of the issue) is out of scope.

### Touches
- [acms-compose: docker-compose.yml](../../docker-compose.yml) – `acms-api` image `v3.13` → `v4.0`
- [acms-compose: README.md](../../README.md) – UI version and link, `v4` upgrade note, CORS / `Git-Commit-Hash` note

### Affects
- [acms-compose: gateway/nginx.conf](../../gateway/nginx.conf) – commented CORS section: allows `PUT`, `OPTIONS`, `content-type`, exposes `git-commit-hash` → keeps working unchanged
- [acms-compose: gateway/locations/services/acms-api.conf](../../gateway/locations/services/acms-api.conf) – plain `proxy_pass`, no method or header filter → keeps working unchanged (the basic-auth variant is the same)
- [acms-compose: ui/config.json](../../ui/config.json) – UI points at the gateway path → keeps working unchanged
- [acms-api: src/index.js](https://github.com/artcom/acms-api/blob/v4.0.0/src/index.js) – `SET_CORS_HEADERS=true` enables `cors` with exposed `Git-Commit-Hash` → keeps working unchanged

### Load
- none
