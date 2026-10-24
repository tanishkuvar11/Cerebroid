# Running, configuring and deploying Cerebroid

## Docker
```bash
cp .env.example .env
```
Set `JWT_SECRET_KEY` in `.env` to a random value of at least 32 characters (the API refuses to start
with the placeholder):
```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```
```bash
docker compose up --build
```
Database migrations run automatically when the API container starts, and start-up also creates the three demo
cases and the three test accounts (`evaluator`, `reviewer`, `doctor`, passwords in the table below), so no
manual step is needed. Open the app at `http://localhost:8080` (nginx serves the frontend and proxies the API on the
same origin) and sign in as `evaluator`.
```bash
curl http://localhost:8080/health
curl http://localhost:8080/ready
```

## Local (without Docker)
```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
alembic upgrade head
uvicorn app.main:app --reload
```
Needs a reachable Postgres (`docker compose up -d db` exposes one on `127.0.0.1:5432`).

## Accounts and demo cases
The password is prompted for (or read from `VBX_NEW_USER_PASSWORD`), never passed as an argument.
```bash
docker compose exec api python -m app.cli create-user --username <name> --role clinician
```
Roles: `clinician`, `reviewer`. Add `--synthetic` for demo/test accounts.

Register a public-dataset patient from the feature table as a demo case (age, sex and biopsy history are copied from its row):
```bash
docker compose exec api python -m app.cli add-demo-case --patient-id UCSF-PDGM-0004
```

The three held-out demo patients (UCSF-PDGM-0232, 0327, 0243) are registered automatically at start-up;
`VBX_SEED_DEMO_CASES` overrides the list.

## Demo accounts
Synthetic, non-admin accounts created at start-up. It sees the public demo cases and its own uploads only.

| Username | Password | Role |
|---|---|---|
| `evaluator` | `vbx-eval-fcd664d1` | clinician |
| `reviewer` | `vbx-review-718d0a59` | reviewer (can also run the audit-log check) |
| `doctor` | `doctor-clinical-demo-2026` | clinician (same rights as `evaluator`; one-click fill on the login page) |

These accounts are created automatically at start-up on every stack, local or deployed, with the passwords above
(or the `VBX_*_PASSWORD` values from `.env` when set).

## Hosted deployment (Render)
- **How it is hosted (Render, free tier):** one Docker web service built from the root [Dockerfile](../Dockerfile) (identical to [ops/render/Dockerfile](../ops/render/Dockerfile), which the blueprint uses)
  (the API also serves the built frontend, so the app is one origin) plus a free Postgres, both defined in
  [render.yaml](../render.yaml). To recreate it: Render dashboard → New → Blueprint → this repository; enter the
  test-account passwords below when asked. Migrations, the three demo cases and the test accounts are created at
  start-up (`python -m app.cli seed`, idempotent; demo cases not in `VBX_SEED_DEMO_CASES` are removed). After
  start-up the demo cases' profiles are precomputed in the background, so first views are fast.
- **Cold start:** the free tier sleeps after 15 idle minutes; the first request then takes about a minute.
- **Docker Compose:** `docker compose up --build`, app and API on `http://localhost:8080` (set `WEB_PORT` to change
  it). The API container is not published on its own port: every request goes through nginx.
- **API description:** `http://localhost:8080/openapi.json` (OpenAPI 3). There are no interactive docs pages: they
  need third-party scripts our CSP does not allow.

## Environment variables
See [.env.example](../.env.example).

| Variable | Purpose |
|---|---|
| `APP_ENV` | `development` / `production` |
| `LOG_LEVEL` | Log level, e.g. `INFO` |
| `CORS_ORIGINS` | Comma-separated allowlist of frontend origins |
| `WEB_PORT` | Host port of the web container (default 8080) |
| `FRONTEND_DIST` | Built frontend directory for the API to serve itself (single-service hosting; unset in compose) |
| `VBX_SEED_DEMO_CASES` | Comma-separated patient IDs registered as demo cases at start-up |
| `VBX_EVALUATOR_PASSWORD` / `VBX_REVIEWER_PASSWORD` / `VBX_DOCTOR_PASSWORD` | Passwords of the synthetic `evaluator` / `reviewer` / `doctor` accounts created at start-up (blank: the passwords in the Demo accounts table) |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_DB` | Postgres credentials |
| `DATABASE_URL` | SQLAlchemy connection string |
| `JWT_SECRET_KEY` | **Required.** JWT signing key, ≥32 random characters |
| `JWT_ACCESS_TOKEN_TTL_MINUTES` | Access token lifetime (1–15, default 15) |
| `JWT_REFRESH_TOKEN_TTL_DAYS` | Refresh token lifetime (1–30, default 7) |
| Optional limits | `LOGIN_RATE_LIMIT` (30), `LOGIN_RATE_WINDOW_SECONDS` (300), `REFRESH_RATE_LIMIT` (120), `ANALYSIS_RATE_LIMIT` (300 per `ANALYSIS_RATE_WINDOW_SECONDS`, 60), `LOGIN_MAX_FAILED_ATTEMPTS` (5), `LOGIN_LOCKOUT_MINUTES` (15), `MAX_BODY_BYTES` (1 000 000), `UPLOAD_MAX_BODY_BYTES` (150 000 000), `UPLOAD_RATE_LIMIT` (20 per `UPLOAD_RATE_WINDOW_SECONDS`, 3600), `UPLOAD_MAX_PER_USER` (10), `UPLOAD_TTL_HOURS` (24), `UPLOAD_TIMEOUT_SECONDS` (240), `HEAVY_CONCURRENCY` (2), `HEAVY_WAIT_SECONDS` (20), `CLIENT_IP_HEADER` (`cf-connecting-ip` on Render, otherwise empty). Read by the API process with the defaults shown; under Docker Compose add them to the `api` service's `environment`. |

## Database
`docker compose up` starts PostgreSQL 16 with a persistent named volume (`db_data`) and the API applies
Alembic migrations on startup. No manual setup is required.

Tables: `users`, `refresh_tokens`, `studies`, `audit_log` (plus Alembic's `alembic_version`). No direct identifiers are stored: usernames are pseudonymous,
studies hold only age and sex, and all IDs are random UUIDs.

## Tests
Tests run against a separate `<db>_test` database that they create and migrate themselves, so start
Postgres first:
```bash
docker compose up -d db
cd backend
pip install -r requirements-dev.txt
pytest -v
```
Suites: `tests/api` (auth flow, health), `tests/security` (forged/expired tokens, IDOR on cases),
`tests/unit` (shared contracts, config validation, model registry and artifact integrity, stability verdicts),
`tests/contracts` (the committed feature table and model artifacts: naming convention, leakage columns, one
pre-operative scan per patient, split/fold rules, models load in the API environment, predictions vary across
held-out patients; skipped while those files are absent).

## Model artifacts and quality checks
[ml/notebooks/02_training_multiplicity.ipynb](../ml/notebooks/02_training_multiplicity.ipynb) documents the model sets: their
cross-validated losses and skill, held-out AUCs of every variant, out-of-fold predictions on the training patients, the
verdict cut-offs and the 1p/19q threshold evaluated on them. Every table is computed when it runs.

[ml/notebooks/03_inference_demo.ipynb](../ml/notebooks/03_inference_demo.ipynb) is the committed, executed demonstration of the trained
models: the deployed sets, inference on held-out patients (every model's vote, verdict and call next to the true result), a
known lab result re-scoring the other markers, evidence, tipping points, doubt, held-out metrics and "resolved by
combining". Every number in it is computed when it runs. To re-run: `pip install -r backend/requirements-dev.txt`, then
`jupyter nbconvert --to notebook --execute --inplace ml/notebooks/03_inference_demo.ipynb` (or run it cell by cell).

Golden regression set: `backend/tests/golden/expected.json` freezes the profile (call, verdict, median probability,
variant, low-signal flag, top IDH evidence group) for 10 held-out patients, with and without a known IDH result. CI fails
if predictions drift. After an intended model update, regenerate it in the same commit:
```bash
cd backend && .venv/Scripts/python -m tests.golden.snapshot --write
```
Held-out metrics are computed by [ml/pipeline/evaluate.py](../ml/pipeline/evaluate.py) on the 99 test-split patients and written to
`artifacts/metrics/heldout.json` (rerun it after every model update; the model card hides metrics whose model file changed):
```bash
backend/.venv/Scripts/python ml/pipeline/evaluate.py   # Linux/macOS: backend/.venv/bin/python
```
Trained model sets live in `artifacts/models/<marker>/` and are listed with their sha256 in
`artifacts/manifest.json`. At startup the API loads each marker listed in `ml/configs/markers.yaml`, refuses any
file whose hash doesn't match the manifest (before unpickling it), validates its metadata, and runs a warm-up
prediction. `/ready` shows the result per marker: `loaded`, `missing`, `integrity_error` or `invalid`. The format is
enforced by [backend/app/domain/registry.py](../backend/app/domain/registry.py).

Agreement among models is only meaningful when the models have learned something. Each set's `meta.json` records
`baseline_log_loss`, the cross-validated loss of always predicting the base rate. The profile reports
`skill` (relative improvement of the best model over that baseline) and `low_signal` when skill is below 5%; the UI
then shows "No reliable signal" instead of a stability verdict and recommends tissue testing.
Lint and security checks (also run in CI):
```bash
ruff check .
mypy app
bandit -r app -q
pip-audit -r requirements.txt
```

## Containers
- [backend/Dockerfile](../backend/Dockerfile): `python:3.11-slim`, runs as a non-root user that cannot modify the
  application code or model files. Built from the repo root; [.dockerignore](../.dockerignore) is an allowlist, so
  `.env`, `.git` and local environments never enter the image.
- [ops/nginx/Dockerfile](../ops/nginx/Dockerfile): builds the frontend with Node 22, then serves it from
  `nginx-unprivileged` (non-root, port 8080). [nginx.conf](../ops/nginx/nginx.conf) proxies `/api`, `/health` and
  `/ready` to the API and adds the security headers in [security_headers.inc](../ops/nginx/security_headers.inc)
  (CSP, `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`, HSTS).
- [docker-compose.yml](../docker-compose.yml): `web` (nginx + frontend) + `api` (FastAPI) + `db` (PostgreSQL 16).

```bash
docker compose up --build       # start
docker compose down             # stop (add -v to drop the database volume)
docker compose logs -f api      # API logs
docker compose logs -f web      # nginx access log
```
