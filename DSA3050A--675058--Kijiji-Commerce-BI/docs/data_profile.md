# Data Profile — Kijiji Commerce (synthetic teaching data)

> All records are synthetic, reproducibly generated teaching data for a fictional retailer. They are not real customer transactions.
> Source files were profiled as delivered in `data/raw/` (UTF-8 with BOM, CRLF line endings). Raw files were not modified.
> Row counts exclude the header row. Confirm each count in Power BI Desktop (Power Query → status bar / Table.RowCount) and paste a screenshot.

## 1. Source inventory

| File | Rows | Columns | Grain | Primary key | Foreign keys | Date / numeric fields |
|---|---|---|---|---|---|---|
| orders.csv | 12,000 | 7 | One row per order | OrderID (12,000 unique) | CustomerID → customers, StoreID → stores | OrderDate (mixed text formats); no numeric measures |
| order_lines.csv | 36,073 | 7 | One row per order line | LineID (36,073 unique) | OrderID → orders, ProductID → products | Quantity (int), UnitPriceKES, DiscountPct, ShippingKES (decimal) |
| products.csv | 120 | 7 | One row per product | ProductID (120 unique) | — | UnitCostKES, ListPriceKES (decimal) |
| customers.csv | 2,200 | 5 | One row per customer | CustomerID (2,200 unique) | — | JoinDate (ISO yyyy-mm-dd) |
| stores.csv | 12 | 4 | One row per store | StoreID (12 unique) | — | — |
| returns.csv | 2,353 | 5 | One row per return event | ReturnID (2,353 unique) | LineID → order_lines | ReturnDate (ISO), ReturnQty (int) |
| monthly_targets.csv | 288 | 4 | One row per store × calendar month | TargetID (288 unique); natural key StoreID + MonthStart | StoreID → stores | MonthStart (ISO, 1st of month), RevenueTargetKES (int) |
| DATA_DICTIONARY_AND_RULES.txt | — | — | Authoritative definitions and business rules | — | — | — |

Coverage: order dates run from 01 Jan 2024 to 31 Dec 2025. Return dates run from 05 Jan 2024 to 29 Jan 2026. Targets cover 12 stores × 24 months = 288 rows, which is complete.

## 1b. Column names by file

| File | Columns |
|---|---|
| orders.csv | OrderID, OrderDate, CustomerID, StoreID, SalesChannel, PaymentMethod, OrderStatus |
| order_lines.csv | LineID, OrderID, ProductID, Quantity, UnitPriceKES, DiscountPct, ShippingKES |
| products.csv | ProductID, ProductName, Category, Subcategory, UnitCostKES, ListPriceKES, Brand |
| customers.csv | CustomerID, CustomerSegment, County, JoinDate, AcquisitionChannel |
| stores.csv | StoreID, StoreName, Region, StoreType |
| returns.csv | ReturnID, LineID, ReturnDate, ReturnQty, ReturnReason |
| monthly_targets.csv | TargetID, StoreID, MonthStart, RevenueTargetKES |

Evidence: Power Query screenshots of Column quality, Column distribution and Column profile (profiling set to the entire data set) are in `screenshots/PowerQuery_before_after.png`.

## 2. Column-level profile (key observations)

| Table.Column | Distinct | Blanks | Notes |
|---|---|---|---|
| orders.OrderDate | 973 | 0 | 11,708 in `yyyy-mm-dd`; **292 in `dd/mm/yyyy`** |
| orders.SalesChannel | 8 (4 real) | 0 | **226 values with leading/trailing spaces and lower case** (e.g. ` in-store `) |
| orders.OrderStatus | 2 | 0 | Completed 11,564; Cancelled 436 |
| orders.PaymentMethod | 4 | 0 | M-Pesa, Card, Bank Transfer, Cash. Clean |
| order_lines.DiscountPct | 6 | **539** | Values 0, 5, 10, 15, 20; blank = 0% by rule 9 |
| order_lines.Quantity | 4 | 0 | 1–4, no zero or negative values |
| order_lines.ShippingKES | 4 | 0 | 0/150/250/400; excluded from revenue |
| products.Category | 7 (4 real) | 0 | **3 rows untrimmed/lower case** (` home `, ` lifestyle `, ` office `) |
| returns.ReturnQty | 4 | 0 | 1–4 |
| returns.LineID | 2,353 | 0 | Unique in this extract (max 1 return per line) |

## 3. Suspected nulls, duplicates and anomalies

1. **Mixed OrderDate formats.** 292 orders use `dd/mm/yyyy`. 174 of these have day > 12, which proves day-first order. None has a second part > 12, so there is no evidence of `mm/dd`. 118 are ambiguous if read with the wrong locale. Automatic type detection under an en-US locale would misparse or error on them.
2. **Blank DiscountPct.** 539 lines, of which 530 are on completed orders. They must become 0, not null. A null would make Net Sales blank for those lines.
3. **Irregular SalesChannel text.** 226 orders have padded, lower-case values. Without cleaning, a channel visual would show 8 channels instead of 4.
4. **Irregular product Category text.** 3 products are affected, which splits Home/Lifestyle/Office.
5. **Text-typed numerics/dates.** If imported without typing, Quantity, prices, discount, targets and dates arrive as text. Each must be explicitly typed.
6. **Cancelled orders.** 436 orders (1,293 lines) must be excluded from sales KPIs. They are kept in the model, not deleted.
7. **Return validity checks (all passed, reported):** 0 returns exceed quantity sold (1,262 are full-line returns); 0 returns are linked to cancelled orders; 0 return dates are before the order date (lag 2–30 days); 0 orphan LineIDs.
8. **Foreign-key integrity (all passed):** 0 orphans in orders→customers, orders→stores, lines→orders, lines→products and targets→stores. 4 customers have never placed an order. This is valid and kept.
9. **Duplicates:** no full-row duplicates and no duplicate primary keys in any file.
10. **Return dates extend past the order period** (to Jan 2026). The Calendar must cover 2026-01 if return-event timing is analysed.
11. **Price checks:** UnitPriceKES equals ListPriceKES on every line. No line is priced below unit cost.
12. **Order shape:** every order has 2, 3 or 4 lines. Counting lines instead of distinct orders would inflate orders about 3×.
