# System and page design

One local Compose stack. Next.js App Router serves responsive React/TypeScript pages and proxies same-origin /api/v1 to Uvicorn/FastAPI. One PostgreSQL database is the transaction boundary. Offline Python jobs reuse the same domain and feature packages. This permits atomic checkout without queues or distributed commits.

```mermaid
flowchart LR
  UI[Next.js] --> API[FastAPI routes and Pydantic DTOs]
  API --> Guard[Session, CSRF, RBAC, object scope]
  Guard --> Services[Domain services]
  Services --> Repo[SQLAlchemy repositories]
  Repo --> DB[(PostgreSQL)]
  DB --> Train[Offline training]
  Train --> Artifacts[Versioned artifacts]
  Artifacts --> Inference[Inference]
  Services --> Inference
  Services --> Tools[Scoped assistant tools]
  DB --> Jobs[Post-commit notification jobs]
  Jobs --> Preview[Preview or configured provider]
```

## Boundaries

Follow §20 paths. API dependencies bind actor, organization and transaction. Identity owns sessions and assignments. Catalogue owns products and prices. Procurement and sales call inventory for all mutations. Sales coordinates coupon, credit, exchange and reservation. Dispatch calls invoicing and inventory atomically. Service cases call inventory and finance for approved adjustments. Finance owns posting, allocation and shared report definitions. Analytics reads scoped projections with grouped SQL and eager loading. ML and chat never update ledgers. ReportLab and OpenPyXL consume the same scoped results as tables. Central exceptions and structured logs carry request IDs and redact secrets and personal fields.

Opaque revocable sessions with hashed tokens, HTTP-only SameSite cookies, Secure under HTTPS, CSRF token and origin validation on writes, explicit CORS allowlist. Argon2id, throttled auth/reset, expiring single-use reset digests, session rotation and revocation on suspension or credential changes. Validate input and use bound SQL. Restrict upload size, type and signature, random private keys and authorized downloads. Audit privileged reads and mutations. Scope queries before aggregation. Clear role-specific query caches on logout. No shared caching of private pages.

Notification intents use PostgreSQL as durable outbox. Lightweight after-commit task plus retry sweep, bounded backoff, terminal failure log and event deduplication. Reconcile uncertain provider acknowledgements before resend. Version templates and respect preferences for every §18 event. In-app plus local previews by default. SMTP and WhatsApp Cloud adapters remain gated. Notification failures never undo a sale.

## Page hierarchy

Each comma-separated leaf is a route under its prefix. Lists open [id] details and authorized create/edit forms. Redirect each role to its scoped dashboard. Use §8 permissions in [API](API.md).

Prefix | Pages
---|---
/auth | login, register, forgot-password, reset-password
/admin | dashboard, search, profile
/admin/commerce | products, categories, brands, coupons
/admin/customers and /admin/suppliers | list, [id], outstanding
/admin/purchases | orders, orders/new, receipts, returns
/admin/sales | orders, orders/new, quotations, invoices
/admin/stock | available, movements, alerts
/admin/finance | payments, expenses, profit-loss, receivables, payables
/admin/service | warranty, returns, refunds, damaged
/admin/exchanges | requests, collected
/admin/logistics | shipments, tracking/[id]
/admin/intelligence | sales-forecast, demand, segments, recommendations, payment-risk, baskets, models
/admin/assistant | conversations and source drill-down
/admin/reports | sales, purchases, finance, customers, stock, service
/admin/settings | users, roles, notifications, audit, business
/customer | home, catalogue, products/[id], search, recommendations, buy-again, cart, checkout, coupons, quotations
/customer | confirmation/[id], orders, orders/[id], tracking/[id], invoices, outstanding, payments, warranty, exchanges, returns, refunds, addresses, profile, assistant

Use navy, emerald, neutral gray, white cards, Geist, Lucide and §14 semantic colors. Tailwind and Shadcn UI accessible keyboard controls, responsive sidebar, top search, breadcrumbs, alerts and profile. TanStack Query for server data, Table for paginated lists, React Hook Form with Zod, Zustand only for shared local state. Include skeletons, empty/error/retry states, confirmation and toasts. Test contrast and mobile layouts. Dark theme where feasible.

Customer details combine §10 CRM measures, timeline and authorized insights. Supplier details compare costs, lead times and history. Dynamic product forms by type. Customer home and cards follow §17, catalogue filters per module 15. Reorder rechecks price and stock. Checkout shows each total component, estimate versus approval and revised consent. Tracking uses event timeline.

Dashboard implements all eight §16 KPIs with previous equal period, direction, null change for zero denominator and linked supporting rows. Balance KPIs use period-end snapshots. Recharts renders all fourteen §16 series with legends, tooltips and drill-down preserving date presets and entity filters. Separate recent activity and seven insight types per §16. Server computes actual values. Show data coverage, unavailable predictions and fallback methods. Format INR using Indian grouping.
