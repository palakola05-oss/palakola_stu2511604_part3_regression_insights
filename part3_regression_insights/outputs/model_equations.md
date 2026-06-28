# Model Equations

## Simple Regression Model 1

Dependent Variable: monthly_sales

Equation:

monthly_sales = a + b(marketing_spend)

R-Squared: 0.16

Interpretation:
Marketing spend has a positive association with monthly sales. Stores with higher marketing spend tend to generate higher sales.

---

## Simple Regression Model 2

Dependent Variable: monthly_sales

Equation:

monthly_sales = a + b(footfall)

R-Squared: 0.73

Interpretation:
Footfall has a strong positive association with monthly sales. Stores with more customer visits generally achieve higher sales.

---

## Multiple Regression Model

Dependent Variable: monthly_sales

Equation:

monthly_sales = a
+ b1(marketing_spend)
+ b2(footfall)
+ b3(inventory_availability_pct)
+ b4(Mall)

Interpretation:

- marketing_spend: Represents the contribution of marketing activity.
- footfall: Represents customer traffic.
- inventory_availability_pct: Represents product availability.
- Mall: Dummy variable indicating whether a store is located in a mall.

---

## Dummy Variable Approach

Categorical Variable Used:

store_type

Reference Category:

Residential

Dummy Variables Created:

- High_Street
- Airport
- Mall

Residential was used as the reference category to avoid redundancy and multicollinearity.

---

## Final Model Selected

The final model includes:

- marketing_spend
- footfall
- inventory_availability_pct
- Mall dummy variable

Reason for Selection:

The model combines customer traffic, marketing activity, inventory availability, and store characteristics to provide stronger business insight than a single-variable model.