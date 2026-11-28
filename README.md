# ShopLedger (GeeksforGeeks × OpenAI Build with Codex Workshop)
ShopLedger is a simple wholesale and retail Point of Sale (POS), Khata credit ledger, and GST invoicing web app. 

This repository is from the **GeeksforGeeks × OpenAI Build with Codex** workshop . The goal was to step into an undocumented legacy project, figure out how the pieces connect, write unit tests to lock down existing behavior, and safely fix a real billing bug without breaking store data.

## What It Does
- **POS & Inventory Tracking:** Handles a 12-item product catalog across four categories (Staples & Grains, Oils & Spices, Dairy & Ghee, and Beverages & Packaged). It tracks both physical and reserved stock and applies HSN-based GST slabs (5%, 12%, and 18%).
- **Checkout & Khata Credit:** Supports cash sales and customer credit (Khata) accounts, along with coupon discounts (`SAVE10`, `WELCOME`, `FLAT50`) and live tax calculations.
- **Invoices & GST Audit:** Keeps a history of orders, generates printable GST tax invoices, and includes an audit view that checks whether printed invoices match the actual ledger records.

## The Bug Fix (Ticket #1)
- **The Issue:** Printed tax invoices didn't match what customers were actually billed at checkout. The invoice generator was defaulting to a flat 18% GST instead of using item-level HSN tax rates, and it ignored coupon discount caps (such as the ₹150 cap on `SAVE10`). Because of this, 7 out of 8 past orders failed GST reconciliation.
- **The Fix:** Added characterization and unit tests in `test/invoice.test.js` using in-memory test data so `data/db.json` stays untouched. Updated `lib/invoice.js` to reuse the core checkout pricing logic so coupon caps, CGST, SGST, and final invoice totals match across the whole app.

Fixed the invoice vs. billed totals/GST mismatch:
- Invoice GST now uses the same HSN-based tax calculation as order billing, instead of defaulting to 18%.
- Invoice discounts now follow the same coupon rules as billing, including proportional discounting and maxDiscount.
- The invoice shows separate CGST and SGST amounts that add up to the billed GST.
- GST reconciliation now reports matching invoice and ledger totals for these cases.
