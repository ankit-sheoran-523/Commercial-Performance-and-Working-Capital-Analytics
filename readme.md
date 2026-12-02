# Commercial Performance & Working Capital Analytics (Power BI)

## Overview

This project analyzes a B2B wholesale dataset where sales, marketing campaigns, monthly inventory, and order-fulfillment records were stored across separate tables. The goal was to first restructure the raw tables into a clean analytical model, then build a 4-page Power BI report to track profitability, promotional performance, stock health, and payment delays.

**Tools Used:** Power BI, DAX, Power Query, Multi-Fact Data Modeling, Row-Level Security (RLS)

## 1. Data Modeling (Complexity $\rightarrow$ Clarity)

Before building any visuals, the raw dataset was refactored into a **12-table multi-fact constellation schema** (6 fact tables and 6 dimension tables):

* **Fact Tables:** Sales, Sales Targets, Campaign Spend, Promotion Coverage, Monthly Inventory, Order Process.
* **Dimension Tables:** Date, Customer, Products, Geography, Order Flags, Campaign.
* **Key Fixes:**
  * Resolved `1:1` bidirectional date relationships into clean `1:*` single-direction relationships.
  * Configured role-playing dates (`USERELATIONSHIP`) to track 5 order-to-cash milestones (Order, Ship, Delivery, Invoice, Pay Date).
  * Implemented **Region-level Row-Level Security (RLS)** on `dim_customer[region]`.

*Add your model screenshots here:*

```markdown
![Raw Model Before](images/model_before.png)
![Cleaned Model After](images/model_after.png)
```

## 2. Key Analytical Decisions

* **Gross-to-Net Profitability:** Separated weighted discount impact from product COGS to track true net revenue and gross margin.
* **Semi-Additive Inventory:** Evaluated `Ending Inventory Units` strictly at the latest available monthly snapshot (`MAX(fact_inventory[month])`) rather than summing stock across months, then calculated `Months of Supply` against average monthly units sold.
* **Honest Promotional Tracking:** Because sales records do not contain campaign IDs, direct ROAS was intentionally avoided. Instead, campaign spend is compared against sales of promoted SKUs during active campaign windows.
* **Order-to-Cash (O2C) Tracking:** Split the fulfillment cycle into 4 stages (`Order-to-Ship`, `Ship-to-Deliver`, `Deliver-to-Invoice`, `Invoice-to-Pay`) and compared `Orders Placed` against `Orders Paid` (by pay date) to highlight open receivables.

## 3. Core DAX Measures

**Year-over-Year Net Revenue (Handles Multi-Year Slicer Selection):**
```dax
Net Revenue YoY % =
VAR _CurrYear = MAX(dim_date[year])
RETURN
    CALCULATE(
        DIVIDE([Net Revenue] - [Net Revenue PY], [Net Revenue PY]),
        dim_date[year] = _CurrYear
    )
```

**Semi-Additive Ending Inventory (Latest Monthly Snapshot):**
```dax
Ending Inventory Units =
VAR _LastDt = MAX(fact_inventory[month])
RETURN
    CALCULATE(
        SUM(fact_inventory[units]),
        dim_date[Date] = _LastDt
    )
```

**Promoted-SKU Inventory via Virtual Relationship (`TREATAS`):**
```dax
Covered-SKU Ending Inventory =
CALCULATE(
    [Ending Inventory Units],
    KEEPFILTERS(
        TREATAS(VALUES(fact_promotion_coverage[product_key]), dim_products[product_key])
    )
)
```

**Cash Collection Timing via Role-Playing Date (`USERELATIONSHIP`):**
```dax
Orders Paid (By Pay Date) =
CALCULATE(
    DISTINCTCOUNT(fact_order_process[order_id]),
    USERELATIONSHIP(dim_date[Date], fact_order_process[pay_date]),
    NOT ISBLANK(fact_order_process[pay_date])
)
```

## 4. Report Pages

### Page 1: Executive Commercial Overview
Tracks Net Revenue, YoY %, Gross Margin, and Average Order Value alongside Monthly Net Revenue vs. Target, regional performance, and top/bottom accounts.
`![Executive Overview](images/page1_executive.png)`

### Page 2: Campaign & Promoted-SKU Performance
Compares channel budgets against actual spend, tracks CTR and CPC, and evaluates campaign spend alongside promoted-SKU sales, margin, and stock levels.
`![Campaign Performance](images/page2_campaign.png)`

### Page 3: Product Margin & Inventory Health
Identifies high/low-margin categories via a Portfolio Quadrant scatter plot, compares monthly stock snapshots against units sold, and lists supplier/SKU stock coverage (`Months of Supply`).
`![Product & Inventory](images/page3_inventory.png)`

### Page 4: Order-to-Cash & Account Risk
Breaks down monthly fulfillment stage durations, compares collection speed across payment terms (`Prepaid`, `Net 15`, `Net 30`, `Net 60`), tracks orders placed vs. paid, and flags unpaid orders by Account Manager and Customer.
`![Order-to-Cash & AR](images/page4_o2c.png)`

## 5. Repository Structure

```text
├── images/
│   ├── model_before.png
│   ├── model_after.png
│   ├── page1_executive.png
│   ├── page2_campaign.png
│   ├── page3_inventory.png
│   └── page4_o2c.png
├── Commercial_Performance_Working_Capital.pbix
└── README.md
```