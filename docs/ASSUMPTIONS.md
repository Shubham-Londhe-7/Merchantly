# Operating assumptions and open decisions

§5 defaults apply subject to the [owner overrides](../AGENTS.md). One distributor, multiple suppliers, garages, retailers, industrial businesses, workshops and individuals. Common base prices with coupon discounts only. Sealed packages including drums, integer units, serial-tracked batteries. INR, English, Asia/Kolkata, DD/MM/YYYY. Direct orders and quotations, configurable credit limits, terms and GST fields. Record cash, UPI and bank transfers with manual verification. Credit is deferred settlement, never a cash receipt. Manual dispatch and delivery. Future gateway references and organization keys supported. If distributor history is missing, report the gap and wait for owner direction.

## Proposed demo policies pending review

| Ambiguity | Proposed behavior and consequence |
|---|---|
| §30 creates a new customer before personalized recommendations | Use stated category and current browsing preferences for cold start. Label popularity if no signal. Also demonstrate trained ranking on a returning customer. |
| Checkout before inspection vs final credit | Pending orders hold no stock or coupon. Inspect before confirmation. Rejection means zero credit. Require customer acceptance of any changed payable, then revalidate stock, coupon and credit. If unavailable, return a conflict and offer revision. |
| Credit exposure and terms | Admin approves credit sales within limit. Default zero credit until assigned. Count unpaid posted balances plus confirmed uninvoiced credit commitments exactly once. Terms start on invoice date. Unallocated advances stay separate. |
| Recognition and valuation | Issue invoice and dispatch in one posting transaction for the demo. One full shipment per order initially. Record noncredit prepayments as advances. Moving weighted average including allocated inbound freight, exclude recoverable tax. Recognize net merchandise revenue at dispatch. Outbound shipping treated as pass-through. |
| Tax and exchange | Demo uses tax-exclusive line prices, coupon before tax, exchange after tax as separate noncash consideration. Allocate coupon proportionally over eligible value and exchange over eligible batteries. Round half up to paise, distribute residual by largest remainder then line ID. No GST compliance claim. |
| Returns after exchange | Reverse original net merchandise, tax and cost by accepted quantity. Retain old battery separately and reverse its allocated credit against the return settlement. Offset open debt first, refund only remaining verified cash entitlement. Flag disputes for manual review. |
| Cancellation and failed delivery | Release holds and void redemption before dispatch. After dispatch require return inspection and compensating records. Failed delivery alone changes no inventory. |
| Warranty and campaigns | Snapshot coverage from invoicing. Admin reviews disputed eligibility, replacements and return windows. One coupon, cancelled uses restored, first order tested against noncancelled confirmed history. Require recorded promotional consent. |
| §10 CRM predictions vs §8 restrictions | Admin sees all. Accountant sees financial risk. Sales sees permitted operational fields only. Customer sees own eligible recommendations only. |

Before commercial use confirm GST jurisdiction, rates, numbering and rounding, fiscal year (demo April–March), freight and exchange accounting, old battery disposition, refund windows, warranty transfer rules, credit overrides, data retention and provider consent. These are demo assumptions, not verified commercial policies.
