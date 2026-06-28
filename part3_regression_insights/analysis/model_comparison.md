# Model Comparison

## Model 1: Marketing Spend

- Dependent Variable: monthly_sales
- Independent Variable: marketing_spend
- R-Squared: 0.16

### Interpretation
Marketing spend shows a moderate positive relationship with monthly sales. The model explains approximately 16% of the variation in sales.

### Business Usefulness
Useful for understanding the impact of marketing investment, but not strong enough to be used alone for forecasting.

---

## Model 2: Footfall

- Dependent Variable: monthly_sales
- Independent Variable: footfall
- R-Squared: 0.73

### Interpretation
Footfall shows a very strong positive relationship with monthly sales. The model explains approximately 73% of the variation in sales.

### Business Usefulness
Highly useful for sales planning and forecasting because customer traffic is strongly associated with sales performance.

---

## Comparison Summary

| Model | Variables Used | R-Squared | Business Usefulness |
|---------|---------|---------|---------|
| Model 1 | marketing_spend | 0.16 | Moderate |
| Model 2 | footfall | 0.73 | Strong |

## Final Selection

Model 2 was selected as the stronger simple regression model because it explains a much larger proportion of sales variation.

## Limitations

- Regression measures association, not causation.
- Other business factors may influence sales.
- External events and seasonality are not fully captured.