# DistribIQ implementation plan for approval

**Planning only · two developers · seven days from authorization**  
[Authoritative requirements](../PROJECT_SPECIFICATION.md) apply subject to the [owner overrides](../AGENTS.md). Use one shared local repository, team-selected assignments, distributor data only and separate approval and verification for every step. This index assigns delivery and verification without replacing the source. [Current handoff](IMPLEMENTATION_STATUS.md).

| Specification | Design and review responsibility |
|---|---|
| §§1–5 business, constraints, defaults | [Assumptions and decisions](ASSUMPTIONS.md) · owner review |
| §§6–8, 20–21, 28 stack, roles, boundaries, security | [Architecture and page tree](ARCHITECTURE.md) · both |
| §§9–10 all twelve schema groups and fifteen workflows | [Database and ER diagrams](DATABASE.md), [REST contract](API.md) · both |
| §§11–13 seven intelligent features and datasets | [ML plan](ML_DOCUMENTATION.md) |
| §§14–18 two interfaces, analytics and communications | [Architecture](ARCHITECTURE.md) |
| §§19, 23–24 sequencing and shared contract | [API](API.md) and [daily assignments](TEAM_TASKS.md) |
| §§25–27 environment, demonstration and documentation | [Setup](SETUP.md), [deployment](DEPLOYMENT.md), [testing](TESTING.md) |
| §§22, 29–30 completion evidence | [Acceptance gates](TESTING.md) · both |
| §§31–32 execution and review | [Session rules](../AGENTS.md), [status](IMPLEMENTATION_STATUS.md) and this plan |

## Review decisions

The highest schedule risk is fourteen developer-days for fifteen business modules plus seven intelligent features. Protect §24 P0 first. Build the smallest complete §30 paths for exchange, dispatch, PDFs, previews, claims or returns and grounded chat alongside them. Report any missed path explicitly. P0 alone cannot pass §30. No time-based waiver of correctness. Full P1 and P2 stay visible in the backlog.

Priority risks in dependency order

1. **Concurrent checkout** can oversell, consume a coupon twice or exceed credit. Serialize final checks, race two independent database connections and verify rollback across all three resources.
2. **Posting and reversal** can double count revenue, damage or refunds. Approve the worked example in Testing and reconcile each stock and money ledger before dashboard work.
3. **Cross-customer leakage** can occur via lists, exports, chat, cached responses and files. Test two customers against each surface before sharing a demo.
4. **Insufficient or future data** can produce misleading ML. Freeze cutoffs and evaluation before tuning. Keep model availability independent of checkout.
5. **Tooling and providers** may delay delivery. Verify PostgreSQL access on Day 1, keep deterministic tools and local previews usable without provider credentials.

Documentation approval does not confirm proposed business policies. Production tax, exchange settlement, retention and external data sharing need separate confirmation. No implementation is authorized by this document.
