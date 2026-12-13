# Model Design — Kijiji Commerce (synthetic data)

## 1. Tables and grain

| Table | Role | Grain | Rows | Key |
|---|---|---|---|---|
| FactSales | Fact | One order line (order header fields merged in) | 36,073 | LineID |
| FactReturns | Fact | One return event | 2,353 | ReturnID (LineID → FactSales) |
| FactTargets | Fact | One store × calendar month | 288 | TargetID; StoreID + MonthStart |
| DimDate | Dimension (marked date table) | One day, 2024-01-01 → 2026-01-31 | 762 | Date |
| DimStore | Conformed dimension (sales + targets) | One store | 12 | StoreID |
| DimProduct | Dimension | One product | 120 | ProductID |
| DimCustomer | Dimension | One customer | 2,200 | CustomerID |
| DimChannel | Dimension | One sales channel | 4 | SalesChannel |

**Why the order header is merged into the line fact:** orders and lines share the same business event. Merging OrderDate, StoreID, CustomerID, SalesChannel, PaymentMethod and OrderStatus onto each line gives a clean star. Without the merge, a snowflake chain (Store → Orders → Lines) would need extra hops. The merge is a left join on unique OrderID, so it cannot add rows (36,073 before = 36,073 after).

## 2. Diagram

![Model view](../screenshots/model_view.png)

```
DimDate ──1:*──► FactSales ◄──*:1── DimStore ──1:*──► FactTargets ◄──*:1── DimDate
DimProduct ─1:*─►    │     ◄─*:1─ DimCustomer
DimChannel ─1:*─►    │
                     └──1:*──► FactReturns
```

## 3. Relationships

All relationships are 1:\*, active and single-direction (filter flows from the one side to the many side).

| Name | One side | Many side | Purpose |
|---|---|---|---|
| R1 Date→Sales | DimDate[Date] | FactSales[OrderDate] | **Order date drives all revenue/profit KPIs** |
| R2 Store→Sales | DimStore[StoreID] | FactSales[StoreID] | Store/region/type analysis |
| R3 Product→Sales | DimProduct[ProductID] | FactSales[ProductID] | Category/brand; supplies UnitCostKES to the cost calculation |
| R4 Customer→Sales | DimCustomer[CustomerID] | FactSales[CustomerID] | Segment, county, acquisition channel |
| R5 Channel→Sales | DimChannel[SalesChannel] | FactSales[SalesChannel] | Channel slicer |
| R6 Sales→Returns | FactSales[LineID] | FactReturns[LineID] | Lets every dimension filter return events (reasons) through the sale they belong to |
| R7 Store→Targets | DimStore[StoreID] | FactTargets[StoreID] | Target by store |
| R8 Date→Targets | DimDate[Date] | FactTargets[MonthStart] | Target by month; MonthStart is always the 1st, so a month filter selects exactly one target row per store |

- **No bidirectional filters.** Every table is reachable by exactly one filter path, so there are no ambiguous or circular paths.
- **No inactive relationships.** Return-date timing is handled by one explicitly named return-date measure. A DimDate → FactReturns[ReturnDate] relationship would have created a second date path into FactReturns (the first runs via FactSales).
- **Not connected on purpose:** FactTargets ↔ FactSales/Product/Customer/Channel. Targets have no such grain.

## 4. Date handling

- **Commercial timeline:** OrderDate, through R1. Returns are attributed to the month of the *original order* in Net Revenue, so a month's revenue is final once its returns arrive.
- **Return-event timing:** available only through `Return Value (Return Date)` and labelled as such. The calendar runs to January 2026 because 66 returns arrive after the last order date.
- **Calendar columns:** Date, Year, Quarter, Month Name (sorted by Month Number), Month Number, Year-Month (sorted by YearMonthKey), MonthStart. Auto date/time is disabled.
- **Limitation:** targets are joined on the 1st of each month. Report pages therefore use Year / Year-Month slicers. A day-range slicer that excludes the 1st of a month would drop that month's target, so day-level slicing is avoided for target visuals.

## 5. Granularity safeguards (B3)

| Risk | Safeguard | Proof |
|---|---|---|
| Multiple returns per LineID multiplying line revenue | Returns grouped to one row per LineID in Power Query **before** merging; FactSales keeps line grain | FactSales rows = 36,073 = source lines (QA check) |
| Counting an order once per line | Completed Orders counts distinct OrderIDs | 11,564 completed orders vs 34,780 completed lines (screenshot) |
| Targets repeated across transactions | Targets stay in their own 288-row table, filtered only by Store and Date dimensions; never merged into FactSales | S01 Jan-2024 target = 8,145,028 (one row). A naive merge of targets onto lines would total KES 198.85 bn instead of the true 1.588 bn |
| Unsupported filters distorting attainment | The attainment calculation clears Product, Customer and Channel filters before comparing with the target | Channel slicer = Web → Revenue Target unchanged at 1,588,090,278 |

Proof screenshots: `screenshots/model_view.png`, plus QA-page images pasted below.

<!-- paste QA page screenshots here -->
