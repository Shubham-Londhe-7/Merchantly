# Development prerequisites · inspection on 23 December 2026

Workspace Merchantly, product DistribIQ. Initially only PROJECT_SPECIFICATION.md, empty AGENTS.md and README.md and empty docs directory. No Git repository detected, dependency manifests, locks, application files or tests. Preserve existing files and confirm intended repository root before version control setup.

Windows PowerShell inventory

- Git 2.56.0.windows.2, python 3.13.3, pip 26.1.2. py launcher reported no installed Python. Use python. Global FastAPI 0.139.0, SQLAlchemy 2.0.40, Alembic 1.15.2 and scikit-learn 1.7.0 observed. No pytest or XGBoost in sampled list.
- Node v22.17.0 and npm.cmd 11.12.0. PowerShell blocked npm.ps1. Use npm.cmd without changing execution policy.
- Docker CLI 28.4.0 and Compose v2.39.2-desktop. Resolved on 23 December 2026. The owner’s PowerShell output from docker info confirmed Engine 28.4.0. PostgreSQL connectivity and project package compatibility remain untested. No psql, uv, pnpm, ollama or mmdc found on PATH.

## Proposed Day 1 environment

Check installed Python 3.13.3 in isolation first. Consider Python 3.12 only if needed for dependency compatibility. Use Node 22, npm and PostgreSQL 16 via Compose with persistent volume. Verify compatible maintained versions for all §6 dependencies before locking. Keep Python and frontend locks. Native PostgreSQL plus local runtimes is fallback if Docker unavailable. Include PostgreSQL driver, Argon2id, migrations, §6 reporting, ML, lint and test packages and Playwright browser dependencies. Optional local LLM and vector extension. Use environment placeholders for database URL, cookie settings, allowed origins, organization, demo passwords, private local dataset path, model paths, provider and preview controls. No real credentials.

Future setup outline from root unless indicated. Each step needs separate approval and verification.

1. docker compose up --build or docker compose up -d db for native development.
2. python -m venv .venv then activate and python -m pip install -r backend/requirements.txt. Run python -m alembic upgrade head from backend.
3. Keep distributor files outside the working tree. Review exclusions before staging anything in Git. Approve local inspection, mapping, import and training separately. No business data generator.
4. From backend run python -m uvicorn app.main:app --reload. From frontend run npm.cmd ci then npm.cmd run dev.
5. From root run python -m pytest backend/tests and python -m ruff check backend machine_learning. From frontend run npm.cmd run lint, npm.cmd run test:e2e and npm.cmd run build.

No commands in the proposed sequence have been implemented or validated.
