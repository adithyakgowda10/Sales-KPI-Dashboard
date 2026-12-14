# Sales KPI Dashboard --- FY2025

A sales performance dashboard built in Excel using a synthetic FY2025
sales dataset. The workbook presents revenue, order volume, average
order value, units sold, gross profit and gross margin, with breakdowns
by month, product, category, region and channel.

## Project objective

Analyze a sample sales dataset and present revenue, product and
time-based KPIs that a sales manager can use to monitor performance and
identify areas for action.

## Project scope

-   **Period:** January--December 2025
-   **Dataset:** 609 order records
-   **Currency:** USD
-   **Dimensions:** Month, product, category, region, sales channel and
    customer
-   **Data type:** Fictional/synthetic data created for this project; it
    does not represent a real company or real customers.

## Files in this repository

  -----------------------------------------------------------------------
  File                                Description
  ----------------------------------- -----------------------------------
  `Sales_KPI_Dashboard.xlsx`          Excel workbook containing the
                                      project brief, findings,
                                      interactive/formula-driven
                                      dashboard, source data and metric
                                      definitions.

  `cleaned_sales_data.csv`            Cleaned row-level sales data used
                                      as the dataset input.
  -----------------------------------------------------------------------

## Dashboard KPIs

-   Total revenue
-   Number of orders
-   Average order value (AOV)
-   Units sold
-   Gross profit
-   Gross margin
-   Unique customers
-   Half-year revenue comparison
-   Monthly revenue and month-over-month movement
-   Product, category, region and channel performance

## Metric definitions

  --------------------------------------------------------------------------------
  Metric                              Definition / calculation
  ----------------------------------- --------------------------------------------
  Revenue                             Net sales after discount:
                                      `Quantity × UnitPrice × (1 − DiscountPct)`

  Orders                              Count of distinct order IDs. Each row
                                      represents one order containing one product.

  Average Order Value (AOV)           `Total Revenue ÷ Orders`

  Units Sold                          Sum of `Quantity`

  Cost of Goods Sold (COGS)           `Quantity × UnitCost`

  Gross Profit                        `Revenue − Cost`

  Gross Margin                        `Gross Profit ÷ Revenue`
  --------------------------------------------------------------------------------

Gross profit and gross margin are calculated before operating expenses
and should not be interpreted as net profit or net margin.

## Key findings from the sample

The workbook's findings sheet reports the following results,
cross-checked against an independent pandas calculation:

1.  **Revenue concentration:** Laptop Pro 14 generated approximately
    **\$68.4K**, or **32.6%** of total revenue of approximately
    **\$209.6K**. Electronics represented **52%** of revenue.
2.  **Margin versus volume:** The leading product by revenue had the
    lowest gross margin (**26.3%**). Stationery had a **58.7%** gross
    margin while contributing **16%** of revenue. Notebook 5-pack and
    Pen Set had the highest product margins at **59.2%** and **58.2%**,
    respectively.
3.  **Time pattern:** December was the strongest month at approximately
    **\$22.6K** and July the weakest at approximately **\$13.5K**. Q4
    contributed **28.4%** of annual revenue. H2 revenue was only
    **0.5%** above H1, indicating broadly flat half-year performance.
4.  **Regional mix:** North contributed **33.6%** of revenue and South
    **19.1%**. Regional gross margins were relatively similar, at
    approximately **37--39%**.

These observations describe only this synthetic sample and should not be
generalized to a real business.

## Recommendations

-   Monitor the Laptop Pro 14's margin closely before using discounts or
    promotions to grow its sales.
-   Explore whether higher-margin stationery products can be cross-sold
    or bundled, while checking demand and inventory capacity.
-   Review the drivers behind the December peak and July low before
    changing seasonal inventory or campaign plans.
-   Investigate regional revenue differences through order volume and
    customer activity, rather than assuming regional profitability is
    materially different.
-   In a real business setting, add returns, shipping, taxes, operating
    expenses, targets and campaign data for a fuller performance view.

## Assumptions and limitations

-   All data is synthetic and intended for demonstration and learning.
-   Currency is USD.
-   One row represents one order/order line with one product; therefore
    AOV is revenue per recorded order, not necessarily a multi-item
    customer basket.
-   Revenue is net of the recorded discount.
-   Gross profit subtracts direct product cost only; operating expenses,
    taxes, shipping, refunds and returns are not modeled.
-   The dataset covers one calendar year, so it cannot establish
    multi-year trends or reliable long-term seasonality.
-   The CSV contains the cleaned input fields. The Excel workbook
    includes calculated revenue, cost and gross profit fields used by
    the dashboard.

## How to use

1.  Download or clone this repository.
2.  Open `Sales_KPI_Dashboard.xlsx` in Microsoft Excel or LibreOffice
    Calc.
3.  Start with **Objective & Assumptions**, then review **Dashboard**
    and **Findings**.
4.  Refer to **Data** and **Metric Definitions** for the underlying
    records and calculation logic.

## Tools

-   Microsoft Excel / LibreOffice Calc --- dashboard and workbook
-   Python and pandas --- independent validation of reported totals and
    findings

## Academic integrity and attribution

This project uses fictional data and original analysis prepared for
educational purposes. No external dataset or real customer information
is represented.
