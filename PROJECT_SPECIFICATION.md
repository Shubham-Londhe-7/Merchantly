# DISTRIBIQ — AI-POWERED ENTERPRISE COMMERCE AND DISTRIBUTION MANAGEMENT SYSTEM

## 1. ROLE AND RESPONSIBILITIES

Act as a senior software architect, enterprise application developer,
full-stack engineer, AI/ML engineer, database architect, UI/UX designer
and DevOps engineer with extensive industry experience.

Your responsibility is to design, develop, test and document a complete,
functional, scalable and maintainable AI-powered enterprise commerce
application named "DistribIQ".

Approach this project as a real-world commercial software product
developed for an industrial oil and automotive battery distribution
business.

The application must be suitable for:

- Real-world business operations.
- Enterprise commerce management.
- Business intelligence and predictive analytics.
- AI/ML experimentation and deployment.
- Professional software engineering portfolio.
- Technical interviews and project demonstrations.
- Future commercial expansion.

Develop working features with real database integration, functional
business logic, interactive dashboards and genuine machine learning
implementations.

Do not create a frontend-only prototype, disconnected pages, hardcoded
analytics, fake AI responses or non-functional buttons.

Every implemented feature must work end to end.


# 2. PROJECT INFORMATION

Project Name: DistribIQ

Project Title:
AI-Powered Enterprise Commerce and Distribution Management System

Business Domain:
B2B Commerce, Industrial Distribution, Supply Chain, Financial Analytics,
Customer Relationship Management and Artificial Intelligence.

Business Type:
Distributor and supplier of industrial oils, lubricants and automotive
batteries.

Development Team: 2 developers.

Development Timeline: Maximum 7 days for the initial MVP.

Infrastructure Budget: Keep as close to zero as possible.

Primary Currency: Indian Rupee (INR).

Default Timezone: Asia/Kolkata.

Default Language: English.

Default Date Format: DD/MM/YYYY.

Platform: Responsive web application.

Architecture: Modular monolith with integrated machine learning services.


# 3. PRIMARY BUSINESS OBJECTIVE

Develop a centralized intelligent enterprise application that enables
the distributor to:

1. Manage customers and their business information.
2. Manage customer billing and delivery addresses.
3. Maintain customer outstanding balances.
4. Manage suppliers and supplier purchases.
5. Manage industrial oil and battery products.
6. Track available product stock.
7. Manage sales orders and invoices.
8. Monitor revenue, expenses, profit and loss.
9. Analyze sales trends.
10. Manage supply chain and deliveries.
11. Provide customers with an online shopping experience.
12. Recommend products based on purchase history.
13. Manage coupons and discounts.
14. Manage old battery exchange transactions.
15. Manage warranty claims.
16. Manage damaged products.
17. Manage product returns and refunds.
18. Send WhatsApp and email notifications.
19. Implement authentication and role-based authorization.
20. Predict future product demand.
21. Analyze customer purchasing behavior.
22. Predict delayed customer payments.
23. Provide intelligent business insights.
24. Provide an AI-powered business assistant.
25. Automate repetitive business operations where appropriate.


# 4. CONFIRMED BUSINESS CONSTRAINTS

The following requirements are confirmed and must be respected:

- The business sells industrial oils and automotive batteries.
- The business accepts old batteries in exchange for new batteries.
- The business does not sell loose oil from large drums.
- Oil products are sold in predefined packaging units.
- Warranty claims must be supported.
- Damaged product management must be supported.
- Product returns and refunds must be supported.
- Discounts must be managed through a coupon system.
- WhatsApp notifications are required.
- Email notifications are required.
- Python must be used for backend and AI/ML development.
- React and TypeScript must be used for frontend development.
- Native mobile application development is currently excluded.
- Dedicated warehouse management is excluded.
- Employee performance management is excluded.
- Basic product stock tracking is required.
- Infrastructure costs must remain minimal.

Do not introduce warehouse locations, racks, bins, warehouse workers,
employee performance scoring, employee attendance or HR management.

Administrative users and staff accounts are still required for
authentication and authorization.


# 5. CONFIGURABLE BUSINESS ASSUMPTIONS

Use the following defaults unless the project owner provides
different requirements.

Document these assumptions in docs/ASSUMPTIONS.md.

- Support one distributor organization initially.
- Support multiple suppliers.
- Support customers including garages, retailers, industrial businesses,
  workshops and individual buyers.
- Use common base selling prices with coupon-based discounts.
- Support credit sales.
- Support configurable customer credit limits.
- Support configurable payment terms.
- Support configurable GST invoice fields.
- Support direct customer orders and quotation requests.
- Support cash, UPI, bank transfer and credit payment recording.
- Use manual payment verification initially.
- Support manual dispatch and delivery tracking.
- Generate realistic synthetic historical data when real data is absent.
- Keep the database ready for future organizational expansion.
- Allow future payment gateway integration.

Do not claim that invoice generation is legally compliant until the
applicable business and taxation requirements are verified.

Do not block initial development for non-critical unanswered questions.


# 6. TECHNOLOGY STACK

Use the following technology stack.

## Frontend

- Next.js with App Router
- React
- TypeScript
- Tailwind CSS
- Shadcn UI
- Lucide React icons
- Recharts
- TanStack Query
- TanStack Table
- React Hook Form
- Zod
- Zustand where necessary

## Backend

- Python
- FastAPI
- Pydantic
- SQLAlchemy 2.x
- Alembic
- PostgreSQL
- Uvicorn
- Secure authentication using HTTP-only cookies
- Argon2id password hashing
- Role-Based Access Control
- Background tasks for lightweight asynchronous operations

## AI and Machine Learning

- Pandas
- NumPy
- Scikit-learn
- XGBoost
- SciPy
- MLxtend
- Joblib
- Matplotlib
- Seaborn
- SHAP where appropriate
- Sentence Transformers where resources permit

## Generative AI

- Provider-independent LLM integration.
- Support Gemini API through environment variables.
- Support local Ollama models when available.
- Retrieval-Augmented Generation where feasible.
- PostgreSQL pgvector as an optional semantic retrieval extension.
- Authorized business tool calling.
- Deterministic fallback analytics when no LLM is configured.

## Other Technologies

- ReportLab for PDF generation.
- OpenPyXL for Excel exports.
- SMTP for email notifications.
- WhatsApp Cloud API integration.
- Docker and Docker Compose.
- GitHub Actions.
- Pytest.
- Playwright.
- Ruff.
- ESLint and Prettier.

Use mutually compatible, maintained dependency versions and commit
dependency lockfiles.

Avoid unnecessary infrastructure complexity during the initial MVP.

Do not introduce Kubernetes, Kafka, distributed microservices or
mandatory paid services.


# 7. SYSTEM ARCHITECTURE

Implement a modular monolithic architecture.

System flow:

Frontend
    -> FastAPI REST API
    -> Authentication and Authorization
    -> Business Service Layer
    -> Repository / Database Layer
    -> PostgreSQL

Machine Learning flow:

PostgreSQL Historical Data
    -> Data Extraction
    -> Data Validation
    -> Data Preprocessing
    -> Feature Engineering
    -> Model Training
    -> Model Evaluation
    -> Model Persistence
    -> Prediction Service
    -> API
    -> Interactive Dashboard

Generative AI flow:

User Question
    -> Authorization Check
    -> Intent Identification
    -> Authorized Business Tools / Document Retrieval
    -> Grounded Response Generation
    -> Tables, Insights and Charts

Maintain separation between:

- API routes.
- Request and response schemas.
- Database models.
- Business rules.
- Database queries.
- Machine learning logic.
- Notification services.
- External integrations.
- Frontend components.

Avoid placing all application logic inside route handlers or a
single main.py file.


# 8. USER ROLES AND AUTHORIZATION

Implement four primary roles.

## 8.1 ADMIN / BUSINESS OWNER

Permissions:

- Full business dashboard access.
- Manage users and roles.
- Manage customers.
- Manage suppliers.
- Manage products.
- Manage purchases.
- Manage sales.
- Manage coupons.
- Manage stock.
- View financial reports.
- Approve credit transactions.
- Manage payments.
- Approve refunds.
- Manage warranty claims.
- Manage battery exchanges.
- View all AI predictions.
- Configure business settings.
- Access audit logs.

## 8.2 SALES STAFF

Permissions:

- View authorized dashboard.
- Manage assigned or authorized customers.
- View product catalogue.
- View available stock.
- Create quotations.
- Create customer orders.
- Generate authorized invoices.
- Apply eligible coupons.
- Submit payment records for verification.
- Initiate returns.
- Initiate warranty claims.
- Track deliveries.

Restrict access to sensitive financial information, profit margins
and administrative configuration.

## 8.3 ACCOUNTANT

Permissions:

- View financial dashboard.
- Manage payment records.
- Manage customer outstanding balances.
- Manage supplier payments.
- Record expenses.
- View invoices.
- Generate financial reports.
- Process approved refunds.
- View profit and loss.
- View financial predictions.

## 8.4 CUSTOMER

Permissions:

- Manage own profile.
- Manage own addresses.
- Browse products.
- View eligible pricing.
- View personalized recommendations.
- Add products to cart.
- Apply eligible coupons.
- Place orders.
- Request quotations.
- View own invoices.
- View own outstanding balance.
- View own payment history.
- Request battery exchange.
- Request product return.
- Submit warranty claim.
- Track own deliveries.
- Use authorized customer AI assistant.

Enforce permissions on backend endpoints.

Never rely exclusively on frontend route visibility.

Customers must never access another customer's information,
invoices, outstanding balances, recommendations or orders.


# 9. DATABASE DESIGN

Use PostgreSQL with normalized relational database design.

Implement appropriate:

- Primary keys.
- Foreign keys.
- Unique constraints.
- Check constraints.
- Composite indexes.
- Transaction management.
- Created and updated timestamps.
- Audit fields.
- Status enums or constrained status fields.
- Pagination support.
- Soft deletion for appropriate master records.
- Historical snapshots for financial transactions.

Use UUID or another consistent identifier strategy.

Use Decimal and PostgreSQL NUMERIC types for monetary calculations.

Never use floating-point arithmetic for financial amounts.

Store timestamps consistently in UTC and display them in the
configured business timezone.


## 9.1 AUTHENTICATION TABLES

Create:

- users
- roles
- permissions
- role_permissions
- user_sessions
- password_reset_tokens
- audit_logs

Users should include:

- id
- full_name
- email
- phone_number
- password_hash
- role_id
- is_active
- last_login
- created_at
- updated_at


## 9.2 CUSTOMER TABLES

Create:

- customers
- customer_addresses
- customer_contacts where required
- customer_credit_limits

Customer fields:

- customer_id
- user_id
- customer_code
- business_name
- contact_person
- customer_category
- email
- phone_number
- alternate_phone
- gst_number
- credit_limit
- payment_term_days
- registration_date
- status
- notes

Address fields:

- address_type
- address_line_1
- address_line_2
- landmark
- city
- state
- country
- postal_code
- is_default

Support multiple billing and delivery addresses.

Calculate outstanding balances through invoices, payments,
payment allocations and credit notes.

Avoid independently editable outstanding balance fields.


## 9.3 SUPPLIER TABLES

Create:

- suppliers
- supplier_products
- supplier_contacts
- supplier_payments

Supplier fields:

- supplier_code
- company_name
- contact_person
- phone
- email
- gst_number
- address
- payment_terms
- lead_time_days
- status

Maintain supplier purchasing history and outstanding balances.


## 9.4 PRODUCT TABLES

Create:

- categories
- brands
- products
- product_variants
- product_images
- oil_specifications
- battery_specifications
- product_serials

Common product fields:

- product_id
- product_name
- sku
- barcode
- category_id
- brand_id
- description
- purchase_cost
- selling_price
- tax_rate
- hsn_code
- unit_of_measurement
- minimum_stock_level
- image_url
- warranty_months
- is_active

Industrial oil fields:

- oil_type
- viscosity_grade
- packaging_size
- packaging_unit
- application_type
- specification_standard
- manufacturer

Support packaged oil products such as:

- 1 litre
- 5 litres
- 10 litres
- 20 litres
- Sealed drums

Do not implement loose oil dispensing.

Battery fields:

- battery_type
- capacity_ah
- voltage
- vehicle_category
- compatibility
- warranty_period
- exchange_eligible
- default_exchange_value
- manufacturer

Track individual battery serial numbers.

Keep serial number history associated with purchases,
sales, replacements and warranty claims.


## 9.5 STOCK TABLES

Create:

- stock_balances
- stock_movements
- stock_reservations

Support the following movement types:

- PURCHASE_RECEIPT
- SALE_DISPATCH
- SALES_RETURN
- PURCHASE_RETURN
- DAMAGED
- ADJUSTMENT
- WARRANTY_REPLACEMENT

Maintain:

- Physical stock quantity.
- Reserved quantity.
- Available quantity.
- Damaged quantity.
- Reorder threshold.

Available stock must exclude reserved and unsaleable quantities.

Ensure damaged inventory is excluded exactly once.

Every stock mutation must create a traceable movement.

Prevent overselling using database transactions and appropriate
concurrency control.

Do not implement dedicated warehouse management.


## 9.6 PURCHASE TABLES

Create:

- purchase_orders
- purchase_order_items
- goods_receipts
- goods_receipt_items
- purchase_returns
- purchase_return_items
- supplier_invoices
- supplier_payment_allocations

Support:

- Purchase order number.
- Supplier.
- Purchase date.
- Expected delivery.
- Purchase items.
- Quantity.
- Unit cost.
- Tax.
- Transportation charges.
- Received quantity.
- Pending quantity.
- Payment status.
- Purchase status.


## 9.7 SALES TABLES

Create:

- quotations
- quotation_items
- sales_orders
- sales_order_items
- invoices
- invoice_items
- carts
- cart_items

Sales order fields:

- order_number
- customer_id
- order_date
- billing_address_snapshot
- delivery_address_snapshot
- subtotal
- coupon_discount
- exchange_credit
- tax_amount
- shipping_charge
- grand_total
- payment_status
- order_status
- created_by

Store historical selling prices, discounts, product costs and tax
details on transaction line items.

Changing a product price must never change previous invoices.


## 9.8 FINANCE TABLES

Create:

- payments
- payment_allocations
- expenses
- expense_categories
- credit_notes
- debit_notes
- refunds

Implement:

- Customer payments.
- Supplier payments.
- Invoice settlement.
- Partial payments.
- Advance payments.
- Payment allocation.
- Customer outstanding.
- Supplier outstanding.
- Expenses.
- Credit notes.
- Refund records.

Prevent duplicate payment processing.

Maintain an auditable financial transaction history.

Use explicit reversal records for corrections to completed
financial transactions.


## 9.9 COUPON TABLES

Create:

- coupons
- coupon_redemptions
- coupon_products
- coupon_categories
- coupon_customers

Coupon fields:

- coupon_code
- description
- discount_type
- discount_value
- maximum_discount
- minimum_order_value
- start_date
- expiry_date
- total_usage_limit
- per_customer_limit
- first_order_only
- is_active

Support percentage and fixed-value discounts.


## 9.10 AFTER-SALES TABLES

Create:

- battery_exchanges
- warranty_claims
- claim_documents
- product_returns
- product_return_items
- damaged_products
- refunds

Maintain statuses, reasons, approval information,
original invoice references and resolution history.


## 9.11 SUPPLY CHAIN TABLES

Create:

- shipments
- shipment_items
- shipment_events

Include:

- Order reference.
- Tracking number.
- Transporter.
- Dispatch date.
- Estimated delivery date.
- Actual delivery date.
- Delivery status.
- Delivery charges.
- Proof of delivery.
- Delivery remarks.


## 9.12 AI AND SYSTEM TABLES

Create where required:

- model_versions
- demand_forecasts
- customer_segments
- product_recommendations
- payment_risk_predictions
- prediction_logs
- chat_sessions
- chat_messages
- notifications
- notification_templates
- notification_deliveries
- business_settings

Document the final database schema using an ER diagram.

Create database migrations using Alembic.

Do not depend on automatic table creation during production startup.


# 10. FUNCTIONAL MODULES

## MODULE 1: AUTHENTICATION

Implement:

- Login.
- Customer registration.
- Logout.
- Forgot password.
- Reset password.
- Protected routes.
- Role-based dashboards.
- Session expiration.
- Account activation and suspension.
- Profile editing.
- Password change.
- Audit history.

Public registration must create customer accounts only.

Administrative roles must be assigned by authorized administrators.


## MODULE 2: CUSTOMER MANAGEMENT

Implement a complete CRM module.

Features:

- Add customer.
- Edit customer.
- Search customers.
- Filter customers.
- View customer profile.
- Manage multiple addresses.
- View purchase history.
- View payment history.
- View outstanding amount.
- View invoices.
- View returns.
- View warranty claims.
- Assign credit limit.
- Configure payment terms.
- Export customer records.

Customer details page should contain:

- Customer overview.
- Total purchase value.
- Total paid amount.
- Outstanding amount.
- Available credit.
- Number of orders.
- Average order value.
- Last purchase date.
- Customer segment.
- Payment delay prediction.
- Recommended products.
- Transaction timeline.


## MODULE 3: SUPPLIER MANAGEMENT

Implement:

- Supplier registration.
- Supplier editing.
- Supplier product mapping.
- Purchase history.
- Supplier outstanding.
- Supplier payment history.
- Supplier delivery lead times.
- Supplier cost comparison.
- Supplier return history.
- Basic supplier analytics.


## MODULE 4: PRODUCT MANAGEMENT

Implement:

- Create product.
- Edit product.
- Product images.
- Product categories.
- Product brands.
- Product specifications.
- SKU management.
- Barcode support.
- Product variants.
- Packaged oil quantities.
- Battery serial numbers.
- Warranty details.
- Available stock.
- Product status.
- Product search.
- Advanced filtering.
- Excel/CSV import and export.

Show product-specific fields dynamically based on selected category.


## MODULE 5: PURCHASE MANAGEMENT

Purchase workflow:

Create Purchase Order
-> Select Supplier
-> Add Products
-> Enter Quantities and Costs
-> Confirm Purchase
-> Receive Products
-> Inspect Received Products
-> Update Stock
-> Record Supplier Invoice
-> Record Supplier Payment
-> Update Supplier Outstanding

Support:

- Draft purchases.
- Confirmed purchase orders.
- Partial receiving.
- Full receiving.
- Purchase returns.
- Supplier payment recording.
- Transportation charges.
- Purchase analytics.

Stock must increase only when products are actually received.


## MODULE 6: STOCK MANAGEMENT

Implement a lightweight stock management module.

Features:

- Current available stock.
- Reserved stock.
- Damaged stock.
- Low stock alerts.
- Out-of-stock products.
- Stock movement history.
- Manual stock adjustment with reason.
- Product stock valuation.
- AI demand forecast.
- Suggested reorder quantity.

Do not implement warehouse-specific functionality.


## MODULE 7: SALES MANAGEMENT

Support orders from:

- Admin.
- Sales staff.
- Customer portal.

Order lifecycle:

DRAFT
PENDING_APPROVAL
CONFIRMED
PROCESSING
DISPATCHED
DELIVERED
COMPLETED
CANCELLED

Manage returns through separate return records.

Implement:

- Customer selection.
- Product search.
- Add order items.
- Quantity validation.
- Pricing calculation.
- Coupon application.
- Battery exchange.
- Tax calculation.
- Shipping charges.
- Credit limit validation.
- Order confirmation.
- Stock reservation.
- Invoice generation.
- Dispatch.
- Delivery confirmation.
- Payment recording.

Release reserved stock on cancellation.

Do not decrease physical stock twice during confirmation and dispatch.

Validate all business calculations on the backend.


## MODULE 8: COUPON MANAGEMENT

Implement a complete coupon engine.

Supported coupon types:

- Percentage discount.
- Fixed amount discount.
- First-order coupon.
- Customer-specific coupon.
- Product-specific coupon.
- Category-specific coupon.
- Minimum-order-value coupon.
- Bulk purchase coupon.
- Festival offer.
- Loyalty coupon.

Coupon validation:

1. Check coupon existence.
2. Check active status.
3. Check start and expiry dates.
4. Check customer eligibility.
5. Check minimum order value.
6. Check eligible products.
7. Check category restrictions.
8. Check first-order condition.
9. Check total usage limit.
10. Check per-customer usage limit.
11. Calculate applicable discount.
12. Apply maximum discount cap.
13. Prevent negative order totals.
14. Record redemption transactionally.

Use one coupon per order by default.

Prevent repeated requests from consuming multiple coupon uses.

Allocate discounts to eligible order lines for correct refunds.

Coupon analytics:

- Total redemptions.
- Total discount given.
- Orders using coupons.
- Revenue associated with coupons.
- Most popular coupons.
- Customer-specific redemption history.


## MODULE 9: OLD BATTERY EXCHANGE

Implement a dedicated old battery exchange workflow.

Customer flow:

Select New Battery
-> Enable Exchange Option
-> Enter Old Battery Details
-> View Estimated Exchange Value
-> Place Order
-> Physical Inspection
-> Approve Exchange Value
-> Confirm Final Amount
-> Complete Exchange

Capture:

- Customer.
- Order.
- New battery.
- Old battery brand.
- Old battery capacity.
- Old battery type.
- Old battery condition.
- Customer-declared condition.
- Estimated exchange value.
- Approved exchange value.
- Inspection status.
- Collection date.
- Remarks.
- Handover or recycling details.

Exchange statuses:

- REQUESTED
- UNDER_INSPECTION
- APPROVED
- REJECTED
- COLLECTED
- CLOSED

Display estimated exchange credits separately from approved credits.

If the final credit differs from the estimate, obtain customer
confirmation before completing the revised transaction.

Do not treat collected old batteries as new saleable inventory.


## MODULE 10: WARRANTY MANAGEMENT

Implement warranty tracking for batteries and eligible products.

Features:

- Track individual battery serial numbers.
- Associate warranty with original invoice.
- Purchase date.
- Warranty duration.
- Warranty expiry date.
- Warranty eligibility.
- Customer complaint.
- Supporting image upload.
- Inspection details.
- Supplier claim reference.
- Replacement product serial number.
- Resolution details.

Warranty claim statuses:

- SUBMITTED
- UNDER_REVIEW
- INSPECTION_REQUIRED
- APPROVED
- REJECTED
- REPLACED
- REPAIRED
- CLOSED

Prevent duplicate active claims for the same issue where appropriate.

Keep original and replacement product history available.


## MODULE 11: RETURNS, REFUNDS AND DAMAGED PRODUCTS

Implement:

- Full order returns.
- Partial returns.
- Product replacement.
- Damaged product reporting.
- Wrong product delivery.
- Return approval.
- Refund approval.
- Refund processing.
- Credit note generation.
- Return status tracking.

Return workflow:

Customer Request
-> Admin Review
-> Product Collection
-> Product Inspection
-> Accept or Reject
-> Restock or Mark Damaged
-> Refund or Replacement
-> Close Request

Validate that returned quantities do not exceed originally purchased
quantities minus previous accepted returns.

Calculate refunds using actual discounted line-item amounts.

Handle exchange credits and previous refunds explicitly.

Do not return damaged products to saleable stock.


## MODULE 12: FINANCIAL MANAGEMENT

Implement:

- Sales revenue.
- Purchase expenses.
- Cost of goods sold.
- Gross profit.
- Operating expenses.
- Operating profit.
- Profit margins.
- Customer outstanding.
- Supplier outstanding.
- Payment collection.
- Payment history.
- Cash inflow and outflow.
- Refund expenses and adjustments.
- Product profitability.
- Customer profitability.

Use a consistent documented inventory costing method.

Prefer moving weighted average cost for the MVP.

Preserve historical unit costs on sales transactions.

Financial formulas:

Net Sales =
Recognized Sales Revenue
- Applicable Discounts
- Sales Returns

Gross Profit =
Net Sales - Cost of Goods Sold

Gross Profit Margin =
(Gross Profit / Net Sales) * 100

Operating Profit =
Gross Profit - Operating Expenses

Operating Profit Margin =
(Operating Profit / Net Sales) * 100

Customer Outstanding =
Outstanding Posted Invoices
- Allocated Payments
- Applicable Credit Notes

Handle advance payments separately.

Available Credit =
Credit Limit - Applicable Credit Exposure

Handle zero revenue without dividing by zero.

Track receivables using ageing buckets:

- Not yet due
- 1 to 30 days overdue
- 31 to 60 days overdue
- 61 to 90 days overdue
- More than 90 days overdue

Calculate overdue days using invoice due dates.

Distinguish realized payments from sales revenue.

Do not count collected GST as business revenue.

Keep exchange credits separate from promotional discounts.

Use explicit accounting assumptions and document limitations.


## MODULE 13: INVOICE AND REPORT GENERATION

Generate professional downloadable PDF invoices containing:

- Business logo.
- Business name.
- Business address.
- Contact information.
- Configurable GST details.
- Unique invoice number.
- Invoice date.
- Customer details.
- Billing address.
- Delivery address.
- Product descriptions.
- HSN codes.
- Quantities.
- Unit prices.
- Coupon discounts.
- Applicable taxes.
- Exchange credit.
- Delivery charges.
- Final amount.
- Paid amount.
- Outstanding amount.
- Payment terms.

Support PDF and Excel reports for:

- Sales.
- Purchases.
- Customer outstanding.
- Supplier outstanding.
- Stock.
- Profit and loss.
- Expenses.
- Returns.
- Battery exchanges.
- Warranty claims.


## MODULE 14: SUPPLY CHAIN AND DELIVERY

Implement:

- Incoming purchase tracking.
- Expected supplier deliveries.
- Supplier lead time.
- Pending purchase orders.
- Customer order dispatch.
- Transporter details.
- Delivery tracking number.
- Estimated delivery.
- Delivery charges.
- Proof of delivery.
- Delivery confirmation.
- Failed delivery status.
- Shipment history.

Shipment lifecycle:

PENDING
READY_FOR_DISPATCH
DISPATCHED
IN_TRANSIT
OUT_FOR_DELIVERY
DELIVERED
FAILED
RETURNED

Provide a visual delivery timeline.

Exclude warehouse and employee performance management.


## MODULE 15: CUSTOMER E-COMMERCE PORTAL

Create a separate customer-facing interface.

Customer pages:

1. Homepage.
2. Product catalogue.
3. Product details.
4. Search results.
5. Recommended products.
6. Buy again.
7. Shopping cart.
8. Checkout.
9. Available coupons.
10. Order confirmation.
11. My orders.
12. Delivery tracking.
13. My invoices.
14. Outstanding payments.
15. Payment history.
16. Warranty claims.
17. Battery exchange.
18. Returns and refunds.
19. Saved addresses.
20. Profile settings.
21. Customer AI assistant.

Customer product catalogue must support:

- Search.
- Category filters.
- Brand filters.
- Price sorting.
- Packaging size filters.
- Oil viscosity filters.
- Battery capacity filters.
- Product availability.
- Product specifications.
- Related products.
- Personalized recommendations.

Customers must be able to reorder previously purchased products easily.

Prevent customers from checking out with unavailable quantities.

Validate product compatibility before recommending technical
substitutes.


# 11. MACHINE LEARNING AND ARTIFICIAL INTELLIGENCE

AI and ML are major differentiators of this project.

Implement genuine machine learning pipelines using stored business
data.

Do not display randomly generated predictions as trained ML results.

Prioritize the first four models for the seven-day MVP.


## MODEL 1: PRODUCT DEMAND AND SALES FORECASTING

Business objective:

Predict future demand for individual products and overall business
sales.

Algorithms:

- Historical moving average baseline.
- Seasonal naive baseline.
- XGBoost regression.
- Random Forest regression if useful.

Input features:

- Product ID or encoded product features.
- Category.
- Historical sales quantities.
- Previous day demand.
- Previous week demand.
- Previous month demand.
- Rolling 7-day average.
- Rolling 30-day average.
- Day of week.
- Month.
- Seasonal patterns.
- Historical selling price.
- Previous discounts.
- Stock availability.
- Historical stockout indicators.
- Supplier lead time.

Forecast periods:

- Next 7 days.
- Next 30 days.
- Next 90 days when sufficient data is available.

Outputs:

- Predicted demand.
- Historical sales.
- Predicted sales revenue.
- Suggested reorder quantity.
- Estimated stockout date.
- Demand trend.
- Forecast generation timestamp.

Use time-based validation.

Never shuffle future observations into the training data.

Construct lag and rolling features using only historical values.

Evaluation metrics:

- MAE.
- RMSE.
- WAPE.

Compare model performance against the baseline.

Display actual versus predicted demand using interactive charts.

Suggested reorder quantity must consider:

- Forecasted demand during the replenishment period.
- Supplier lead time.
- Safety stock.
- Current available stock.
- Confirmed incoming purchases.
- Existing backorders.

Never recommend a negative purchase quantity.


## MODEL 2: PERSONALIZED PRODUCT RECOMMENDATION SYSTEM

Create a hybrid recommendation engine.

Approach 1: Content-based filtering.

Use:

- Product category.
- Brand.
- Product specifications.
- Price range.
- Oil viscosity.
- Packaging size.
- Battery capacity.
- Product descriptions.

Apply:

- TF-IDF or structured feature encoding.
- Cosine similarity.

Approach 2: Collaborative filtering.

Use:

- Customer-product interaction matrix.
- Purchase quantity.
- Purchase frequency.
- Recency.
- Customer similarity.
- Item-item similarity.

Approach 3: Repeat purchase prediction.

Use historical purchase intervals to identify products customers
may need to purchase again.

Approach 4: Market basket analysis.

Use association rules to recommend complementary products.

Provide:

- Recommended for you.
- Frequently bought together.
- Similar products.
- Buy again.
- Time to reorder.
- Popular products in your category.

Implement cold-start recommendations for new customers.

Filter unavailable products.

Apply technical compatibility rules for battery and oil products.

Explain recommendation reasons in user-friendly language.

Example:

"Recommended because you frequently purchase 20L hydraulic oil."

Evaluate using:

- Precision@K.
- Recall@K.
- NDCG@K where feasible.

Use historical holdout interactions for evaluation.


## MODEL 3: CUSTOMER SEGMENTATION

Implement RFM analysis and K-Means clustering.

RFM means:

Recency:
Days since last completed purchase.

Frequency:
Number of completed purchases.

Monetary:
Total eligible customer spending.

Additional optional features:

- Average order value.
- Purchase interval.
- Product diversity.
- Return frequency.
- Payment delay.

Steps:

1. Extract customer transaction history.
2. Clean invalid records.
3. Construct RFM features.
4. Handle outliers where appropriate.
5. Apply scaling.
6. Evaluate candidate cluster counts.
7. Apply K-Means.
8. Evaluate silhouette score.
9. Interpret cluster characteristics.
10. Assign descriptive customer segments.

Possible segments:

- High-value customers.
- Loyal customers.
- New customers.
- At-risk customers.
- Inactive customers.
- Frequent low-value customers.

Do not assume a fixed number of clusters without examining the data.

Display:

- Cluster distribution.
- Customer segment table.
- Interactive scatter plot.
- Segment-wise revenue.
- Suggested customer engagement strategies.


## MODEL 4: CUSTOMER PAYMENT DELAY PREDICTION

Objective:

Predict whether a customer invoice is likely to become overdue
within a defined prediction horizon.

Algorithms:

- Logistic Regression baseline.
- Random Forest Classifier.
- XGBoost Classifier where appropriate.

Features:

- Historical average payment delay.
- Previous overdue invoice count.
- Previous payment frequency.
- Current credit utilization.
- Current invoice amount.
- Customer relationship duration.
- Historical outstanding balance.
- Agreed payment terms.
- Historical purchase frequency.

Use information available at prediction time only.

Do not use future payment dates or future invoice outcomes
as model inputs.

Define the prediction target clearly.

Use only invoices with observable outcomes for model training.

Outputs:

- Estimated payment delay probability.
- Low, medium or high follow-up priority.
- Important contributing business factors.
- Recommended collection follow-up.

Evaluation:

- Precision.
- Recall.
- F1 score.
- ROC-AUC.
- PR-AUC where appropriate.
- Confusion matrix.

Predictions must support human review.

Never automatically reject a customer or credit application
based exclusively on model predictions.


## MODEL 5: MARKET BASKET ANALYSIS

Implement FP-Growth or Apriori using completed order transactions.

Calculate:

- Support.
- Confidence.
- Lift.

Identify product combinations.

Display:

- Frequently purchased together.
- Product bundle suggestions.
- Cross-selling opportunities.

Avoid showing weak or statistically unsupported associations.


## MODEL 6: PERSONALIZED COUPON RECOMMENDATIONS

Use:

- Customer segmentation.
- Purchase frequency.
- Average order value.
- Preferred categories.
- Previous coupon redemption history.
- Customer inactivity.
- Existing eligible coupons.

Recommend applicable coupons to customers.

Suggest customer engagement campaigns to administrators.

Respect product eligibility, usage limits, expiry dates and
business-defined margin constraints.

Label rule-based recommendations accurately.

Do not claim trained coupon prediction unless redemption
outcomes are available and evaluated.


## MODEL 7: AI BUSINESS ASSISTANT

Implement an intelligent conversational business assistant.

Support a configurable LLM provider.

Provide a business tool layer containing authorized functions such as:

- get_sales_summary
- get_profit_summary
- get_customer_outstanding
- get_overdue_invoices
- get_top_selling_products
- get_low_stock_products
- get_demand_forecast
- get_customer_segment
- get_recommendations
- get_supplier_summary
- get_order_status
- get_coupon_performance
- get_warranty_status

Example administrator questions:

- What were my total sales last month?
- Which five products generated the highest profit?
- Which customers have overdue invoices?
- Which products may run out of stock next week?
- What is the predicted demand for hydraulic oil?
- How much money is outstanding?
- Which coupons were most frequently used?
- Which products should I purchase next month?

Example customer questions:

- Where is my latest order?
- What is my outstanding amount?
- Which products should I reorder?
- Which coupons are available to me?
- Is my battery under warranty?

Requirements:

- Use actual authorized database records.
- Display clear response sources and date ranges.
- Support structured tables.
- Support chart responses where appropriate.
- Maintain conversation history for the authorized user.
- Prevent cross-customer information disclosure.
- Never execute unrestricted LLM-generated SQL.
- Use validated, allowlisted business functions.
- Require explicit confirmation for consequential actions.
- Provide a functional structured-query fallback when no LLM
  credentials are configured.

Optional RAG functionality:

- Upload product catalogues.
- Upload technical specification documents.
- Upload warranty policy documents.
- Extract document text.
- Split documents into chunks.
- Generate embeddings.
- Retrieve relevant document passages.
- Return grounded answers with document references.

Never fabricate business figures or claim unavailable information.


# 12. MACHINE LEARNING ENGINEERING STANDARDS

For every trained model implement:

- Data extraction.
- Data validation.
- Exploratory data analysis.
- Missing value handling.
- Feature engineering.
- Preprocessing pipelines.
- Model training.
- Baseline model comparison.
- Appropriate train/test separation.
- Model evaluation.
- Model persistence.
- Prediction API.
- Training metadata.
- Model version.
- Last trained timestamp.

Save trusted model artifacts using Joblib.

Do not load arbitrary user-uploaded model artifacts.

Store evaluation results in JSON or database records.

Provide separate commands for training and inference.

Avoid training models during every API request.

Ensure the application remains functional when ML models
have not yet been trained.

Display a clear unavailable-model state or documented baseline.

Include an ML dashboard displaying:

- Model name.
- Model version.
- Training date.
- Training dataset size.
- Evaluation metrics.
- Model status.
- Last prediction date.

Never invent model accuracy or performance improvements.


# 13. SYNTHETIC BUSINESS DATA GENERATION

If historical business data is unavailable, create a reproducible
synthetic dataset generator.

Use a configurable random seed.

Generate realistic Indian distribution business records.

Target demonstration dataset:

- 500 to 1,000 customers.
- 20 to 30 suppliers.
- 150 to 300 products.
- 2 to 3 years of historical transactions.
- 20,000 to 50,000 sales orders.
- Multiple products per order.
- 2,000 to 5,000 purchase orders.
- Payment history.
- Overdue invoices.
- Expenses.
- Coupons.
- Product returns.
- Warranty claims.
- Battery exchanges.

Support both small and full demonstration datasets.

Include realistic product categories:

Industrial Oils:

- Engine Oil.
- Hydraulic Oil.
- Gear Oil.
- Compressor Oil.
- Transformer Oil.
- Industrial Lubricants.
- Transmission Oil.

Batteries:

- Two-wheeler Batteries.
- Car Batteries.
- Commercial Vehicle Batteries.
- Inverter Batteries.
- Industrial Batteries.

Generate realistic customer types:

- Automobile garages.
- Industrial manufacturers.
- Automobile retailers.
- Workshops.
- Transport companies.
- Individual customers.

Use fictional business names and synthetic contact details.

Simulate:

- Seasonal demand.
- Customer preferences.
- Repeat purchase behavior.
- Monthly growth.
- Price variations.
- Supplier delivery delays.
- Customer payment delays.
- Customer inactivity.
- Product stockouts.
- Coupon usage.
- Product returns.
- Damaged products.

Preserve relational integrity.

Ensure purchases, sales, payments, stock movements and invoice
balances reconcile logically.

Make the synthetic data suitable for machine learning demonstrations.

Clearly identify synthetic data in the application and documentation.

Provide CSV and Excel import functionality for future real-world data.


# 14. FRONTEND DESIGN AND UI/UX

Develop a polished, modern, premium enterprise SaaS interface.

The application must feel like professional business software.

Design priorities:

- Clean visual hierarchy.
- Consistent spacing.
- Responsive layouts.
- Professional typography.
- Accessible contrast.
- High-quality data visualization.
- Fast navigation.
- Clear business workflows.
- Minimal unnecessary decoration.
- Consistent reusable components.

Design system:

Primary color: Deep Navy.
Accent color: Emerald Green.
Background: Soft neutral grey.
Cards: White with subtle borders.
Success: Green.
Warning: Amber.
Danger: Red.
Information: Blue.
Typography: Inter or Geist.
Icons: Lucide React.

Avoid:

- Excessive gradients.
- Oversized hero sections on business dashboards.
- Unnecessary glassmorphism.
- Excessive animations.
- Random color palettes.
- Emoji-based navigation icons.
- Oversized empty cards.
- Repetitive generic layouts.
- Non-functional placeholder buttons.

Use:

- Collapsible sidebar.
- Top navigation bar.
- Global search.
- Breadcrumbs.
- Date range filters.
- Notifications dropdown.
- User profile menu.
- Loading skeletons.
- Empty states.
- Error states.
- Confirmation dialogs.
- Toast notifications.
- Responsive data tables.
- Pagination.
- Sorting.
- Search.
- Export buttons.
- Light and dark modes where feasible.

Use Indian currency formatting.

Examples:

₹1,25,000
₹12,50,000
₹1.25 Cr

Maintain accurate underlying values.


# 15. ADMIN SIDEBAR AND PAGE STRUCTURE

Implement the following navigation.

OVERVIEW
- Dashboard

COMMERCE
- Products
- Categories
- Brands
- Coupons

CUSTOMERS
- Customer List
- Customer Details
- Customer Outstanding

SUPPLIERS
- Supplier List
- Supplier Details
- Supplier Outstanding

PURCHASES
- Purchase Orders
- Create Purchase
- Goods Received
- Purchase Returns

SALES
- Sales Orders
- Create Order
- Quotations
- Invoices

STOCK
- Available Stock
- Stock Movement History
- Low Stock Alerts

FINANCE
- Payments
- Expenses
- Profit and Loss
- Receivables
- Payables

AFTER SALES
- Warranty Claims
- Returns
- Refunds
- Damaged Products

BATTERY EXCHANGE
- Exchange Requests
- Collected Batteries

SUPPLY CHAIN
- Shipments
- Delivery Tracking

AI INTELLIGENCE
- Sales Forecasting
- Demand Forecasting
- Customer Segmentation
- Product Recommendations
- Payment Delay Prediction
- Market Basket Analysis
- Model Performance

AI ASSISTANT
- Business Assistant

REPORTS
- Sales Reports
- Purchase Reports
- Financial Reports
- Customer Reports
- Stock Reports

ADMINISTRATION
- Users and Roles
- Notifications
- Audit Logs
- Business Settings

Show navigation according to role permissions.

Exclude warehouse and employee performance sections.


# 16. ADMIN DASHBOARD

Create an interactive business intelligence dashboard.

Top KPI cards:

1. Total Revenue.
2. Gross Profit.
3. Operating Profit.
4. Total Outstanding.
5. Total Customers.
6. Total Orders.
7. Available Stock Value.
8. Predicted Next Month Sales.

Every KPI should support:

- Current value.
- Previous comparable period.
- Percentage change where defined.
- Trend direction.
- Appropriate navigation to supporting records.

Interactive charts:

1. Revenue versus profit line chart.
2. Monthly sales bar chart.
3. Actual versus forecasted demand.
4. Sales by product category.
5. Top-selling products.
6. Customer segmentation chart.
7. Outstanding ageing chart.
8. Payment collection trends.
9. Supplier performance summary.
10. Coupon usage analytics.
11. Battery exchange statistics.
12. Returns and warranty analysis.
13. Cash flow trends.
14. Product profitability comparison.

Filters:

- Today.
- Last 7 days.
- Last 30 days.
- Current month.
- Previous month.
- Current quarter.
- Current financial year.
- Custom date range.
- Product.
- Category.
- Customer.
- Supplier where applicable.

Ensure dashboard data comes from actual backend queries.

Implement chart tooltips, legends, filtering and drill-down navigation.

Include an AI Insights section showing:

- Predicted stockouts.
- Suggested product purchases.
- Predicted sales.
- Customers requiring payment follow-up.
- Repeat purchase opportunities.
- Slow-moving products.
- Customer retention opportunities.

Include recent activity:

- Recent orders.
- Latest payments.
- Low stock alerts.
- Pending returns.
- Pending warranty claims.


# 17. CUSTOMER PORTAL DESIGN

The customer interface should have a modern e-commerce appearance
while maintaining the DistribIQ brand identity.

Homepage sections:

- Search bar.
- Product categories.
- Personalized welcome.
- Recommended for you.
- Buy again.
- Active coupons.
- Popular products.
- Recently purchased products.
- Outstanding balance summary.
- Recent orders.

Product cards should display:

- Product image.
- Product name.
- Brand.
- Packaging or battery capacity.
- Selling price.
- Availability.
- Eligible offer.
- Quantity selector.
- Add to cart button.

Checkout page should display:

- Selected products.
- Quantity.
- Product subtotal.
- Coupon application.
- Exchange option.
- Delivery address.
- Payment method.
- Tax details.
- Shipping charges.
- Final amount.
- Confirm order button.

Build responsive layouts for desktop, tablet and mobile browsers.


# 18. NOTIFICATION SYSTEM

Implement a provider-based notification service.

Support:

- Email notifications using SMTP.
- WhatsApp notifications using WhatsApp Cloud API.
- In-app notifications.
- Development notification preview mode.

Notification events:

- Customer registration.
- Order confirmation.
- Invoice generation.
- Payment received.
- Payment reminder.
- Overdue invoice.
- Order dispatch.
- Delivery confirmation.
- Warranty update.
- Return approval.
- Refund update.
- Battery exchange approval.
- Low stock alerts.
- Coupon announcements where consent exists.

Requirements:

- Configurable message templates.
- Environment-based credentials.
- Notification logs.
- Delivery status.
- Retry handling.
- Failure handling.
- Duplicate notification prevention.
- Customer communication preferences.

Do not send real messages during development or seeding.

Default to notification preview mode until explicitly configured.

A failed notification must not invalidate a successfully completed
business transaction.


# 19. API DESIGN

Use versioned REST APIs.

Base path:

/api/v1

Create API groups including:

/auth
/users
/roles
/customers
/suppliers
/products
/categories
/brands
/stock
/purchases
/goods-receipts
/sales
/quotations
/orders
/cart
/invoices
/payments
/expenses
/outstanding
/coupons
/battery-exchanges
/warranty
/returns
/refunds
/damaged-products
/shipments
/dashboard
/reports
/analytics
/ml
/ai
/notifications
/settings

Example AI endpoints:

GET /api/v1/ml/forecast/sales
GET /api/v1/ml/forecast/products/{product_id}
GET /api/v1/ml/recommendations/me
GET /api/v1/ml/customer-segments
GET /api/v1/ml/payment-risk/{customer_id}
GET /api/v1/ml/market-basket
GET /api/v1/ml/model-metrics
POST /api/v1/ai/chat

Protect administrative prediction endpoints.

Provide:

- Request validation.
- Typed responses.
- Appropriate HTTP status codes.
- Consistent error responses.
- Pagination.
- Filtering.
- Sorting.
- API documentation through FastAPI OpenAPI.
- Idempotency for critical transaction creation where needed.

Generate a typed frontend API client where feasible.


# 20. PROJECT DIRECTORY STRUCTURE

Create a clean monorepo using the following structure.

DistribIQ/
    frontend/
        src/
            app/
                auth/
                admin/
                customer/
            components/
                ui/
                layout/
                charts/
                forms/
                tables/
            features/
                products/
                customers/
                suppliers/
                purchases/
                sales/
                finance/
                coupons/
                analytics/
                ai/
            hooks/
            services/
            stores/
            types/
            utils/
            lib/
        public/
        tests/
        package.json
        .env.example

    backend/
        app/
            main.py
            core/
                config.py
                security.py
                database.py
                permissions.py
            api/
                v1/
            models/
            schemas/
            repositories/
            services/
            dependencies/
            notifications/
            reports/
            integrations/
            ml/
            ai/
            utils/
        alembic/
        tests/
        requirements.txt
        .env.example

    machine_learning/
        datasets/
        notebooks/
        preprocessing/
        feature_engineering/
        forecasting/
        recommendations/
        segmentation/
        payment_prediction/
        market_basket/
        evaluation/
        training/
        artifacts/
        scripts/

    scripts/
        generate_data.py
        seed_database.py
        train_models.py

    docs/
        REQUIREMENTS.md
        ASSUMPTIONS.md
        ARCHITECTURE.md
        DATABASE.md
        API.md
        ML_DOCUMENTATION.md
        SETUP.md
        TESTING.md
        DEPLOYMENT.md
        TEAM_TASKS.md
        IMPLEMENTATION_STATUS.md

    infrastructure/
    .github/
        workflows/

    docker-compose.yml
    .gitignore
    .env.example
    AGENTS.md
    README.md

Adjust the structure where necessary to avoid redundant code.

Ensure the ML training package and backend inference code share
consistent preprocessing definitions.


# 21. SECURITY AND DATA INTEGRITY

Implement:

- Password hashing.
- Secure authentication.
- HTTP-only secure cookies where applicable.
- CSRF protection for cookie-based state-changing requests.
- Proper CORS configuration.
- Role-based authorization.
- Object-level authorization.
- Input validation.
- Parameterized database access.
- Authentication rate limiting.
- Secure file upload validation.
- Password reset token expiration.
- Audit logging.
- Environment variable configuration.
- Sensitive information redaction.
- Transaction-safe financial operations.
- Duplicate transaction prevention.
- Secure session expiration.

Never commit:

- API keys.
- Database passwords.
- Access tokens.
- SMTP credentials.
- Production credentials.
- Actual customer personal data.

Provide .env.example with safe placeholder values.

Validate all discounts, quantities, prices, permissions, credit limits
and transaction totals on the backend.

Do not trust monetary values supplied by the frontend.


# 22. TESTING REQUIREMENTS

Create automated tests for critical business workflows.

Authentication:

- Valid login.
- Invalid login.
- Unauthorized access.
- Role restrictions.
- Customer data isolation.

Products and stock:

- Product creation.
- Product editing.
- Purchase receipt.
- Stock reservation.
- Stock deduction.
- Stock release on cancellation.
- Insufficient stock rejection.
- Concurrent order protection.

Coupons:

- Valid coupon.
- Expired coupon.
- Invalid coupon.
- Minimum order failure.
- Customer restriction.
- Redemption limit.
- Maximum discount cap.
- Duplicate redemption prevention.

Finance:

- Invoice calculation.
- Partial payment.
- Outstanding balance calculation.
- Payment allocation.
- Credit limit validation.
- Profit calculation.
- Return adjustment.
- Refund calculation.

Battery exchange:

- Exchange request.
- Estimated value.
- Approval.
- Rejection.
- Revised payable amount.

Warranty and returns:

- Serial number verification.
- Warranty expiration.
- Duplicate return prevention.
- Damaged stock exclusion.
- Valid refund.

AI/ML:

- Dataset validation.
- Feature generation.
- Training pipeline execution.
- Model loading.
- Prediction output validation.
- No-data fallback.
- Unauthorized prediction access.

Frontend:

- Authentication flow.
- Admin dashboard.
- Product creation.
- Customer creation.
- Purchase creation.
- Customer checkout.
- Coupon application.
- Invoice download.
- Return request.
- Dashboard filter interaction.

Use Pytest for backend tests and Playwright for important browser flows.

Run available tests and fix failures before marking features complete.


# 23. DEVELOPMENT PLAN — SEVEN DAYS

Divide work between two developers.

Developer 1:
Backend, database, business logic, AI/ML and integrations.

Developer 2:
Frontend, components, dashboards, customer portal and API integration.

Maintain a shared API contract and implementation status document.


DAY 1 — FOUNDATION

- Inspect existing repository.
- Create project architecture.
- Initialize frontend and backend.
- Configure PostgreSQL.
- Create core database models.
- Configure migrations.
- Implement authentication.
- Implement authorization.
- Create reusable UI design system.
- Create dashboard layout.
- Create initial seed data.
- Document API contracts.

DAY 2 — MASTER DATA AND PROCUREMENT

- Customer management.
- Supplier management.
- Product management.
- Product specifications.
- Basic stock tracking.
- Purchase orders.
- Goods receiving.
- Stock movement history.
- Corresponding frontend pages.

DAY 3 — SALES AND E-COMMERCE

- Sales orders.
- Customer catalogue.
- Shopping cart.
- Checkout.
- Coupon management.
- Coupon validation.
- Stock reservation.
- Credit validation.
- Customer order history.

DAY 4 — FINANCE AND AFTER-SALES

- Invoices.
- Payments.
- Outstanding.
- Expense records.
- Profit calculations.
- Battery exchange.
- Warranty management.
- Returns and refunds.
- Damaged product tracking.
- Delivery tracking.

DAY 5 — MACHINE LEARNING AND ANALYTICS

- Generate full historical demonstration data.
- Perform exploratory data analysis.
- Implement demand forecasting.
- Implement recommendation system.
- Implement customer segmentation.
- Implement payment delay prediction.
- Evaluate models.
- Expose prediction APIs.
- Create interactive analytics dashboards.

DAY 6 — INTELLIGENT FEATURES AND INTEGRATION

- AI business assistant.
- Market basket analysis.
- Coupon recommendations.
- Notification integration.
- PDF reports.
- Excel exports.
- Frontend and backend integration.
- Improve user experience.

DAY 7 — TESTING AND DELIVERY

- Run automated tests.
- Complete end-to-end workflows.
- Fix critical bugs.
- Verify financial calculations.
- Verify stock reconciliation.
- Test permission restrictions.
- Test responsive layouts.
- Verify model predictions.
- Complete documentation.
- Create deployment configuration.
- Prepare demonstration accounts.
- Complete README.
- Prepare final implementation report.


# 24. DEVELOPMENT PRIORITIES

Use the following priorities when time is limited.

P0 — REQUIRED FUNCTIONAL MVP

- Authentication and authorization.
- Customer management.
- Supplier management.
- Product management.
- Purchase management.
- Basic stock tracking.
- Sales orders.
- Customer shopping portal.
- Coupon system.
- Payments.
- Outstanding balances.
- Profit and loss.
- Basic interactive dashboards.
- Demand forecasting.
- Product recommendations.
- Customer segmentation.
- Payment delay prediction.

P1 — BUSINESS COMPLETENESS

- Battery exchange.
- Warranty claims.
- Returns and refunds.
- Damaged product management.
- Delivery tracking.
- PDF invoices.
- AI business assistant.
- Email and WhatsApp integration.
- Market basket analysis.
- Personalized coupon suggestions.

P2 — ENHANCEMENTS

- Semantic document search.
- Advanced RAG.
- Advanced model explainability.
- Additional report formats.
- Advanced forecasting.
- Extended cloud deployment.
- Additional automation.

Keep all confirmed requirements in the tracked backlog.

If a feature cannot be completed, document its actual status and
remaining work instead of silently omitting it.


# 25. LOCAL DEVELOPMENT AND DEPLOYMENT

Provide a simple local development setup.

Support:

docker compose up --build

Provide documented commands for:

- Installing frontend dependencies.
- Installing backend dependencies.
- Starting PostgreSQL.
- Applying Alembic migrations.
- Creating demonstration users.
- Generating synthetic data.
- Training ML models.
- Starting the backend.
- Starting the frontend.
- Running backend tests.
- Running frontend tests.
- Building the production frontend.

Recommended deployment options:

Frontend:
Vercel or equivalent compatible hosting.

Backend:
A compatible Python hosting provider.

Database:
Neon, Supabase or self-hosted PostgreSQL.

AI:
Local Ollama or an available configured LLM provider.

Prioritize local execution.

Do not assume external services are permanently free.

Document any paid integration requirements.

Do not deploy externally, purchase infrastructure or send real
notifications without explicit authorization.


# 26. DEMONSTRATION ACCOUNTS

Generate development-only demonstration accounts for:

- Admin.
- Sales staff.
- Accountant.
- Customer.

Provide a secure documented way to configure demo passwords.

Do not use predictable production credentials.

Ensure each account opens the correct dashboard.

Prepare demonstration records that allow testing:

- Customer purchases.
- Old battery exchange.
- Coupon redemption.
- Partial payment.
- Outstanding amount.
- Warranty claim.
- Product return.
- AI-powered product recommendation.
- Sales forecast.
- Customer segmentation.
- AI assistant.


# 27. DOCUMENTATION REQUIREMENTS

Generate a professional README.md containing:

1. Project overview.
2. Business problem.
3. Proposed solution.
4. Key features.
5. Technology stack.
6. System architecture.
7. Database ER diagram.
8. Machine learning architecture.
9. Installation guide.
10. Environment configuration.
11. Database setup.
12. Data generation.
13. Model training.
14. API documentation.
15. Demonstration credentials setup.
16. Screenshots of implemented features.
17. Testing instructions.
18. Deployment instructions.
19. Known limitations.
20. Future enhancements.

Create additional documentation explaining each ML model.

Include:

- Problem statement.
- Dataset.
- Features.
- Preprocessing.
- Algorithm selection.
- Training methodology.
- Evaluation metrics.
- Actual results.
- Limitations.
- Business impact.

Use Mermaid diagrams where appropriate.

Clearly distinguish synthetic demonstration results from validated
real-world performance.


# 28. CODE QUALITY STANDARDS

Follow professional software engineering practices.

- SOLID principles where applicable.
- DRY principles.
- Separation of concerns.
- Meaningful variable names.
- Type annotations.
- Reusable components.
- Consistent folder structure.
- Centralized exception handling.
- Structured logging.
- Database migrations.
- Efficient database queries.
- Pagination for large datasets.
- Avoid N+1 database queries.
- Accessible frontend components.
- Responsive design.
- Meaningful error messages.

Avoid:

- Unnecessary abstractions.
- Overengineering.
- Duplicate business logic.
- Dead code.
- Hardcoded dashboard statistics.
- Fake AI predictions.
- Empty navigation pages.
- Non-functional buttons.
- Disabled tests used to hide failures.
- Silently swallowing errors.
- Claims that untested functionality works.

Implement maintainable code that an engineering student can understand,
modify and confidently explain during a technical interview.


# 29. DEFINITION OF DONE

A feature is complete only when:

- The database schema is implemented.
- Required migrations are created.
- Backend API is functional.
- Business rules are enforced.
- Frontend is connected to the API.
- User permissions are validated.
- Loading and error states exist.
- Relevant automated tests pass.
- Documentation is updated.
- The end-to-end workflow has been verified.

For a machine learning feature, additionally verify:

- Training pipeline runs.
- Evaluation results are recorded.
- Model artifact is generated.
- Inference service works.
- Prediction data is displayed in the frontend.
- Model limitations are documented.


# 30. REQUIRED END-TO-END ACCEPTANCE SCENARIO

The completed application must support the following demonstration:

1. Admin logs into the system.
2. Admin creates a supplier.
3. Admin creates an industrial oil product and a battery product.
4. Admin creates a purchase order.
5. Admin receives the purchased products.
6. Available stock increases.
7. Admin creates a customer with a credit limit.
8. Admin creates a valid discount coupon.
9. Customer logs into the customer portal.
10. Customer browses available products.
11. Customer receives personalized product recommendations.
12. Customer adds products to the cart.
13. Customer applies the coupon.
14. Customer requests an old battery exchange.
15. Customer selects a delivery address.
16. Customer places the order.
17. Admin verifies and approves the exchange.
18. The correct payable amount is calculated.
19. The order is confirmed.
20. Inventory is reserved.
21. Admin generates the invoice and dispatches the order.
22. Physical stock is updated.
23. Customer receives a notification or development preview.
24. Customer makes a partial payment.
25. Accountant records the payment.
26. Customer outstanding updates correctly.
27. Customer downloads the invoice.
28. Admin views updated sales and profit analytics.
29. Customer raises a warranty or return request.
30. Admin processes the request.
31. Financial and stock records reconcile correctly.
32. Admin views trained ML predictions.
33. Admin asks the AI assistant for business insights.

Use this scenario as a major integration test.


# 31. CODEX EXECUTION INSTRUCTIONS

Follow these instructions throughout the development process.

1. Inspect the repository and existing files before making changes.

2. Identify available tools, runtime versions and dependencies.

3. Create a persistent AGENTS.md containing the project rules,
   architectural decisions and development conventions.

4. Create docs/IMPLEMENTATION_STATUS.md containing:
   - Completed tasks.
   - In-progress tasks.
   - Pending tasks.
   - Known bugs.
   - Test results.
   - Technical decisions.
   - Remaining priorities.

5. Keep the implementation status updated after each major module.

6. Create docs/TEAM_TASKS.md separating responsibilities between
   the frontend developer and backend/ML developer.

7. Maintain a shared API contract before independent frontend
   and backend development.

8. Build the project incrementally using functional vertical workflows.

9. Run relevant tests after implementing each major module.

10. Fix discovered failures before marking work complete.

11. Avoid rewriting working components unnecessarily.

12. Preserve existing user changes.

13. Never claim that a feature works without verification.

14. When external API credentials are missing, implement the integration,
    configuration and safe development fallback.

15. Do not abandon the remaining independent work because one external
    service is unavailable.

16. Explain important architectural decisions briefly.

17. At every milestone provide:
    - What was implemented.
    - Files created or modified.
    - Commands to execute.
    - Tests performed.
    - Actual results.
    - Remaining work.

18. Do not repeatedly request approval for routine implementation
    decisions after development has been authorized.

19. Request clarification only when a decision genuinely affects
    business behavior, irreversible changes, cost, privacy or security.

20. Treat the seven-day deadline as a prioritization constraint.
    Maintain correctness and accurately report incomplete features.


# 32. INITIAL TASK

Before writing application implementation code:

1. Analyze this complete specification.
2. Identify contradictions, dependencies and unresolved decisions.
3. Inspect the current repository.
4. Propose the final system architecture.
5. Propose the detailed database schema.
6. Generate the ER diagram.
7. Define the API contract.
8. Define the frontend page hierarchy.
9. Define the machine learning pipelines.
10. Define the seven-day implementation roadmap.
11. Divide responsibilities between two developers.
12. Establish the development environment requirements.
13. Identify the highest-risk implementation areas.
14. Define the MVP acceptance criteria.

Present the complete implementation plan for review.

Wait for my explicit approval before implementing the application.

Once approved, begin development with Day 1 and continue systematically
through the remaining milestones.

The final objective is a fully connected, demonstrable, intelligent
enterprise commerce application with genuine AI/ML capabilities,
professional frontend design and reliable business transaction logic.