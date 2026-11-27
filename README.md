<p align="center">
  <img src="./assets/MainPixel-banner.svg" alt="MainPixel: multi-tenant school management platform with FastAPI, PostgreSQL, and Redis" width="100%">
</p>

<p align="center">
  <strong>Multi-tenant school operations: students, grades, attendance, timetables, invoices, and portals.</strong>
</p>

<p align="center">
  <a href="https://github.com/SaadEddine-ware/MainPixel/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/SaadEddine-ware/MainPixel/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://www.python.org/downloads/"><img alt="Python 3.12+" src="https://img.shields.io/badge/python-3.12%2B-00ffcc?style=for-the-badge&labelColor=0d1117"></a>
  <a href="https://fastapi.tiangolo.com/"><img alt="FastAPI" src="https://img.shields.io/badge/framework-FastAPI-febc2e?style=for-the-badge&labelColor=0d1117"></a>
  <a href="https://www.postgresql.org/"><img alt="PostgreSQL 16" src="https://img.shields.io/badge/database-PostgreSQL%2016-28c840?style=for-the-badge&labelColor=0d1117"></a>
  <a href="https://redis.io/"><img alt="Redis 7" src="https://img.shields.io/badge/cache-Redis%207-ff2e88?style=for-the-badge&labelColor=0d1117"></a>
  <a href="#license"><img alt="License proprietary" src="https://img.shields.io/badge/license-proprietary-8b949e?style=for-the-badge&labelColor=0d1117"></a>
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#quick-start">Quick start</a> •
  <a href="#api">API</a> •
  <a href="#behavior-notes">Behavior notes</a> •
  <a href="#troubleshooting">Troubleshooting</a> •
  <a href="#development">Development</a> •
  <a href="#ci">CI</a> •
  <a href="#license">License</a>
</p>

---

**MainPixel** is a Python school management platform designed around tenant-scoped academic data and the Moroccan curriculum. The repository contains a FastAPI backend, CustomTkinter admin and teacher desktop apps, Docker Compose infrastructure, and operational scripts.

<p align="center">
  <img src="./assets/MainPixel-demo.svg" alt="MainPixel API smoke demo showing health, JWT login, and tenant-scoped student access" width="900">
</p>

<details>
<summary><strong>Text transcript</strong></summary>

```text
$ curl localhost:8000/health
{"status":"healthy"}
$ POST /api/v1/auth/login
HS256 access token (30m) + refresh token (7d)
$ GET /api/v1/students
TenantMiddleware injects school_id from JWT
```

</details>

## What it does

- **Academic records** — classes, students, subjects, semester grades (`notes`), assignments, and curriculum data.
- **Tenant isolation** — `TenantMiddleware` derives school scope from the authenticated JWT.
- **Authentication** — JWT access and refresh tokens with HS256; password hashing via passlib/bcrypt.
- **Exports** — an `/api/v1/export` router for generated reports.
- **Desktop clients** — `admin/` and `teacher/` are CustomTkinter applications that talk to the platform.
- **Local infrastructure** — Docker Compose provides PostgreSQL 16, Redis 7, and pgAdmin.
- **Migrations** — Alembic configuration lives under `backend/alembic`.

## Why

School data is naturally multi-tenant: each school must see only its own students, grades, and invoices. MainPixel puts tenant scope in middleware rather than relying on each caller to pass a school ID, and uses async SQLAlchemy with PostgreSQL for the backend.

## Architecture

| Path | Contents |
|---|---|
| `backend/app/main.py` | FastAPI app, CORS, tenant middleware, `/health`, `/api/v1` router |
| `backend/app/api/v1/` | Routers: auth, classes, students, subjects, notes, assignments, curriculum, export |
| `backend/app/core/` | Settings, database engine/session, JWT security helpers |
| `backend/app/models/` and `schemas/` | SQLAlchemy models and Pydantic schemas |
| `backend/app/middleware/tenant.py` | Tenant scope injection |
| `backend/alembic/` | Migration environment and versions |
| `backend/tests/` | Auth and tenant tests |
| `admin/` | Admin desktop app and its requirements |
| `teacher/` | Teacher assignment desktop app |
| `scripts/` | Email check/send helpers and a tmux-based supervisor script |
| `.github/workflows/ci.yml` | CI workflow on `main` |

Additional in-repo documentation: [API.md](API.md), [ARCHITECTURE.md](ARCHITECTURE.md), [DATABASE.md](DATABASE.md), [DEPLOYMENT.md](DEPLOYMENT.md), [DEVELOPMENT.md](DEVELOPMENT.md).

## Quick start

Prerequisites: Docker with Compose v2, Python 3.12+, and optionally Node.js for the frontend job described in CI.

```bash
git clone https://github.com/SaadEddine-ware/MainPixel.git
cd MainPixel
cp .env.example .env
docker compose up -d
```

Compose starts PostgreSQL on `5432`, Redis on `6379`, and pgAdmin on `5050`. Update `.env` before using anything beyond local development.

Backend:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

Open `http://localhost:8000/docs` for Swagger UI or `http://localhost:8000/health` for the health check.

Desktop apps:

```bash
pip install -r admin/requirements.txt   # also provides CustomTkinter
python admin/main.py
python teacher/main.py
```

`backend/seed.py` creates a demo school and demo users, but it calls `drop_all` and `create_all` first. Use it only on a disposable development database, not as a migration path.

## API

Base prefix: `/api/v1`. Health check: `/health`.

| Router | Prefix |
|---|---|
| Auth | `/api/v1/auth` |
| Classes | `/api/v1/classes` |
| Students | `/api/v1/students` |
| Subjects | `/api/v1/subjects` |
| Notes | `/api/v1/notes` |
| Assignments | `/api/v1/assignments` |
| Curriculum | `/api/v1/curriculum` |
| Export | `/api/v1/export` |

Settings in `backend/app/core/config.py` control `API_V1_PREFIX`, `DATABASE_URL`, `REDIS_URL`, `JWT_SECRET_KEY`, token lifetimes, and `CORS_ORIGINS`.

## Behavior notes

- The API prefix is `/api/v1`; older docs in the repository that mention `/api` are out of date.
- `TenantMiddleware` is registered globally, so requests without valid tenant context should be expected to fail.
- CORS origins come from settings and default to local development URLs. Change them for production.
- `docker-compose.yml` starts infrastructure only; the API and desktop apps run on the host.
- `scripts/agent.sh` is environment-specific: it assumes a checkout at `/opt/MainPixel` and uses tmux sessions.
- The CI frontend job expects a `frontend/` directory with `package.json`; that directory is not present in the current checked-in tree.
- Default credentials and sample passwords in `.env.example` and `seed.py` are development placeholders. Rotate them before any real deployment.

## Troubleshooting

<details>
<summary><strong>Backend cannot connect to PostgreSQL</strong></summary>

Check `DATABASE_URL` in `.env`, confirm Compose is running, and verify the `postgres` service health. The expected local URL uses `postgresql+asyncpg://...@localhost:5432/mainpixel`.

</details>

<details>
<summary><strong>Redis errors with NOAUTH</strong></summary>

`docker-compose.yml` starts Redis with `--requirepass`. Set `REDIS_URL` and `REDIS_PASSWORD` in `.env` to match.

</details>

<details>
<summary><strong>Migrations and seed data conflict</strong></summary>

Use `alembic upgrade head` for a persistent database. Use `python seed.py` only to reset a disposable dev database, because it drops all tables first.

</details>

<details>
<summary><strong>Desktop app will not start</strong></summary>

The apps import `customtkinter`. Install `admin/requirements.txt` and check that Tk is available in your Python environment.

</details>

<details>
<summary><strong>Frontend CI job fails immediately</strong></summary>

The workflow runs `cd frontend && npm ci && npm run build`, but no `frontend/` directory is checked into this tree. Add the frontend source or remove/adjust that job.

</details>

## Development

Run the backend test suite with the same environment variables CI uses:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install pytest pytest-asyncio httpx
python -m pytest tests/ -v --tb=short
```

Python style guidance in the existing docs calls for `ruff check`, `ruff format`, Alembic migrations for schema changes, and no committed secrets.

## CI

`.github/workflows/ci.yml` runs on pushes and pull requests to `main`:

- **backend-test** — Ubuntu, Python 3.14, PostgreSQL 16 and Redis 7 services, installs `backend/requirements.txt` plus `pytest`, `pytest-asyncio`, and `httpx`, then runs `pytest tests/ -v --tb=short`.
- **frontend-build** — Ubuntu, Node.js 22, `npm ci` and `npm run build` from `frontend/`.

## License

The existing README describes the project as proprietary, all rights reserved. No `LICENSE` file is present in the repository.
