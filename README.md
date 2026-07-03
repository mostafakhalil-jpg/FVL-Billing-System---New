# MLS Billing Management System (working prototype)

## How to run — no installation
1. Unzip the folder anywhere on your computer.
2. Double-click **index.html** — it opens in your browser.
3. Sign in (pick any user; each role sees different buttons).

Everything is pre-loaded with the real MLS data from the Sales_details workbook:
18 customers, 1,153 rate card lines, Min/Max storage rules, GL mappings, and the
349 June 2026 operational lines (9.35M SAR).

## The monthly cycle
Upload → Validate → Calculate → Review → Approve → Invoice → Oracle Export

Try it: **Operational Upload** → press "Try with your June Excel data" →
Generate Billing → open Billing Review → Approve → Generate invoices →
Preview / PDF / Excel / Post Oracle.

## Pages
index.html (login) · dashboard.html · customers.html · rates.html (versioned) ·
formula.html (formula master + tester) · minmax.html · gl.html · products.html ·
locations.html · upload.html · billing.html · invoice.html · reports.html (13 reports) ·
settings.html (VAT, market fuel price, users, audit trail)

## Notes
- Your edits are saved in the browser (localStorage). "Administration → Reset" restores the Excel data.
- Excel export works offline (CSV) and as real .xlsx when internet is available.
- database/schema.sql contains the production PostgreSQL schema; database/sample_data has the seed data.
- This prototype is the functional blueprint for the production build (FastAPI + PostgreSQL + Docker).
