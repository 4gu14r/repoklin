# Kripta

Kripta is a Kotlin Multiplatform password and personal-data vault. The root
repository coordinates the frontend and backend as Git submodules.

## Repository layout

| Path | Repository | Purpose |
| --- | --- | --- |
| `appfront/` | `repoklin/appfront` | Compose Multiplatform client |
| `srvback/` | `repoklin/srvback` | Spring Boot API, Firebase Authentication verification and Firestore persistence |
| `docker-compose.yaml` | `4gu14r/repoklin` | Local orchestration for API and web client |

## Architecture

- Google through Firebase Authentication is the only account login.
- The client sends Firebase ID tokens directly to Spring Boot as Bearer tokens.
- Spring Boot verifies ID tokens with Firebase Admin SDK and uses Firebase UID for ownership.
- Cloud Firestore is the persistence layer; PostgreSQL/JPA are not used.
- The client must encrypt sensitive vault fields before they leave the device. The API stores opaque ciphertext only.
- Production client targets are Android, iOS, JavaScript and Wasm. Desktop JVM is experimental and excluded from production support until a production Firebase App Check attestation provider is available.
- Firestore Admin SDK bypasses Firestore Security Rules, so backend authorization and least-privilege IAM are required.

## Clone and initialize submodules

```sh
git clone --recurse-submodules https://github.com/4gu14r/repoklin.git
cd repoklin
```

For an existing clone:

```sh
git submodule update --init --recursive
git submodule status
```

Each submodule is an independent Git repository. Merge its PR first, then update
the root repository's recorded submodule commit:

```sh
git -C appfront fetch origin
git -C srvback fetch origin
git -C appfront checkout --detach <merged-appfront-commit>
git -C srvback checkout --detach <merged-srvback-commit>
git add appfront srvback
git commit -m "Update application submodules"
```

Do not copy submodule contents into the root repository or change canonical
URLs in `.gitmodules`.

## Firebase setup

1. Create/select the Firebase project and enable Google in Authentication.
2. Create the Firestore database.
3. Configure the backend runtime identity with least-privilege Firestore access.
4. Keep service-account credentials outside Git and outside frontend assets.
5. Configure authorized domains for the web client.
6. Deploy the deny-by-default client rules with `firebase deploy --only firestore:rules`.
7. Set the correct Firebase project ID and database ID in the local environment.

For local backend development, Application Default Credentials are preferred:

```sh
gcloud auth application-default login
gcloud config set project "$FIREBASE_PROJECT_ID"
```

For Docker Compose, set `GOOGLE_APPLICATION_CREDENTIALS_HOST` to the absolute
path of a local service-account JSON file. Mount it read-only; never commit it.
A dedicated local development service account is preferable to production
credentials.

## Run with Docker Compose

Requirements: Docker Engine, Docker Compose plugin, Firebase project, and
credentials configured as described above.

```sh
cp .env.example .env
# Edit .env and set Firebase project, credential path and allowed origins.
docker compose config
docker compose up --build -d
```

The web client is served at <http://localhost>. The Nginx container proxies
same-origin `/api/*` requests to the backend service, so browsers do not need
to call a hard-coded `localhost:8080` URL. Set `FRONTEND_API_URL` only when
the browser must call an external API origin directly; that origin must allow
the configured CORS origin. Set `APP_CHECK_RECAPTCHA_SITE_KEY` to the public
reCAPTCHA v3 site key registered for this Web app in Firebase App Check. The
key is generated into `runtime-config.js` at container startup; it is not a
secret. The API health endpoint remains
<http://localhost:8080/actuator/health>.

App Check is enabled by default in the Compose configuration. Register the
actual Android, iOS and Web apps/providers in Firebase App Check and set the
real Web reCAPTCHA site key before release. For local Firebase Emulator
development only, set `FIRESTORE_EMULATOR_HOST` and/or
`FIREBASE_AUTH_EMULATOR_HOST` to loopback addresses and explicitly set
`FIREBASE_APP_CHECK_EMULATOR_BYPASS_ENABLED=true`. The backend accepts this
bypass only for `localhost`, `127.0.0.1` or `::1`; remote, malformed or
mixed emulator endpoints still require App Check. Keep the bypass flag
`false`, keep App Check enabled, and leave emulator hosts unset in production.

Compose uses a dedicated bridge subnet with stable container addresses so the
backend can trust only the frontend Nginx proxy for `X-Forwarded-For`. The
default proxy address is `172.30.250.2`, and the backend trusts only
`172.30.250.2/32`; it does not trust the whole Docker subnet. When this subnet
conflicts with a VPN or local network, change `DOCKER_NETWORK_SUBNET`,
`APPFRONT_PROXY_IP`, `BACKEND_CONTAINER_IP`, and `TRUSTED_PROXY_CIDRS`
together in `.env`. Keep `TRUSTED_PROXY_CIDRS` restricted to the exact proxy
address (a `/32` for IPv4 or `/128` for IPv6), never the complete bridge range.

Useful commands:

```sh
docker compose ps
docker compose logs -f srvback
docker compose down
```

There is no PostgreSQL service or persistent SQL volume.

## Tests

Run backend tests from `srvback/`:

```sh
./gradlew test
```

Run frontend tests/builds from `appfront/` using the tasks documented in its
README. Integration tests should use Firebase Authentication and Firestore
Emulators, never production credentials.

## Migration from PostgreSQL

See [docs/FIRESTORE_MIGRATION.md](docs/FIRESTORE_MIGRATION.md) before
switching an existing deployment. The guide requires a database backup and
client-side CSV export/import; the old PostgreSQL volume must not be deleted
until the encrypted Firestore vault has been verified.

## Security and limitations

The client encrypts sensitive vault records locally with AES-256-GCM
before they reach the API or Firestore. The backend stores ciphertext and
approved metadata only; it does not receive the vault data key. Trusted-device
pairing transfers encrypted key material through a short-lived, single-use
flow. Legacy plaintext exports are not automatically encrypted backups:
migration is an explicit client-side process, and the original export must be
protected until migration is verified.

The source implementation and repository CI cover encryption, key transfer,
encrypted backup/restore, legacy migration, UID authorization, App Check
boundaries, CORS, rate limiting, and Docker integration. Production readiness
still depends on real Firebase IAM/App Check configuration, production edge
rate limits, device/browser smoke tests, biometric policy decisions, and
migration/rollback validation. Do not treat a passing build as evidence that
those deployment gates have been completed.

Never commit `.env`, service-account files, OAuth client secrets, vault
exports, ID tokens, passwords, seed phrases, or user data.
