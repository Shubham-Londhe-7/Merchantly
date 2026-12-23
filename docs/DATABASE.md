# PostgreSQL logical schema and ER diagrams

Proposal before migrations. Each table has UUID id PK, UTC timestamptz created_at and updated_at, actor FKs where applicable, and organization_id FK except organizations. Use composite (organization_id, id) references for tenant isolation. Global login email normalized unique. Other ! keys unique per organization when present. References below imply singular UUID FK columns, ? permits null. Every many-side record belongs to one parent per solid mandatory link. Cross-panel names refer to the same table. Omit repeated tenant and actor edges for readability.

Money NUMERIC(18,2), unit costs NUMERIC(20,6), rates NUMERIC(7,4), counts integer, dates DATE, flags boolean, codes text, lifecycle states CHECK against §10 lists. Positive quantities and amounts except signed deltas and explicit zero allowances. JSONB limited to frozen snapshots, variable configuration, metrics and structured evidence. Archive masters with deleted_at. Restrict deletes on history.

## Identity and scope

Table | Parents | Other fields
---|---|---
organizations | — | name timezone currency
users | roles customers? | full_name email! phone_number password_hash is_active last_login
roles | — | name!
permissions | — | code!
role_permissions | roles permissions | unique pair
user_sessions | users | token_digest! csrf_digest expires_at revoked_at
password_reset_tokens | users | digest! expires_at used_at
audit_logs | users? | action resource resource_id before_redacted after_redacted request_id
request_keys | users | operation key payload_hash response_ref expires_at
business_settings | — | key! value_json version

```mermaid
erDiagram
    organizations
    roles ||--o{ users : links
    customers |o--o| users : links
    roles
    permissions
    roles ||--o{ role_permissions : links
    permissions ||--o{ role_permissions : links
    users ||--o{ user_sessions : links
    users ||--o{ password_reset_tokens : links
    users |o--o{ audit_logs : links
    users ||--o{ request_keys : links
    business_settings
```

## Relationships

Table | Parents | Other fields
---|---|---
customers | — | customer_code! business_name contact_person customer_category email phone_number alternate_phone gst_number registration_date status notes
customer_assignments | customers users | unique pair
customer_addresses | customers | address_type address_line_1 address_line_2 landmark city state country postal_code is_default
customer_contacts | customers | name phone email
customer_credit_limits | customers | credit_limit payment_term_days valid_from valid_to
suppliers | — | supplier_code! company_name contact_person phone email gst_number address payment_terms lead_time_days status
supplier_products | suppliers product_variants | quoted_cost lead_time_days supplier_sku
supplier_contacts | suppliers | name phone email

```mermaid
erDiagram
    customers
    customers ||--o{ customer_assignments : links
    users ||--o{ customer_assignments : links
    customers ||--o{ customer_addresses : links
    customers ||--o{ customer_contacts : links
    customers ||--o{ customer_credit_limits : links
    suppliers
    suppliers ||--o{ supplier_products : links
    product_variants ||--o{ supplier_products : links
    suppliers ||--o{ supplier_contacts : links
```

## Catalogue and inventory

Table | Parents | Other fields
---|---|---
categories | — | name! kind
brands | — | name!
products | categories brands | product_name description is_active
product_variants | products | sku! barcode! purchase_cost selling_price tax_rate hsn_code unit_of_measurement minimum_stock_level warranty_months is_active
product_images | products | image_url position
oil_specifications | product_variants | oil_type viscosity_grade packaging_size packaging_unit application_type specification_standard manufacturer
battery_specifications | product_variants | battery_type capacity_ah voltage vehicle_category compatibility exchange_eligible default_exchange_value manufacturer
product_serials | product_variants goods_receipt_items | serial_number! state
serial_events | product_serials invoice_items? warranty_claims? product_return_items? | event time
stock_balances | product_variants | physical reserved damaged average_cost version
stock_movements | product_variants product_serials? | kind physical_delta reserved_delta damaged_delta cost source_type source_id event_key! reason occurred_at
stock_reservations | sales_order_items product_serials? | quantity status released_at

```mermaid
erDiagram
    categories
    brands
    categories ||--o{ products : links
    brands ||--o{ products : links
    products ||--o{ product_variants : links
    products ||--o{ product_images : links
    product_variants ||--o| oil_specifications : links
    product_variants ||--o| battery_specifications : links
    product_variants ||--o{ product_serials : links
    goods_receipt_items ||--o{ product_serials : links
    product_serials ||--o{ serial_events : links
    invoice_items |o--o{ serial_events : links
    warranty_claims |o--o{ serial_events : links
    product_return_items |o--o{ serial_events : links
    product_variants ||--o| stock_balances : links
    product_variants ||--o{ stock_movements : links
    product_serials |o--o{ stock_movements : links
    sales_order_items ||--o{ stock_reservations : links
    product_serials |o--o{ stock_reservations : links
```

## Procurement

Table | Parents | Other fields
---|---|---
purchase_orders | suppliers | number! purchase_date expected_delivery transportation_charges status
purchase_order_items | purchase_orders product_variants | quantity unit_cost tax_rate tax_amount
goods_receipts | purchase_orders | number! received_at inspection
goods_receipt_items | goods_receipts purchase_order_items | accepted_qty damaged_qty rejected_qty landed_unit_cost
purchase_returns | goods_receipts | number! reason status
purchase_return_items | purchase_returns goods_receipt_items | quantity value
supplier_invoices | suppliers purchase_orders | number issued_on due_on total status
supplier_payments | suppliers | method reference paid_at amount status
supplier_payment_allocations | supplier_payments supplier_invoices | amount posted_at
debit_notes | supplier_invoices purchase_returns? | number! amount reason posted_at

```mermaid
erDiagram
    suppliers ||--o{ purchase_orders : links
    purchase_orders ||--o{ purchase_order_items : links
    product_variants ||--o{ purchase_order_items : links
    purchase_orders ||--o{ goods_receipts : links
    goods_receipts ||--o{ goods_receipt_items : links
    purchase_order_items ||--o{ goods_receipt_items : links
    goods_receipts ||--o{ purchase_returns : links
    purchase_returns ||--o{ purchase_return_items : links
    goods_receipt_items ||--o{ purchase_return_items : links
    suppliers ||--o{ supplier_invoices : links
    purchase_orders ||--o{ supplier_invoices : links
    suppliers ||--o{ supplier_payments : links
    supplier_payments ||--o{ supplier_payment_allocations : links
    supplier_invoices ||--o{ supplier_payment_allocations : links
    supplier_invoices ||--o{ debit_notes : links
    purchase_returns |o--o{ debit_notes : links
```

## Selling

Table | Parents | Other fields
---|---|---
quotations | customers | number! status expires_at total
quotation_items | quotations product_variants | quantity unit_price tax_rate
carts | customers | status version
cart_items | carts product_variants | quantity
sales_orders | customers quotations? coupons? | order_number! order_date billing_address_snapshot delivery_address_snapshot totals payment_method payment_status order_status version accepted_version
sales_order_items | sales_orders product_variants | quantity line_snapshot
invoices | customers sales_orders | number! issued_at due_date seller_snapshot buyer_snapshot addresses terms totals status
invoice_items | invoices sales_order_items | quantity line_snapshot warranty_expiry
coupons | — | coupon_code! description discount_type discount_value maximum_discount minimum_order_value min_qty start_date expiry_date total_usage_limit per_customer_limit first_order_only loyalty_rule is_active
coupon_redemptions | coupons customers sales_orders | amount redeemed_at voided_at
coupon_products | coupons products | unique pair
coupon_categories | coupons categories | unique pair
coupon_customers | coupons customers | unique pair

```mermaid
erDiagram
    customers ||--o{ quotations : links
    quotations ||--o{ quotation_items : links
    product_variants ||--o{ quotation_items : links
    customers ||--o{ carts : links
    carts ||--o{ cart_items : links
    product_variants ||--o{ cart_items : links
    customers ||--o{ sales_orders : links
    quotations |o--o{ sales_orders : links
    coupons |o--o{ sales_orders : links
    sales_orders ||--o{ sales_order_items : links
    product_variants ||--o{ sales_order_items : links
    customers ||--o{ invoices : links
    sales_orders ||--o| invoices : links
    invoices ||--o{ invoice_items : links
    sales_order_items ||--o{ invoice_items : links
    coupons
    coupons ||--o{ coupon_redemptions : links
    customers ||--o{ coupon_redemptions : links
    sales_orders ||--o| coupon_redemptions : links
    coupons ||--o{ coupon_products : links
    products ||--o{ coupon_products : links
    coupons ||--o{ coupon_categories : links
    categories ||--o{ coupon_categories : links
    coupons ||--o{ coupon_customers : links
    customers ||--o{ coupon_customers : links
```

## Settlement

Table | Parents | Other fields
---|---|---
payments | customers | amount method reference received_at status verified_by verified_at
payment_allocations | payments invoices | amount posted_at
expense_categories | — | name!
expenses | expense_categories | amount incurred_on reference description
credit_notes | invoices product_returns? | number! amount applied_to_debt reason posted_at
refunds | credit_notes payments | amount status approved_by processed_at reference
reversals | users | source_kind source_id amount reason posted_at

```mermaid
erDiagram
    customers ||--o{ payments : links
    payments ||--o{ payment_allocations : links
    invoices ||--o{ payment_allocations : links
    expense_categories
    expense_categories ||--o{ expenses : links
    invoices ||--o{ credit_notes : links
    product_returns |o--o{ credit_notes : links
    credit_notes ||--o{ refunds : links
    payments ||--o{ refunds : links
    users ||--o{ reversals : links
```

## Service and delivery

Table | Parents | Other fields
---|---|---
battery_exchanges | sales_order_items | unit_index old_brand old_capacity old_type declared_condition inspected_condition estimate approved_value status inspector collected_at remarks handover
warranty_claims | invoice_items product_serials? | issue_key complaint status inspection supplier_reference replacement_serial_id resolution
claim_documents | warranty_claims | private_key mime size
product_returns | invoices | reason status collected_at inspection resolution
product_return_items | product_returns invoice_items product_serials? | quantity accepted_qty disposition settlement_value
damaged_products | product_variants product_serials? stock_movements | quantity reason status disposition
case_events | users | case_type case_id status reason occurred_at
shipments | sales_orders | tracking_number! transporter dispatched_at estimated_delivery actual_delivery status charges proof_key remarks
shipment_items | shipments sales_order_items | quantity
shipment_events | shipments | status occurred_at remarks

```mermaid
erDiagram
    sales_order_items ||--o{ battery_exchanges : links
    invoice_items ||--o{ warranty_claims : links
    product_serials |o--o{ warranty_claims : links
    warranty_claims ||--o{ claim_documents : links
    invoices ||--o{ product_returns : links
    product_returns ||--o{ product_return_items : links
    invoice_items ||--o{ product_return_items : links
    product_serials |o--o{ product_return_items : links
    product_variants ||--o{ damaged_products : links
    product_serials |o--o{ damaged_products : links
    stock_movements ||--o{ damaged_products : links
    users ||--o{ case_events : links
    sales_orders ||--o| shipments : links
    shipments ||--o{ shipment_items : links
    sales_order_items ||--o{ shipment_items : links
    shipments ||--o{ shipment_events : links
```

## Intelligence and messaging

Table | Parents | Other fields
---|---|---
model_versions | — | name version artifact_path digest feature_schema data_origin cutoff trained_at row_count metrics_json status
demand_forecasts | model_versions product_variants? | as_of target_date demand revenue reorder_qty stockout_date trend
customer_segments | model_versions customers | as_of rfm cluster label
product_recommendations | model_versions customers product_variants | as_of rank score reason
payment_risk_predictions | model_versions invoices | as_of probability priority factors
prediction_logs | model_versions? users? | task requested_at outcome latency
chat_sessions | users | title last_active
chat_messages | chat_sessions | role content sources date_range
notification_templates | — | event channel version body active
communication_preferences | users | channel purpose consent recorded_at
notifications | users notification_templates | event_key payload status next_attempt
notification_deliveries | notifications | attempt provider_reference status error_code attempted_at

```mermaid
erDiagram
    model_versions
    model_versions ||--o{ demand_forecasts : links
    product_variants |o--o{ demand_forecasts : links
    model_versions ||--o{ customer_segments : links
    customers ||--o{ customer_segments : links
    model_versions ||--o{ product_recommendations : links
    customers ||--o{ product_recommendations : links
    product_variants ||--o{ product_recommendations : links
    model_versions ||--o{ payment_risk_predictions : links
    invoices ||--o{ payment_risk_predictions : links
    model_versions |o--o{ prediction_logs : links
    users |o--o{ prediction_logs : links
    users ||--o{ chat_sessions : links
    chat_sessions ||--o{ chat_messages : links
    notification_templates
    users ||--o{ communication_preferences : links
    users ||--o{ notifications : links
    notification_templates ||--o{ notifications : links
    notifications ||--o{ notification_deliveries : links
```

## Integrity and transactions

- One user per linked customer, customer role requires that link. One current limit row per customer and one default address per customer/type via partial unique indexes. Project current limit and terms into the customer view. Unique join pairs, one open cart per customer, one cart line per variant. Each product has at least one SKU, exactly one matching spec per variant, warranty duration on variant. Unique supplier invoice per supplier/number, model name/version, notification recipient/template/event, request actor/operation/key and nonempty verified external payment reference per method. Enforce actor IDs and replacement serial as FKs. Validate typed event sources inside the owning transaction.
- Index scoped orders by customer/date/id and status/date/id, invoices by customer/status/due_date, movements by variant/time/id, allocations by invoice and payment, events by parent/time, forecasts by variant/as_of/target_date, recommendations by customer/as_of/rank, pending deliveries by status/next_attempt. Index referencing keys. Use keyset pagination.
- Totals expand to subtotal, coupon_discount, exchange_credit, tax_amount, shipping_charge, grand_total. Line snapshot includes SKU, description, HSN, pack, unit price, unit cost, coupon share, exchange share, taxable base, rate, tax, final value. Freeze order at confirmation and invoice at dispatch with actual dispatch cost. Never refresh from catalogue. Payable = subtotal − coupon + tax + shipping − approved exchange. No negative totals.
- Use one database transaction per command. Claim idempotency key, lock affected customer, order, coupon, SKU balances in UUID order, then serials and financial rows in consistent order as applicable. Recheck ownership, state and limits after locking. Commit mutations, audit, idempotent result and notification intent together. Roll back on conflict. Retry deadlocks with bounded attempts under same key.
- Receipt locks PO lines, caps cumulative accepted + damaged at ordered, excludes rejected units, requires one serial per retained battery. Pending = ordered − retained. Average = (old physical × old average + retained × landed cost) / new physical. Retain prior cost history at zero. Supplier due = posted invoices − debit notes − verified allocations net of reversals.
- Physical includes damaged. Require physical ≥ reserved + damaged, all nonnegative. Available = physical − reserved − damaged. Value available at moving average. Append §9.5 movement types plus RESERVE and RELEASE. Receipt adds physical and damaged subset. Confirmation adds reserved only. Dispatch subtracts physical and reserved once. Cancellation releases reserved. Damage in stock increases damaged only. Inspected return adds physical and, if damaged, damaged in the same event. Use original dispatch cost for returned stock, recalculate average and record damage loss separately. Purchase return removes retained units and corresponding damage if applicable. Replacements consume saleable stock and link both serials. Manual adjustments require reason. Enforce one active hold per serial. Reconcile movements from zero including opening adjustments.
- Confirmation locks customer for first-order and credit checks, coupon for usage and expiry. Unique redemption per order. Allocate only to eligible lines. One exchange per line/unit. One invoice and shipment per order initially. Reject duplicate open claim per invoice line/serial/issue. Lock invoice lines and cap cumulative accepted returns including partial quantities. Allocate rounding residual on final returned unit.
- Lock payment and invoice before allocation. Same party required. Sum allocations ≤ verified funds and applied credits plus allocations ≤ face amount. Open receivable = posted payable − net allocated payments − credit applied to debt. Keep unapplied advances separate. Split return settlement into debt reduction and refundable surplus. Lock credit note and original payments, cap cumulative pending and processed refunds at surplus and available paid funds. Record admin approval before accountant payout. Append linked reversals with cumulative cap, reversing allocations before payments. Never mutate posted amounts. Age remaining debt by local due date using §10 module 12 buckets.
- Net sales = dispatched tax-exclusive merchandise less coupons and accepted net returns. COGS uses frozen unit cost less returned cost. Gross profit = net sales − COGS. Operating profit subtracts operating expenses. Divide each profit by net sales for margins, null at zero. Report collections, refunds and supplier disbursements separately from accruals. Never deduct refund cash again from revenue.
