# Environment Variables

All environment variables are reachable from `cosmonaut_app/config.py`. They are
loaded via `python-dotenv` and validated at startup with a strict `getenv()`
wrapper that raises `ValueError` on any missing variable.

The service-level half (Postgres, Redis, object storage, Flask) is read and
validated by **`cosmo_ecosystem.config`** and re-exported from `cosmonaut_app.config`,
so consumers keep a single import site. Only cosmonaut's own variables (email,
tileserver, Overpass, Docker UID/GID) are read here.

**Consequence: the framework owns those names.** `cosmo_ecosystem.config` uses
`POSTGRES_DB` and `FLASK_DEBUG`; cosmonaut used `POSTGRES_NAME` and `DEBUG` before
the integration. The python-level name `DEBUG` is unchanged — the framework
derives it (`DEBUG = getenv("FLASK_DEBUG") == "1"`). The python-level name for the
port is now `PORT`, not `FLASK_PORT` (the env var is still `FLASK_PORT`).

---

## Environment Files

| File | Purpose |
|------|---------|
| `.env` | Active file read by the app (symlinked or copied from a variant below) |
| `env_dev_mock` | Local dev with mocked services (local object storage, localhost) |
| `env_test` / `env_test_local` | Test environments (containerized vs localhost) |
| `env_dev_prod` | Dev against real staging services (needs secrets from `env_dev_prod_priv`) |
| `env_prod` | Production reference (secrets injected at deployment time) |
| `env_dev_prod_priv` | **Real credentials** — see [Secrets](#secrets) |

---

## Variable Categories

Grouped by service. The full list lives in `config.env_vars`.

- **Web / App**: `WEB_WORK_DIR`, `FLASK_PORT`, `FLASK_DEBUG`, `GUNICORN`, `WEB_OUTSIDE_URL`
- **PostgreSQL**: `POSTGRES_DB`, `POSTGRES_HOST_NAME`, `POSTGRES_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`
- **Redis / Celery**: `REDIS_HOST`, `REDIS_PORT`, `REDIS_DB`, `REDIS_PASSWORD`
- **Object Storage (S3)**: `OBJECT_STORAGE_ACCESS_KEY`, `OBJECT_STORAGE_SECRET_KEY`, `OBJECT_STORAGE_HOST`, `OBJECT_STORAGE_BUCKET`, `OBJECT_STORAGE_REMOTE_NAME`
- **Compose only, not read by `config.py`**: `POSTGRES_HOST_PORT`, `REDIS_HOST_PORT`, `OBJECT_STORAGE_HOST_PORT`, `OBJECT_STORAGE_CONSOLE_HOST_PORT`, `TILESERVER_HOST_PORT` (defaults in `docker-compose.yml`)
- **Tileserver**: `TILESERVER_URL`
- **Overpass**: `OVERPASS_URL` (full `…/api/interpreter` URL; see [osm-backend](../knowledge/systems/osm-backend.md))
- **Email**: `MAINTAINER_EMAIL`, `EMAIL_SERVER`, `EMAIL_PORT`, `EMAIL_USERNAME`, `EMAIL_PASSWORD`, `EMAIL_SENDER`
- **Docker**: `DOCKER_UID`, `DOCKER_GID`

---

## How Config Loading Works

1. `cosmo_ecosystem.config` calls `load_dotenv(find_dotenv(usecwd=True))` at import
   time. **It searches upward from the process CWD, not from next to `config.py`**
   (the framework lives in site-packages). Every entry point — `dev_up.sh`,
   `run_pytest.sh`, gunicorn, the celery worker, the deployment manifests — must
   therefore start from the repo root, or the `.env` is not found.
2. The custom `getenv()` wrapper calls `os.getenv()` and raises `ValueError` if
   the variable is missing.
3. All values are stored as **module-level constants** — import them from
   `cosmonaut_app.config`, whether the framework or cosmonaut reads them.
4. `config.env_vars` is `cosmo_ecosystem.config.env_vars + cosmonaut's own` and
   enumerates every required variable. Tests use this list to validate
   completeness across all env files.
5. `WEB_WORK_DIR` is the one value cosmonaut deliberately does **not** take
   verbatim from the framework: it is `os.path.abspath`-resolved here, because
   Flask's `send_from_directory` resolves a relative directory against
   `app.root_path` (= `cosmonaut_app/`) rather than the CWD, which would 404 every
   job picture. The comment in `config.py` records this.

---

## Docker

How env vars reach containers (see `docker-compose.yml`):

- **App and worker containers**: `env_file: .env` passes all variables from the
  active `.env` file.
- **Postgres and object storage**: `environment:` block with `${VAR}` interpolation maps
  project variables to the service's expected names (e.g.
  `RUSTFS_ACCESS_KEY: ${OBJECT_STORAGE_ACCESS_KEY}`).
- **Production Dockerfiles** (`docker/prod.Dockerfile`, `docker/worker.Dockerfile`):
  `COPY env_prod .env` bakes non-secret vars into the image; the CMD sources
  `.env` before starting the process.
- **`DOCKER_UID` / `DOCKER_GID`**: Used in `docker-compose.yml` via
  `user: "${DOCKER_UID}:${DOCKER_GID}"` for file permission mapping. The scripts
  that start the app and worker containers source `set_docker_user.sh`, which
  exports the host user's IDs (rootful Docker) or `0:0` (rootless Docker, where
  container root is the host user). The exported values override the env file's
  `1000`, so the bind-mounted source stays writable on either setup. The env file
  values remain for CI and for `docker compose` run by hand.

---

## Production Deployment (Kubernetes)

- `deployment/ufz/prod/values.yaml` injects env vars via `environmentVariables`
  on both frontend and worker pods.
- Secrets (`EMAIL_PASSWORD`, `OBJECT_STORAGE_SECRET_KEY`, `POSTGRES_PASSWORD`)
  are pulled from the K8s Secret `app.secrets` using `secretKeyRef`.
- The Secret is **not** in the repo; it is managed in the cluster (namespace
  `met-wg7-cosmonaut`).
- Non-secret vars are baked into `env_prod` at image build time (see Docker
  section above).

---

## Secrets

- `env_dev_prod_priv` contains **real staging credentials** — **DO NOT** commit,
  share, or log this file.
- The file is listed in `.gitignore`.
- For production: secrets are managed in the cluster, never stored in the repo.
- `object_storage_manager.py` masks `OBJECT_STORAGE_SECRET_KEY` with `"****"` in
  all subprocess output and error logs.

---

## Local sensor-routing Development (`--local-sr`)

The `--local-sr` flag on `dev_up.sh` lets you develop cosmonaut and sensor-routing
side by side without publishing to PyPI.

### How it works

1. `dev_up.sh --local-sr mock` layers `docker-compose.local-sr.yml` on top of
   the base compose file.
2. The override mounts `../sensor-routing` into both the `cosmonaut` and `worker`
   containers at `/python_docker/sensor-routing`.
3. `PYTHONPATH` is set so the local source shadows the PyPI-installed package.
4. `app.py` watches the mounted sensor-routing `.py` files via Flask's
   `extra_files` parameter, so the Dash dev server auto-reloads on changes.
5. The **Celery worker does not auto-reload** — restart it manually after
   sensor-routing changes (`docker compose restart worker`).

### Prerequisites

- The sensor-routing repo must be cloned as a **sibling directory**:
  `../sensor-routing` (flat layout, i.e. `../sensor-routing/sensor_routing/`).
- No changes to `pyproject.toml` or `uv.lock` are needed — the PYTHONPATH
  override takes precedence over the installed version.

### Files involved

| File | Role |
|------|------|
| `docker-compose.local-sr.yml` | Compose override: volume mount + PYTHONPATH |
| `dev_up.sh` | `--local-sr` flag builds the compose command with `-f` layering |
| `cosmonaut_app/app.py` | Watches `/python_docker/sensor-routing/sensor_routing/*.py` for reload |

---

## Testing & Adding New Variables

`test/test_env.py` validates that every env file contains all required variables.

How it works:
1. Iterates over all env files (`env_dev_mock`, `env_dev_prod`, `env_prod`,
   `env_test`, `env_test_local`).
2. For each file: copies it to `.env`, reloads with
   `load_dotenv(override=True)`, then checks every var in `config.env_vars` via
   `getenv()`.
3. For `env_prod` (where secrets are injected at deploy time), the test injects
   placeholder values for secret vars via `additional_lines_map`.

**Adding a new env var — checklist:**

1. Add the variable to **all 5 env files** (`env_dev_mock`, `env_dev_prod`,
   `env_prod`, `env_test`, `env_test_local`).
2. Add it to the `env_vars` list in `cosmonaut_app/config.py`.
3. Add a `getenv()` call and module-level constant in `config.py`.
4. If it is a secret in production, reference it in `values.yaml` and have the
   key added to `app.secrets` in the cluster first, otherwise the pods do not start.
5. If `env_prod` will not have the value at build time, add a placeholder line
   to `additional_lines_map` in `test/test_env.py`.
6. Run `./run_pytest.sh` — `test_env.py` will catch any missing vars.
