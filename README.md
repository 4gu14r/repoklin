# Kripta

Kripta is a Kotlin Multiplatform password and personal-data vault. The root
repository coordinates the frontend and backend, which are maintained as Git
submodules.

## Repository layout

| Path | Repository | Purpose |
| --- | --- | --- |
| `appfront/` | `repoklin/appfront` | Compose Multiplatform client (web, Android, iOS, desktop) |
| `srvback/` | `repoklin/srvback` | Spring Boot API, PostgreSQL persistence, and Firebase token validation |
| `docker-compose.yaml` | `4gu14r/repoklin` | Local orchestration for PostgreSQL, API, and web client |

### Clone and initialize submodules

Clone the root repository with its submodules:

```sh
git clone --recurse-submodules https://github.com/4gu14r/repoklin.git
cd repoklin
```

For an existing clone:

```sh
git submodule update --init --recursive
git submodule status
```

Each submodule is a separate Git repository. Make and commit frontend or
backend changes inside the corresponding directory, push them and merge their
pull requests first. Then update the root repository's recorded submodule
commit:

```sh
git -C appfront fetch origin
git -C srvback fetch origin
git -C appfront checkout --detach <merged-appfront-commit>
git -C srvback checkout --detach <merged-srvback-commit>
git add appfront srvback
git commit -m "Update application submodules"
```

The root `.gitmodules` file contains the canonical submodule URLs. Do not copy
the contents of a submodule into the root repository or change its URL to a
local path. A root commit records only the submodule commit IDs, not the
submodule files themselves.

## Run with Docker

Requirements: Docker Engine and the Docker Compose plugin. Port 80 must be
available for the web app; the API uses port 8080.

```sh
cp .env.example .env
```

For local development, replace `POSTGRES_PASSWORD`,
`SPRING_DATASOURCE_PASSWORD`, and `JWT_SECRET` in `.env`. Generate a JWT key
with:

```sh
openssl rand -base64 32
```

Use generated secrets locally and in deployment; never commit `.env`.

Enable the Google provider in Firebase Console under Authentication, and add
`localhost` (and the deployed web hostname, if applicable) to the authorized
domains. Set `FIREBASE_WEB_API_KEY` in `.env` to your Firebase project's web
API key; the backend uses it to validate Firebase ID tokens. The checked-in
`firebase-applet-config.json` is a template and intentionally contains no API
key.

Build and start all services:

```sh
docker compose up --build -d
```

Open the app at <http://localhost>. The API health endpoint is
<http://localhost:8080/actuator/health>.

Useful commands:

```sh
docker compose logs -f
docker compose ps
docker compose down
```

`docker compose down` stops and removes the containers but keeps the named
PostgreSQL volume. Do not use `docker compose down -v` unless you intend to
delete local database data.

## Run the projects individually

See [`appfront/README.md`](appfront/README.md) for client build/run tasks and
[`srvback/README.md`](srvback/README.md) for API configuration, endpoints, and
tests.

## Configuration and sensitive data

`.env.example` contains local-development values; copy it to `.env` and
replace development passwords and the JWT key. The Firebase web API key is a
public client identifier, not a server secret; restrict its use in Google
Cloud/Firebase settings. Never commit credentials, private tokens, user
exports, or personal data.

CSV files containing account or personal information are intentionally not
stored in this repository. Use synthetic data for examples and tests.
