# **ShopLedger** *(GeeksforGeeks × OpenAI Build with Codex Workshop)*

ShopLedger is a simple retail and wholesale billing, Khata credit, and GST invoice web app. 

In this workshop, I worked on an existing project. Using prompts in OpenAI Codex, I explored how the files worked, added tests to protect existing data, and fixed a billing mismatch bug.

---

## **What It Does**

* **POS & Stock:** Manages 12 items across 4 categories (*Staples & Grains*, *Oils & Spices*, *Dairy & Ghee*, and *Beverages & Packaged*), tracks stock, and applies HSN-based GST rates (5%, 12%, and 18%).
* **Checkout & Khata Credit:** Supports cash sales and customer credit (*Khata*) accounts, along with coupon discounts (`SAVE10`, `WELCOME`, `FLAT50`) and tax calculation.
* **Invoices & GST Check:** Saves order history, generates printable GST invoices, and checks whether printed invoices match the store ledger.

---

## **Bug Fix: Invoice & GST Mismatch**

**The Problem:**
Printed invoices did not match what customers were actually billed at checkout, causing **7 out of 8 past orders** to fail the GST check. The invoice generator was applying a flat **18% GST** instead of item-wise HSN tax rates, and it ignored coupon discount limits (like the **₹150 cap** on `SAVE10`).

**The Fix:**
* Added tests in `test/invoice.test.js` using temporary test data so the main database (`data/db.json`) stays untouched.
* Updated `lib/invoice.js` to use the same pricing rules as checkout instead of calculating separately.
* Fixed invoice GST to use item-wise HSN tax rates and show separate **CGST** and **SGST** amounts that add up properly.
* Applied the same checkout coupon rules and maximum discount caps to invoices.

**Result:**
Printed invoices and store ledger totals now match in all GST checks.
