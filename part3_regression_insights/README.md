# Part 3 – Regression-Based Business Insights & Model Interpretation

## Business Problem

A retail chain wants to understand which factors are most strongly associated with monthly sales performance across stores.

The goal is to support business decisions related to marketing, inventory, staffing, and store operations.

## Dataset Description

The dataset contains store-level performance information including:

- monthly_sales
- monthly_profit
- marketing_spend
- footfall
- inventory_availability_pct
- customer_rating
- store_type
- region
- and other operational variables

## Dependent Variable

- monthly_sales

## Independent Variables

Numerical Variables:

- marketing_spend
- footfall
- avg_discount_pct
- staff_count
- inventory_availability_pct
- competitor_distance_km
- customer_rating

Categorical Variables:

- region
- store_type
- holiday_flag

## Regression Approach

Two simple regression models were evaluated:

1. monthly_sales ~ marketing_spend
2. monthly_sales ~ footfall

A final multiple regression model was designed using:

- marketing_spend
- footfall
- inventory_availability_pct
- Mall dummy variable

## Dummy Variable Approach

Categorical variable used:

- store_type

Reference Category:

- Residential

Dummy Variables:

- High_Street
- Airport
- Mall

## Model Comparison Summary

| Model | R-Squared |
|---------|---------|
| Marketing Spend | 0.16 |
| Footfall | 0.73 |

Footfall demonstrated stronger explanatory power.

## Final Model Selected

monthly_sales = f(marketing_spend, footfall, inventory_availability_pct, Mall)

## Business Recommendation

Focus on increasing customer footfall while maintaining effective marketing investment and inventory availability.

## Assumptions and Limitations

- Regression measures association, not causation.
- External factors may influence sales.
- Seasonality and local events are not fully captured.

## Screenshots Included

- simple_regression_output.png
- multiple_regression_output.png
- residuals_preview.png
- model_comparison_preview.png