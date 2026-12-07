# `dbt/ecommerce_dbt/models/staging/stg_customers.sql`

> stg_customers - the customer preparation layer  
> The role of staging: make the source CLEAN AND READABLE, with no business  
> logic at all. We rename, we type, we derive simple fields. Nothing more.  
> One staging model = one source. No join, no aggregate. That discipline

- **Kind**: dbt model
- **Size**: 39 lines, 1 statement(s)

## Upstream dependencies

- source `raw.customers`

## Steps (CTEs, in order)

1. `source`
2. `renamed`
