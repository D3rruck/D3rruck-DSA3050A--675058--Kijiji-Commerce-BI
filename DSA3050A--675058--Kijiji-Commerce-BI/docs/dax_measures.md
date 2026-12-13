# DAX Measure Catalogue: Kijiji Commerce (synthetic data)

Global rules: only OrderStatus = Completed contributes to sales, profit and order counts; the timeline is the order date unless a measure says *(Return Date)*; currency in KES; ratios use DIVIDE.

## C1: Sales waterfall

### Gross Sales

```dax
Gross Sales =
CALCULATE (
    SUMX ( FactSales, FactSales[Quantity] * FactSales[UnitPriceKES] ),
    KEEPFILTERS ( FactSales[OrderStatus] = "Completed" )
)
```

- **Purpose:** Undiscounted value of completed order lines
- **Unit/format:** KES
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** Completed only; SUMX multiplies quantity by price row by row; KEEPFILTERS keeps any user status filter
- **Whole-model value (validated):** 926,851,979.91

### Net Sales Before Returns

```dax
Net Sales Before Returns =
CALCULATE (
    SUMX (
        FactSales,
        FactSales[Quantity] * FactSales[UnitPriceKES] * ( 1 - FactSales[DiscountPct] / 100 )
    ),
    KEEPFILTERS ( FactSales[OrderStatus] = "Completed" )
)
```

- **Purpose:** Sales after line discounts, before returns
- **Unit/format:** KES
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** Blank discounts were set to 0 in Power Query, so no line is lost
- **Whole-model value (validated):** 861,262,392.51

### Discount Amount

```dax
Discount Amount = [Gross Sales] - [Net Sales Before Returns]
```

- **Purpose:** Value given away as discount
- **Unit/format:** KES
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** Shown positive
- **Whole-model value (validated):** 65,589,587.40

## C2: Returns and profitability

### Return Value

```dax
Return Value =
CALCULATE (
    SUMX (
        FactSales,
        FactSales[ReturnedQty] * FactSales[UnitPriceKES] * ( 1 - FactSales[DiscountPct] / 100 )
    ),
    KEEPFILTERS ( FactSales[OrderStatus] = "Completed" )
)
```

- **Purpose:** Value of returned units at the discounted price paid
- **Unit/format:** KES (positive)
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** ReturnedQty is already one value per line (grouped in Power Query), so a line cannot be multiplied
- **Whole-model value (validated):** 40,896,212.43

### Net Revenue

```dax
Net Revenue = [Net Sales Before Returns] - [Return Value]
```

- **Purpose:** Sales after discounts and returns
- **Unit/format:** KES
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** The only place returns are subtracted (exactly once); shipping excluded
- **Whole-model value (validated):** 820,366,180.09

### COGS

```dax
COGS =
CALCULATE (
    SUMX (
        FactSales,
        ( FactSales[Quantity] - FactSales[ReturnedQty] ) * RELATED ( DimProduct[UnitCostKES] )
    ),
    KEEPFILTERS ( FactSales[OrderStatus] = "Completed" )
)
```

- **Purpose:** Cost of the units the customer kept
- **Unit/format:** KES
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** RELATED reads unit cost from DimProduct; returned units carry no cost
- **Whole-model value (validated):** 591,135,626.00

### Gross Profit

```dax
Gross Profit = [Net Revenue] - [COGS]
```

- **Purpose:** Profit after returns and cost
- **Unit/format:** KES
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Whole-model value (validated):** 229,230,554.09

### Gross Margin %

```dax
Gross Margin % = DIVIDE ( [Gross Profit], [Net Revenue] )
```

- **Purpose:** Profit as a share of net revenue
- **Unit/format:** %
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** DIVIDE avoids divide-by-zero
- **Whole-model value (validated):** 27.94%

### Return Value (by Reason)

```dax
Return Value (by Reason) =
SUMX (
    FILTER ( FactReturns, RELATED ( FactSales[OrderStatus] ) = "Completed" ),
    FactReturns[ReturnQty] * RELATED ( FactSales[NetUnitPriceKES] )
)
```

- **Purpose:** Return value evaluated per return event, so it can be split by ReturnReason
- **Unit/format:** KES
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** Reconciles to Return Value; use only in reason visuals, never inside Net Revenue
- **Whole-model value (validated):** 40,896,212.43

### Return Value (Return Date)

```dax
Return Value (Return Date) =
CALCULATE (
    [Return Value (by Reason)],
    REMOVEFILTERS ( DimDate ),
    TREATAS ( VALUES ( DimDate[Date] ), FactReturns[ReturnDate] )
)
```

- **Purpose:** Return value placed in the month the return happened (return-event timing)
- **Unit/format:** KES
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** Label any visual using it 'by return date'; never mix with order-date measures unlabelled
- **Whole-model value (validated):** 40,896,212.43

## C3: Order and return efficiency

### Completed Orders

```dax
Completed Orders =
CALCULATE (
    DISTINCTCOUNT ( FactSales[OrderID] ),
    KEEPFILTERS ( FactSales[OrderStatus] = "Completed" )
)
```

- **Purpose:** Number of distinct completed orders
- **Unit/format:** count
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** FactSales is at line grain (2 to 4 lines per order), so rows are not counted
- **Whole-model value (validated):** 11,564

### Average Order Value

```dax
Average Order Value = DIVIDE ( [Net Revenue], [Completed Orders] )
```

- **Purpose:** Net revenue per completed order
- **Unit/format:** KES
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Whole-model value (validated):** 70,941.39

### Units Sold

```dax
Units Sold =
CALCULATE (
    SUM ( FactSales[Quantity] ),
    KEEPFILTERS ( FactSales[OrderStatus] = "Completed" )
)
```

- **Purpose:** Units on completed order lines
- **Unit/format:** units
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** Helper for Return Rate %
- **Whole-model value (validated):** 86,383

### Units Returned

```dax
Units Returned =
CALCULATE (
    SUM ( FactSales[ReturnedQty] ),
    KEEPFILTERS ( FactSales[OrderStatus] = "Completed" )
)
```

- **Purpose:** Units returned on completed order lines
- **Unit/format:** units
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** Helper for Return Rate %
- **Whole-model value (validated):** 4,067

### Return Rate %

```dax
Return Rate % = DIVIDE ( [Units Returned], [Units Sold] )
```

- **Purpose:** Share of units that were returned
- **Unit/format:** %
- **Filters respected:** store, date, product, customer, channel via the model relationships
- **Special rule:** Unit-based: returns are recorded as quantities, so units give a consistent numerator and denominator (a line basis would be 6.77%)
- **Whole-model value (validated):** 4.71%

## C4: Targets

### Revenue Target

```dax
Revenue Target = SUM ( FactTargets[RevenueTargetKES] )
```

- **Purpose:** Store-month revenue target
- **Unit/format:** KES
- **Filters respected:** store, date, product, customer, channel via the model relationships (target measures: see note)
- **Special rule:** Filtered only through DimStore and DimDate; no relationship to product, customer or channel
- **Whole-model value (validated):** 1,588,090,278

### Net Revenue (Target Scope)

```dax
Net Revenue (Target Scope) =
CALCULATE (
    [Net Revenue],
    REMOVEFILTERS ( DimProduct ),
    REMOVEFILTERS ( DimCustomer ),
    REMOVEFILTERS ( DimChannel )
)
```

- **Purpose:** Actual net revenue at the same grain as the target (store x date)
- **Unit/format:** KES
- **Filters respected:** store, date, product, customer, channel via the model relationships (target measures: see note)
- **Special rule:** Ignores product, customer and channel filters, which the target grain cannot support
- **Whole-model value (validated):** 820,366,180.09

### Target Attainment %

```dax
Target Attainment % = DIVIDE ( [Net Revenue (Target Scope)], [Revenue Target] )
```

- **Purpose:** Share of target achieved, like for like
- **Unit/format:** %
- **Filters respected:** store, date, product, customer, channel via the model relationships (target measures: see note)
- **Whole-model value (validated):** 51.66%

### Target Variance

```dax
Target Variance = [Net Revenue (Target Scope)] - [Revenue Target]
```

- **Purpose:** Actual minus target (negative = shortfall)
- **Unit/format:** KES
- **Filters respected:** store, date, product, customer, channel via the model relationships (target measures: see note)
- **Special rule:** Optional
- **Whole-model value (validated):** -767,724,097.91

## Three important filter-context choices

1. **KEEPFILTERS on the Completed condition.** A plain filter inside CALCULATE would overwrite any status filter the user applies, so a status slicer set to Cancelled would still show completed sales. KEEPFILTERS intersects the two, so Cancelled gives blank revenue and Completed gives the normal figures.
2. **REMOVEFILTERS on Product, Customer and Channel for target attainment.** Targets exist only per store and month, with no product, customer or channel split. If a Web channel slicer were left on, Web-only revenue would be compared with the whole store's target and attainment would be understated. Clearing those filters keeps numerator and denominator at the same grain. Revenue Target itself is unaffected by those slicers because no relationship reaches FactTargets from them.
3. **DISTINCTCOUNT on OrderID for orders.** FactSales has 36,073 rows for 12,000 orders (2 to 4 lines each). Counting rows would inflate orders about threefold. A distinct count gives 11,564 completed orders and remains correct under any slicer.

## Evidence

Spot-checks are in `docs/validation_tests.md`.
