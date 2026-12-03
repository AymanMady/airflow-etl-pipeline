# `dbt/ecommerce_dbt/tests/assert_positive_average_order_value.sql`

> The average order value must be strictly positive and plausible  
> A guard rail against two classic mistakes: a botched division producing 0,  
> and a unit error (cents treated as euros) producing an absurd average  
> basket.

- **Kind**: dbt model
- **Size**: 17 lines, 1 statement(s)

## Upstream dependencies

- model `daily_sales` (via `ref`)
