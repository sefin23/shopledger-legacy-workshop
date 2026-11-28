# ShopLedger (GeeksforGeeks × OpenAI Build with Codex Workshop)
ShopLedger is a simple wholesale and retail Point of Sale (POS), Khata credit ledger, and GST invoicing web app. 

This repository is from the **GeeksforGeeks × OpenAI Build with Codex** workshop . The goal was to step into an undocumented legacy project, figure out how the pieces connect, write unit tests to lock down existing behavior, and safely fix a real billing bug without breaking store data.

## What It Does
- **POS & Inventory Tracking:** Handles a 12-item product catalog across four categories (Staples & Grains, Oils & Spices, Dairy & Ghee, and Beverages & Packaged). It tracks both physical and reserved stock and applies HSN-based GST slabs (5%, 12%, and 18%).
- **Checkout & Khata Credit:** Supports cash sales and customer credit (Khata) accounts, along with coupon discounts (`SAVE10`, `WELCOME`, `FLAT50`) and live tax calculations.
- **Invoices & GST Audit:** Keeps a history of orders, generates printable GST tax invoices, and includes an audit view that checks whether printed invoices match the actual ledger records.

## **Bug Fix: Invoice & GST Reconciliation Mismatch**

**The Issue:** Printed tax invoices did not match actual checkout billing, causing **7 out of 8 past orders** to fail GST reconciliation. Instead of matching order billing rules, the invoice generator defaulted to a flat 18% GST (ignoring item-level HSN tax rates) and skipped coupon constraints such as proportional discounting and `maxDiscount` caps (e.g., the ₹150 cap on `SAVE10`).

**The Fix:**
* **Shared Billing Logic:** Refactored `lib/invoice.js` to reuse the core checkout pricing engine so invoice totals match billed amounts across the app.
* **Accurate GST & HSN Breakdown:** Replaced the flat 18% fallback with item-level HSN tax calculations and updated invoices to display itemized CGST and SGST amounts that sum accurately to the billed GST.
* **Coupon Rule Enforcement:** Applied checkout coupon logic—including proportional discounting and `maxDiscount` caps—directly to invoice generation.
* **Isolated Testing:** Added characterization and unit tests in `test/invoice.test.js` using in-memory test data, keeping `data/db.json` untouched.

**Result:** Generated invoices and ledger totals now match across all GST reconciliation checks.
