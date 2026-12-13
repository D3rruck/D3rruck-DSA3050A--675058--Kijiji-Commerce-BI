# Validation Spot-Checks — Kijiji Commerce (synthetic data)

**Method:**
- Expected values are hand-calculated from the raw CSV rows quoted below, applying the business rules in DATA_DICTIONARY_AND_RULES.txt.
- **PBIX result** is read from a Table visual in the report with the stated filters applied. Fill these cells with the values your own report shows, then mark PASS only if they agree with the expected value to the cent.
- Rounding: KES to 2 decimals, % to 2 decimals.

---

## Test 1 — Completed order incl. a blank discount: **O000001**

**Filter:** FactSales[OrderID] = O000001 (orders.csv: 2024-05-11, S05, In-store, M-Pesa, Completed). No returns exist for this order.

| LineID | Product | Qty | UnitPriceKES | DiscountPct (raw) | UnitCostKES | Gross | Net sales before returns | COGS |
|---|---|---|---|---|---|---|---|---|
| O000001-L1 | P017 | 3 | 10,090.58 | *(blank → 0)* | 7,764 | 30,271.74 | 30,271.74 | 23,292 |
| O000001-L2 | P094 | 1 | 15,378.41 | 0 | 8,792 | 15,378.41 | 15,378.41 | 8,792 |
| O000001-L3 | P085 | 2 | 9,224.32 | 20 | 6,595 | 18,448.64 | 14,758.91 | 13,190 |
| O000001-L4 | P072 | 3 | 21,202.65 | 10 | 13,198 | 63,607.95 | 57,247.16 | 39,594 |

Example: L3 = 2 × 9,224.32 × (1 − 0.20) = 14,758.91.

| Measure | Expected | PBIX result | Status |
|---|---|---|---|
| Gross Sales | 127,706.74 | | |
| Discount Amount | 10,050.52 | | |
| Net Sales Before Returns | 117,656.22 | | |
| Return Value | 0.00 | | |
| Net Revenue | 117,656.22 | | |
| COGS | 84,868.00 | | |
| Gross Profit | 32,788.22 | | |
| Gross Margin % | 27.87% | | |
| Completed Orders | 1 | | |

**Proves:** a blank discount is treated as 0% (L1 still contributes 30,271.74 instead of disappearing), and the order is counted once despite having 4 lines.

---

## Test 2 — Cancelled order: **O000030**

**Filter:** FactSales[OrderID] = O000030 (orders.csv: 2025-07-21, S05, Web, Cancelled).

| LineID | Qty | UnitPriceKES | Disc | Gross if wrongly included |
|---|---|---|---|---|
| O000030-L1 | 1 | 12,087.37 | 0 | 12,087.37 |
| O000030-L2 | 4 | 1,252.08 | 20 | 5,008.32 |
| O000030-L3 | 4 | 754.28 | 0 | 3,017.12 |

| Measure | Expected | PBIX result | Status |
|---|---|---|---|
| Gross Sales | **blank / 0** (would be 20,112.81 if included) | | |
| Net Revenue | blank / 0 | | |
| COGS | blank / 0 | | |
| Completed Orders | blank / 0 | | |
| Cancelled Orders | 1 | | |

**Proves:** cancelled orders stay in the model for auditing but contribute nothing to sales KPIs. Across all data, cancelled orders account for KES 34,758,809.11 of gross sales that the earlier management report would have overstated.

---

## Test 3 — Return on a discounted line, with a dd/mm/yyyy date: **O000082**

**Raw:** orders.csv `O000082,13/07/2025,C00486,S03,Web,Card,Completed`
**Returns:** R00016 (O000082-L1, 2025-08-02, qty 1, Late delivery) and R00017 (O000082-L2, 2025-07-15, qty 2, Late delivery).
**Filter:** FactSales[OrderID] = O000082.

| LineID | Qty | Price | Disc | Returned | Cost | Net unit price | Net sales before returns | Return value | COGS |
|---|---|---|---|---|---|---|---|---|---|
| L1 | 3 | 12,716.36 | 15 | 1 | 7,732 | 10,808.906 | 32,426.72 | 10,808.91 | (3−1)×7,732 = 15,464 |
| L2 | 4 | 5,720.14 | 0 | 2 | 3,843 | 5,720.14 | 22,880.56 | 11,440.28 | (4−2)×3,843 = 7,686 |
| L3 | 4 | 15,682.12 | 0 | 0 | 11,129 | 15,682.12 | 62,728.48 | 0 | 44,516 |
| L4 | 1 | 18,180.19 | 20 | 0 | 12,637 | 14,544.152 | 14,544.15 | 0 | 12,637 |

| Measure | Expected | PBIX result | Status |
|---|---|---|---|
| OrderDate (DimDate) | **13 Jul 2025** (Year-Month 2025-07) | | |
| Gross Sales | 141,938.31 | | |
| Net Sales Before Returns | 132,579.91 | | |
| Return Value (positive) | 22,249.19 | | |
| Net Revenue | 110,330.72 (= 132,579.91 − 22,249.19, subtracted once) | | |
| COGS | 80,303.00 | | |
| Gross Profit | 30,027.72 | | |
| Gross Margin % | 27.22% | | |
| Return Rate % (units) | 25.00% (3 / 12) | | |

**Proves:**
- The return is valued at the *discounted* price actually paid: L1 uses 12,716.36 × 0.85, not the list price.
- Return value is positive and subtracted exactly once.
- COGS excludes returned units.
- The slash date is parsed day-first.

Optional extra: with Year-Month = 2025-08, `Return Value (Return Date)` includes R00016 (return-event timing). Under order-date timing, the same return sits in 2025-07.

---

## Test 4 — Store-month target: **S01, January 2024 (TargetID T202401S01)**

**Raw:** monthly_targets.csv `T202401S01,S01,2024-01-01,8145028`.
**Filter:** DimStore[StoreID] = S01, DimDate[Year-Month] = 2024-01.

**Hand calculation (Python replica of the rules on the raw files):**
- S01 has 49 completed orders (153 lines) dated January 2024. 2 cancelled orders are excluded.
- Net Sales Before Returns = 3,871,499.28.
- Return Value = 198,245.20 (16 units returned across 9 lines).
- Net Revenue = 3,673,254.08.

| Measure | Expected | PBIX result | Status |
|---|---|---|---|
| Revenue Target | 8,145,028 | | |
| Net Revenue | 3,673,254.08 | | |
| Target Attainment % | 45.10% | | |
| Target Variance | −4,471,773.92 | | |
| Completed Orders | 49 | | |

**Grain tests on the same measure:**

| Filter | Expected Revenue Target | PBIX | Status |
|---|---|---|---|
| Store S01 only (all 24 months) | 125,341,218 | | |
| Store S01, Year 2024 | 67,049,824 (sum of 12 monthly rows) | | |
| Month 2024-01 only (all 12 stores) | 70,655,435 | | |
| S01 + 2024-01 + Channel = Web | 8,145,028 (**unchanged**; channel is not part of the target grain) | | |
| No filters | 1,588,090,278 | | |

If the target were multiplied per line, S01 Jan-2024 would show 8,145,028 × 153 = 1,246,189,284.

---

## Test 5 — Reconciliation (whole model)

| Check | Expected | PBIX | Status |
|---|---|---|---|
| Return Value = Return Value (by Reason), no filters | both 40,896,212.43 | | |
| Net Revenue = Net Sales Before Returns − Return Value | 861,262,392.51 − 40,896,212.43 = 820,366,180.09 | | |
| Sum of Net Revenue over all Year-Month rows = card total | 820,366,180.09 | | |
