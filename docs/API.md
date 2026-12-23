# Shared REST contract · proposed v1

Base /api/v1. JSON snake_case, UUID identifiers, ISO dates, UTC RFC3339 timestamps, INR decimal strings, positive integer quantities. All calls authenticated except auth bootstrap, login, registration and password recovery. Session cookie and X-CSRF-Token on unsafe requests. GET /auth/csrf issues bootstrap token. No client authority over prices, discounts, taxes, actor, permissions or computed totals. Authorized purchase costs, catalogue prices and tender amounts are validated inputs.

GET collection accepts cursor, limit (25 default, 100 maximum), q, status, sort (allowlisted, prefix minus for descending), from inclusive and to exclusive local dates, applicable customer_id, supplier_id, product_id and category_id. Returns {items,next_cursor}. GET /{id} returns the scoped resource. POST creation returns 201 with id, status where applicable and resource fields. PATCH and POST actions return 200 updated resource. DELETE archive/remove and logout return 204. 202 for queued work. If-Match version required for mutable order transitions. Idempotency-Key required for transaction creation and posting actions. Replay same actor, operation, key and body returns original result, changed payload gives 409.

Errors use {"error":{"code":"INSUFFICIENT_STOCK","message":"Only 2 units available","fields":{"items.0.quantity":"Reduce quantity"},"request_id":"req-1"}}. 400 malformed, 401 no session, 403 forbidden operation or CSRF, 404 absent or out of scope, 409 state/stock/credit/duplicate conflict, 422 field or eligibility error, 429 throttled, 503 unavailable dependency. No internal traces.

## Operations

A admin has all business operations. S sales assigned records, F accountant financial scope, C customer own records only. Self routes always use session identity. Deny unlisted access. M means GET list/detail, POST create, PATCH editable fields by ID, DELETE archive where allowed. Fields follow [schema](DATABASE.md) and §9. Write only editable business attributes and parent IDs. Responses omit credentials, internal metadata and unauthorized costs, margins, notes, limits and predictions. No generic edits to posted transactions.

Route and methods | Request → response | Additional access
---|---|---
POST /auth/register, /auth/login | full_name,email,phone_number,password or email,password → customer identity or session user,role,permissions | public, reject role input
POST /auth/forgot-password, /auth/reset-password | email → generic 202 or token,new_password → 204 | public
GET/PATCH /auth/me, POST /auth/change-password, /auth/logout | profile fields or old_password,new_password → profile or 204 | S F C
M /users, GET /roles, PATCH /users/{id}/role, GET /audit-logs | role_id or active state → user or audit page | A
M /customers, M /customers/{id}/addresses, PUT /customers/{id}/credit | customer/address fields or limit,terms → profile, address or credit summary | S assigned CRM, C own profile/address, A credit only
GET /customers/{id}/timeline, /suppliers/{id}/summary | filters → related documents, totals, leads and costs as authorized | S assigned customer timeline
M /suppliers, /suppliers/{id}/products | supplier fields or variant_id,quoted_cost,lead_time_days → supplier or mapping | A
M /products, /categories, /brands | product with variants and matching spec → catalogue entries with availability | S C read, filters brand_id,pack,viscosity,capacity,available,price sort
POST /products/import, GET /products/export | CSV/XLSX file with dry_run → row errors/counts or download | A
GET /stock, /stock/movements, /stock/alerts, POST /stock/adjustments | variant_id,delta,reason,serials → balances and movement ID | S availability only
POST /purchases, GET /purchases, POST /purchases/{id}/confirm | supplier_id,expected_delivery,freight,items[variant_id,quantity,unit_cost,tax_rate] → PO with pending quantities | A
POST/GET /goods-receipts, /purchases/returns | purchase_id,lines[po_line_id,accepted_qty,damaged_qty,rejected_qty,serials] or receipt_id,lines,reason → document and stock deltas | A
POST /purchases/invoices, /payments/supplier, /payments/supplier/{id}/allocations | supplier_id,PO reference,number,total,due_on or payment/allocation fields → payable summary | F payments
GET /sales, POST/GET /quotations, POST /quotations/{id}/convert | customer_id,items,expiry → quotation or draft order | S, C request/read own quotes
GET /cart, PUT/DELETE /cart/items/{variant_id} | quantity for PUT → repriced cart or 204 | C
M /coupons, POST /coupons/validate | code,items,customer context → eligibility,reason,eligible lines,discount, no redemption | S C eligible read/validate
POST /orders/preview, POST/GET /orders | OrderInput → OrderView, preview has no writes | S C
POST /orders/{id}/{action} | approve-credit, confirm, process, cancel, accept-total or complete with reason where relevant → OrderView | S authorized noncredit confirm/cancel, C own accept-total or predispatch cancellation
GET/POST /battery-exchanges, POST /battery-exchanges/{id}/{action} | order_item_id,old details or inspect/approve/reject/collect/close with findings,value,handover → case, revised OrderView | C request/read
POST /orders/{id}/dispatch | transporter,tracking_number,eta,serials → invoice_id,shipment_id,movements | A
POST /orders/{id}/invoice-preview | order version → authorized provisional invoice for review before dispatch | S assigned invoicing grant
GET /invoices, /invoices/{id}/pdf | filters → invoice page or authorized PDF with §10 module 13 fields | S F C
POST/GET /payments, POST /payments/{id}/verify, /payments/{id}/allocations | customer_id,amount,method,reference,received_at or allocations[invoice_id,amount] → verified status,unallocated,open amounts | S submit, F manage, C own history
GET /outstanding/customers, /outstanding/suppliers, POST/GET /expenses | as_of → balances and ageing or category_id,amount,incurred_on,description → expense | F, C own receivable only
POST /payments/{id}/reverse, /invoices/{id}/credit-notes, /purchases/invoices/{id}/debit-notes | reason,source reference,amount → linked adjustment and balance | F authorized finance
POST/GET /warranty, /returns, POST /warranty/{id}/documents | invoice_item_id,serial_id,complaint or invoice_id,lines,reason or multipart image → case/history | S initiate, C own
POST /warranty/{id}/events, /returns/{id}/events, POST/GET /damaged-products | status,reason,inspection,quantity,disposition,replacement_serial_id as applicable → case and effects | A
GET/POST /refunds, POST /refunds/{id}/approve, /refunds/{id}/process | credit_note_id,payment_id or payout reference → capped amount,status | F process approved, C read own
GET /shipments, POST /shipments/{id}/events | status,occurred_at,remarks,proof → timeline | S C scoped read
GET /dashboard, /analytics/{series}, /reports/{kind} | §16 filters → KPIs[current,previous,change,link],series[date,value],activity or §10 module 13 report via format=json/pdf/xlsx | S operational, F financial
GET /ml/forecast/sales, /ml/forecast/products/{product_id} | horizon=7/30/90, optional variant_id → dated history,forecast,revenue,trend,reorder,stockout | A
GET /ml/recommendations/me, /ml/coupons/me | limit,context → ranked variant or coupon IDs and reasons | C
GET /ml/customer-segments, /ml/payment-risk/{customer_id}, /ml/market-basket, /ml/model-metrics | filters → segments, invoice probabilities and factors, rules or registry metrics | F risk and financial predictions only
POST /ai/chat, GET /ai/chat/{id} | session_id optional,question → session_id,answer,sources,range,table,chart,mode | C own authorized tools
GET /notifications, PATCH /notifications/preferences, M /notifications/templates, GET/PATCH /settings | channel consent,template or settings → scoped inbox/preferences/config | S F C own inbox/preferences

## Checkout wire example

OrderInput from customer. Staff also supply customer_id. Optional exchanges reference item index and unit. POST preview before submission. IDs abbreviated here.

```json
{"items":[{"variant_id":"v1","quantity":1}],"billing_address_id":"a1","delivery_address_id":"a2","coupon_code":"SAVE100","payment_method":"CREDIT","exchanges":[{"item_index":0,"unit_index":0,"old_brand":"Example","old_capacity":40,"old_type":"lead","declared_condition":"used"}]}
```

OrderView excerpt after inspection and before acceptance. Send If-Match for version 2 with accept-total. Confirmation rechecks all conditions. Stale versions require refetch and renewed consent.

```json
{"id":"o1","version":2,"order_status":"PENDING_APPROVAL","subtotal":"1000.00","coupon_discount":"100.00","tax_amount":"90.00","shipping_charge":"0.00","estimated_exchange":"120.00","exchange_credit":"100.00","grand_total":"890.00","requires_acceptance":true}
```

ML responses include status (trained, baseline, rules or unavailable), model_version, as_of, data_origin and data or reason. Empty history never produces invented scores. Publish Pydantic OpenAPI on Day 1 and evolve before each slice. Generate TypeScript types and verify contract diffs and role-specific response fixtures in CI.
