# Delivery plan

Local Compose first. Start healthy PostgreSQL, run a single Alembic upgrade, then API and frontend. Persist database, private files and trusted artifacts separately. Keep private imports local. Verify restart, backup restoration and rollback against a disposable database. Do not auto-create tables at startup.

Run locked installs, Ruff, Pytest against PostgreSQL, model checks, OpenAPI comparison, ESLint, Prettier, frontend build and Playwright locally. Any later GitHub Actions checks must exclude distributor data and derived artifacts. No deployment on push. Record actual commands and results.

Optional later targets per §25 include compatible Next.js hosting, Python hosting and managed or self-hosted PostgreSQL. Review HTTPS, same-origin routing, secrets, storage durability, resource limits, backups and pricing first. Hosting, WhatsApp, SMTP or remote inference may cost money. No permanent free tier assumed. External deployment, purchasing and real sends require explicit authorization. Keep preview mode in development and imports regardless of credentials.
