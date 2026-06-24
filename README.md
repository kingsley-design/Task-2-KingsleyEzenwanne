# E-Commerce Order Fulfillment & Sales Analysis: Diagnosing a 41% Revenue Leak (Task-2)

**DecodeLabs Industrial Training Kit — Task-2 (Exploratory Data Analysis)**
*By Kingsley Ezenwanne | Batch 2026*

## Overview

This project is the discovery phase of the DecodeLabs Data Analytics Internship. Using Python, an end-to-end exploratory data analysis was performed on 1,200 cleaned e-commerce orders to uncover hidden patterns, trends, and business risks. The most critical finding: over 41% of all orders and $519,674 in potential revenue are tied to cancellations and returns — a systemic issue that cuts across every product category and payment method.

## Objectives

- Calculate descriptive statistics (mean, median, standard deviation, five-number summary)
- Identify distribution shape and skewness across numeric variables
- Detect and investigate statistical outliers using the IQR method
- Map relationships between variables using Pearson correlation analysis
- Analyse order status, coupon usage, AOV by segment, and sales trends
- Deliver an executive summary with actionable business recommendations

## Tools Used

- **Python** — Pandas, NumPy
- **Visualization** — Matplotlib, Seaborn
- **Environment** — Jupyter Notebook

## Dataset

| Property | Detail |
|---|---|
| Source | Cleaned output from Project 1 |
| File | `Dataset for Data Analytics Cleaned.csv` |
| Records | 1,200 orders |
| Date Range | January 2023 – June 2025 |

## Key Findings

- **41.42% of all orders and 41.09% of total revenue ($519,674) are tied to cancellations and returns.** This rate is consistent across all payment methods and product categories, pointing to a systemic fulfillment issue rather than a problem with any single channel or product.
- **UnitPrice (r = 0.72) and Quantity (r = 0.62) are the strongest, largely independent drivers of order value** — the Quantity–UnitPrice correlation is near zero (r ≈ 0.01), meaning customers buy varying quantities regardless of price. ItemsInCart shows a moderate relationship with Quantity (r = 0.65) but only a weak link to TotalPrice (r = 0.39).
- **TotalPrice is right-skewed (skew ≈ 0.89)** — the mean ($1,054) sits noticeably above the median ($824), driven by a small number of high-value bulk orders. The median is the more reliable central measure for this dataset.
- **High-TotalPrice outliers are signal, not noise.** The 8 IQR-flagged outliers consistently involve 5-unit orders of high-value products (Laptops, Printers, Tablets) — legitimate bulk purchases worth investigating for a VIP or wholesale segment.
- **Chair and Printer are effectively tied for top revenue** ($195,620 vs. $195,612) — too close to declare a single winner without further segmentation.
- **Coupon users have a lower return rate (16–22%) than non-coupon orders (24.6%)**, suggesting coupon buyers are more committed at purchase.
- **Facebook referrals carry the highest average order value (~$1,098)** among all acquisition channels.

## Recommendations

1. Prioritise root-cause investigation into the 41% unfulfilled order rate — the single highest-impact opportunity in the dataset.
2. Expand coupon campaigns given their association with lower return rates and higher buyer commitment.
3. Shift marketing budget toward higher-AOV channels like Facebook.
4. Build targeted offers around high-quantity, high-value product bundles (Laptops, Printers, Tablets).
5. Set up ongoing monitoring of order status, AOV by segment, and monthly sales trends to catch future shifts early.

## Repository Contents

| File | Description |
|---|---|
| `DecodeLabs.ipynb` | Full EDA notebook — univariate analysis, outlier detection, correlation analysis, order status investigation, AOV breakdowns, and executive summary |
| `Dataset for Data Analytics Cleaned.csv` | Cleaned dataset (output of Project 1's data cleaning phase) |

## Techniques Applied

- Five-number summary and descriptive statistics (`df.describe()`)
- Mean vs. median skew comparison
- IQR-based outlier detection
- Pearson correlation matrix and heatmap
- Categorical cross-tabulation (OrderStatus × PaymentMethod, Product, CouponCode)
- Monthly sales trend aggregation (year-over-year)
- Average order value (AOV) breakdown by PaymentMethod, ReferralSource, and CouponCode

---
*Part of the DecodeLabs Data Analytics Industrial Training Kit — Batch 2026*
