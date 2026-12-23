# DistribIQ session rules

Read PROJECT_SPECIFICATION.md in full first. It is authoritative subject to the confirmed owner overrides below. Read docs/IMPLEMENTATION_STATUS.md, docs/REQUIREMENTS.md and docs/TEAM_TASKS.md next. Follow linked designs for the affected module. Reconcile specification changes before coding. Preserve user work.

## Owner overrides · 23 December 2026

These supersede conflicting instructions in §§5, 13, 20, 23, 25–27 and 31–32.

- Use one repository on one machine. Both developers share the working tree and assign tasks themselves. No required branches, remote or automatic assignments. Check for existing changes before editing.
- Explain each proposed step and wait for explicit approval. Execute only that step, report evidence, ask for verification and stop. Verification alone does not authorize the next step. Record scope and progress in status. Plan approval is required before application work.
- Use only distributor-provided business data. No synthetic or random records, even for demos or missing history. Inspect locally after approval, report gaps and ask before handling them. Keep raw and derived data, artifacts, private logs and exports outside Git and external services. Use only approved local records for training and evaluation.

## Engineering rules

Separate explicit permission is required for external deployment, expenditure and live notifications. Never send during development or imports. No secrets or real customer data in source control.

Use §6 stack and §20 layout. One Python modular monolith, PostgreSQL via Alembic, Next.js responsive web. No warehouse, HR, native mobile, loose oil, mandatory paid service or distributed infrastructure. Contract first in docs/API.md. Keep routes thin, scope every query and response by role and object, share business rules and ML transforms. Use Decimal, immutable postings and snapshots, locked stock and idempotent writes. Preview integrations by default. Label data provenance, unavailable models and fallbacks.

Deliver connected vertical workflows. Follow §§21–22 and 28–31. Run relevant Pytest and Playwright checks, fix failures and record actual evidence. Update status after each approved step with files, commands, results, bugs, decisions and next work. Keep all deferred scope tracked. Never infer completion from a plan or mock. Maintain the README and model reports per §27 as evidence becomes available.
