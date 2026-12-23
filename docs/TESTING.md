# Release evidence required

Everything below is planned. Use only approved distributor records in an isolated local database. Never change the source files. Keep private evidence local and redact documentation. Mark unsupported scenarios blocked and request guidance. No application results exist.

1. **P0 gate**. Every §24 P0 item must pass §29 including schema, migrations, enforced rules, role and ownership checks, functional API, connected accessible UI with loading and errors, updated documentation, passing automated tests and verified end-to-end behavior. Each of four core models additionally needs successful training, baseline comparison, recorded metrics, saved artifact, verified inference, visible predictions and documented limitations. A fallback alone cannot pass this gate.
2. **Full demonstration gate**. Run §30 steps 1–33 in order against a fresh demo database with historical training data. Keep trace IDs, screenshots, model versions, stock deltas and balances. Report each blocked or failed step. Verify P1 paths independently even when the scenario offers alternatives.
3. **Delivery gate**. Reproduce setup, CI checks and production build. Complete all twenty §27 README topics and model reports with evidence, demo account instructions, known limitations and remaining priorities.

## Test ownership

Map every §22 backend case to Pytest with PostgreSQL, independent concurrent sessions and rollback assertions. Include login/reset, suspension, CSRF, direct object and export isolation, product editing, partial receipts, stock races, cancellation, coupon restrictions and caps, duplicate replay, credit exposure, allocations, advances, reversals, P&L, exchange revisions, claim expiry, serial mismatch, partial returns and damage. Verify provider failure leaves a committed sale intact. Test dataset integrity, cutoff leakage, training, reload, predictions, no data and forbidden access.

Cover all §22 browser flows in Playwright. Use four role accounts plus a second isolated customer, with development-only passwords configured privately. Exercise sign-in, role dashboards, product, customer and purchase creation, checkout, coupon, invoice download, return and filter drill-down. Check mobile, tablet, desktop, keyboard, empty/error states and session switching.

## Scenario checkpoints

- 1–8. Admin creates supplier, oil and serialized battery, PO and receipt. Assert no pre-receipt increase. Create credit customer and coupon.
- 9–16. Customer sees relevant recommendations with reasons, adds products, applies coupon, requests exchange, chooses address and submits. Pending estimate consumes no stock.
- 17–23. Admin inspects, customer accepts revision, admin confirms. Verify one reservation and redemption, invoice and dispatch once, serial linkage and preview.
- 24–28. Accountant verifies partial payment. Check debt, customer PDF, revenue and profit drill-down.
- 29–31. Process claim or return. Reconcile invoices, notes, payments, serials and saleable units.
- 32–33. Admin checks trained results and asks for a sourced summary. Compare to underlying records and repeat under customer restrictions.

## Arithmetic illustration only

Do not import or generate this example. Derive actual checks from approved distributor records.

One battery received at ₹600 cost, listed at ₹1,000. ₹100 coupon, illustrative 10% tax on ₹900, zero shipping. Exchange estimate ₹120 revised to ₹100. Obtain consent for ₹890 payable. With limit ₹1,000, remaining credit ₹110 on confirmation. Physical/reserved/available moves from 1/0/1 to 1/1/0 to 0/0/0 at dispatch. Revenue ₹900, COGS ₹600, gross profit ₹300. Allocate ₹400 verified payment, debt ₹490. Full accepted undamaged return with old battery retained under demo policy gives ₹890 settlement, clears ₹490 debt and permits ₹400 refund once. Net sales and COGS return to zero. Physical and available both 1. Repeat with damaged return, physical 1, damaged 1, available 0. Replaying commands changes nothing.
