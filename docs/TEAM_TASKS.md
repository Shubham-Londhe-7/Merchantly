# Seven-day delivery board

One machine and one shared repository. Both developers choose their own tasks. Columns group work by discipline and imply no fixed ownership. Coordinate edits in the same working tree, agree on the [API](API.md) and record handoffs in [status](IMPLEMENTATION_STATUS.md). Each day is a planning target. Obtain approval before each step and wait for verification afterward, even within a day.

Day | Backend and ML | Frontend | Joint exit check
---|---|---|---
1 Foundation | Resolve environment, Compose, Alembic, identity, RBAC, audit, local import planning, OpenAPI | App Router, design tokens, layouts, forms, generated client, login and role routing | Four demo roles, rejected cross-account request, fresh migrations
2 Masters and buying | CRM, suppliers, catalogue, specs, serials, POs, partial receipts, movement ledger | Master forms, detail timelines, import validation, purchasing and stock views | §30 steps 1–7, partial receipt reconciliation
3 Sales | Quotes, cart, coupons, pending exchange, credit, confirmation locks and cancellation | Catalogue, filters, cart, checkout, consent, coupon and order views | Race checkout and test release. Steps 8–16 except trained ranking
4 Financial and service | Inspection, dispatch, invoices, payments, payables, expenses, P&L, returns, warranty, damage, refunds and shipment events | Approval, invoicing, payment, ageing, case and tracking pages, basic KPI drill-down | Steps 17–31 with PDF and preview integration pending Day 6. Reconcile test example
5 Models | Approved distributor history, coverage review, EDA, four P0 pipelines, evaluation, artifacts and inference | Actual vs predicted, recommendation cards, segments, risk and registry, filters | Steps 11 and 32 plus missing-model behavior
6 Integration | Scoped chat, basket and coupon rules, preview and provider adapters, ReportLab and OpenPyXL | Chat sources, downloads, notifications, insights, responsive refinements | Steps 23, 27 and 33, rehearse complete scenario
7 Delivery | Fresh setup, migration, reconciliation, permission and model checks, local deployment configuration | Browser suite, build, accessibility, screenshots and demo walkthrough | Fix failures, repeat §30, complete §27 README, model reports, limitations and milestone report

## Data dependency

Before data-dependent work, separately review distributor files, mappings, quality issues and proposed imports with the owner. Record blocked checks if required records are unavailable. Do not create substitute records.

## Backlog policy

All §24 items pending. P0 includes all masters, procurement, stock, orders, customer portal, coupons, payments, balances, P&L, basic interactive dashboards, access control and first four ML pipelines. Reserve Day 7 for verification. If capacity slips, preserve P0 and record any missed demo steps. P1 includes complete exchange, warranty, returns/refunds, damage, delivery, PDF, assistant, email/WhatsApp, baskets and coupon suggestions. Prioritize §30 paths within P1. Track all §10 details including supplier returns, quotation conversion, advanced filtering, imports, exports and report formats through their owning day. P2 retains semantic search, advanced RAG, explainability, further formats, forecasting, cloud and automation. Never silently drop scope.
