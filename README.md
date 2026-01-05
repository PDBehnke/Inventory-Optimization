# Inventory Optimization & Stock Status Dashboard (Excel)

This project analyzes inventory health across multiple SKUs using historical sales data. The goal is to identify stockout risk, overstocking, and healthy inventory levels using practical inventory planning metrics such as average demand, days of inventory on hand, safety stock, and reorder points.

Dataset was obtained from [Kaggle](https://www.kaggle.com/datasets/atomicd/retail-store-inventory-and-demand-forecasting?utm_source=chatgpt.com).

The dataset was verified to have no missing values, incorrect data types, or obvious data quality issues prior to analysis.

---

## Project Overview

This analysis evaluates inventory conditions across multiple products using historical sales data aggregated at the SKU level.

The model is designed to answer common operations and supply chain questions, such as which products are at risk of stockout, which may require replenishment, and which are potentially overstocked.

The analysis is built entirely in Excel, using pivot tables, slicers, and formulas to create an interactive operations dashboard.


### Key Questions

1. Which SKUs are at immediate risk of stockout?
2. Which products should be replenished soon?
3. Are there SKUs that are overstocked and tying up capital?
4. How does seasonality affect inventory risk?

---

## Tools and Libraries

- **Excel** - Pivot Tables, Slicers, GETPIVOTDATA, IF/IFS/IFERROR formulas, and Conditional Formatting

---

## Results and Insights

**1. Which SKUs are at immediate risk of stockout?**

- During 2022 and 2023, Product 8 consistently showed low inventory coverage relative to lead time.

- In 2024, a higher number of SKUs appear at risk because the dataset only includes winter-season data, which assumes longer lead times.

-Lead time was modeled as:

	- 14 days during rainy, snowy, and winter conditions

	- 7 days during sunny and cloudy conditions

**2. Which products should be replenished soon?**

- Product 8 consistently appears in At Risk or Stockout Imminent status across seasons, indicating the need for closer monitoring or earlier replenishment.

**3. Are there SKUs that are overstocked and tying up capital?**

- Product 6 is identified as overstocked during the summer season, suggesting potential excess inventory and working capital inefficiency. 

**4. How does seasonality affect inventory risk?**

- Weather and season directly affects a product's inventory. It affects it by influencing consumer demand which causes supply chain disruptions. 

- Unexpected weather can cause sudden and unpredictable demand changes. 

- Seasons are generally predictable, there must be a planning for production, logistics, transportation, storage, handling, and product integrity to ensure that there will be no disruptions that would erode profit margins.

### Assumptions 

- Lead time is assumed constant due to unavailable delivery data
- Safety stock is estimated using buffer days rather than demand variability
- Seasonal demand is exploratory, not forecast-based

These assumptions are explicitly documented to maintain transparency.

### Stock Status Classification

1. Stockout Imminent - Days of Inventory <= Lead Time
2. At Risk - Inventory <= Reorder Point
3. Overstocked - Days of Inventory > 21
4. Healthy - All other cases