# ACMS Compose

ACMS is a simple, modular, headless CMS.

It is centered around JSON files which contain the content including asset links as well as templates defining the content structure. It is composed of four modules:

| Module      | Task                                     | Github                                               |
| :---------- | :--------------------------------------- | :--------------------------------------------------- |
| ACMS Config | git repository to store JSON files       | [acms-config](https://github.com/artcom/acms-config) |
| ACMS API    | HTTP methods to modify JSON files        | [acms-api](https://github.com/artcom/acms-api)       |
| ACMS Assets | Webdav asset server to store media files | [acms-assets](https://github.com/artcom/acms-assets) |
| ACMS UI     | Webapp to edit ACMS content with a UI    | [acms-ui](https://github.com/artcom/acms-ui)         |

This repository provides [docker-compose](./docker-compose.yml) files to setup the ACMS. It orchestrates the services above in containers as well as an optional `gateway` to access them.

## Requirements

- [docker](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04) (>= 24.0.6)
- [docker compose CLI plugin](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-22-04) (>= 2.23.0)

## Install the ACMS UI web page

- download the UI static files inside the `acms-compose` folder
  ```bash
  wget https://github.com/artcom/acms-ui/releases/download/v2.23.1/acms-ui-v2.23.1.tar.gz
  mkdir ui
  tar -xvzf acms-ui-v2.23.1.tar.gz -C ui
  ```
- edit the `ui/config.json` file
  ```json
  {
    "acmsAssetsUri": "https://<hostname>/services/acms-assets",
    "acmsApiUri": "https://<hostname>/services/acms-api",
    "acmsConfigPath": "acmsConfig"
  }
  ```
- **Upgrade note:** acms-api v4 rejects whole-tree saves (HTTP 409) that name a branch instead of a commit hash, which acms-ui before v2.23.0 does. Upgrade acms-api (v4) and acms-ui (v2.23.0 or newer) together.
- **Upgrade note (acms-api v4.1, acms-ui v2.23.1):** acms-api v4.1 answers a real merge conflict with HTTP 409 (was 500), an unknown branch or commit with 404, and an unknown `updateBranch` with 400. Clients that treat 500 as a conflict or an unknown ref must handle these codes. acms-ui v2.23.1 handles the 409; acms-ui v2.23.0 shows only a generic error on a real conflict. Upgrade both together.
- **Upgrade note (acms-config v2, default branch `main`):** the content repository's default branch is now `main` instead of `master`, as in acms-ui v2.23.0 and newer. A new install starts on `main`. An existing install keeps its data in the `config` volume, and the new `acms-config` image renames the branch `master` to `main` when it starts. Before you upgrade:
  - make sure the content repository has only one branch, because the image renames the first branch in alphabetical order
  - change every client that reads from acms-api with the branch name `master` to `main`; acms-api requests without `updateBranch` still default to `master` and fail on a repository that only has `main`
  - update existing local clones of the config repository, otherwise `git pull` fails and `git push` creates a new `master` branch on the server:
    ```bash
    git fetch origin
    git branch -m master main
    git branch -u origin/main main
    ```

## Start Services

### HTTP Gateway

- edit the `.env.http.example` file
- deploy with

```bash
docker compose --env-file .env.http.example -f docker-compose.yml -f docker-compose-gateway-http.yml up
```

- browse to the ACMS UI: `http://127.0.0.1`

### HTTPS Gateway

- create an [SSL certificate and key](https://letsencrypt.org/docs/certificates-for-localhost)

```bash
openssl req -x509 -out localhost.crt -keyout localhost.key \
  -newkey rsa:2048 -nodes -sha256 \
  -subj '/CN=localhost' -extensions EXT -config <( \
   printf "[dn]\nCN=localhost\n[req]\ndistinguished_name = dn\n[EXT]\nsubjectAltName=DNS:localhost\nkeyUsage=digitalSignature\nextendedKeyUsage=serverAuth")
```

- create a `dhparam.pem` file
  ```bash
  openssl dhparam -out dhparam.pem 2048
  ```
- update the `.env.https.example` file
- deploy with

```bash
docker compose --env-file .env.https.example -f docker-compose.yml -f docker-compose-gateway-https.yml up
```

- browse to the ACMS UI: `https://localhost`

### Basic Authentication

- create a `.htpasswd` file

```bash
htpasswd -c .htpasswd username
```

- edit the `AUTH_FILE` variable in `.env.https.example`
- deploy with

```bash
docker compose --env-file .env.https.example -f docker-compose.yml -f docker-compose-gateway.yml -f docker-compose-gateway-basic-auth.yml up
```

## CORS

- the ACMS UI reads the `Git-Commit-Hash` response header of acms-api; behind the gateway (same origin) nothing is needed
- if the UI is served from another origin, expose the header in exactly one place:
  - either set `SET_CORS_HEADERS=true` in the `acms-api` environment
  - or uncomment the `CORS` section in `gateway/nginx.conf` (HTTP gateway only)
- behind the HTTPS gateway, including basic auth, the `CORS` section in `nginx.conf` has no effect, because its server block sets its own `add_header` and nginx does not inherit http-level `add_header` into it; use `SET_CORS_HEADERS=true` there
- never use both, this sends duplicate `Access-Control-*` headers

## Edit Content

The content repository will be setup with some sample data. To modify the content structure you can clone the config repository:

if you're usting http
```bash
git clone http://localhost/services/acms-config
```

if you're using https
```bash
git clone https://localhost/services/acms-config
```

- Edit the template/content files according to the [documentation](https://github.com/artcom/acms-ui)
- Commit and push your changes
- Reload the ACMS UI

## Troubleshooting

- use the `--force-recreate` flag when any configurations in `gateway` have changed
