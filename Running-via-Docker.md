# Running via Docker

ITEMS ships as one Docker image per service, published to
[Docker Hub](https://hub.docker.com/r/swatkat1977/items):

- `swatkat1977/items:items_identity_svc-<tag>`
- `swatkat1977/items:items_cms_svc-<tag>`
- `swatkat1977/items:items_gateway_svc-<tag>`
- `swatkat1977/items:items_web_portal_svc-<tag>`

## Tags

- `NIGHTLY` - built every night from `main`. Development builds only.
- Release tags (e.g. `0.3.0`) - use these for anything other than development.

<!-- TODO(Paul): confirm the exact release tag format that gets pushed to Docker Hub (the workflow takes it as an input). -->

## Start everything with Docker Compose

1. Clone the repository (or download the compose file, `configs/` and `databases/` from a release).
2. Edit `.env`:
   - Set each `*_DOCKER_TAG` to the release you want (the default is `NIGHTLY`).
   - Set `GENERAL_API_SIGNING_SECRET` to your own long random value.
3. Make sure the config and database files named in `.env` exist
   (`configs/*.cfg`, `databases/items_identity.LATEST.db`,
   `databases/items_cms.LATEST.db`).
4. Start:

```bash
docker compose up -d
```

| Service | Port |
|---|---|
| Identity | 5050 |
| CMS | 6050 |
| Gateway | 7050 |
| Web Portal | 8000 |

Open the portal at `http://localhost:8000`.

To stop: `docker compose down`.

## Building the images yourself

```bash
./scripts/createDockerIdentity.sh <tag>
./scripts/createDockerCMS.sh <tag>
./scripts/createDockerGateway.sh <tag>
```

Or build directly from the Dockerfiles in `docker/`.

<!-- TODO(Swatkat1977): there is no createDockerWebPortal script - add one or document the docker build command for docker/Dockerfile.web_portal_svc. -->

## Security notes

- Change `GENERAL_API_SIGNING_SECRET` and the default admin password before exposing ITEMS beyond your own machine.
- ITEMS is Alpha software and is not production ready.
