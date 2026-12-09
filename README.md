# dbt + Snowflake: from raw orders to a tested fact table

A dbt Core project on Snowflake that I built during the Ironhack Data Engineering bootcamp. It takes raw customer and order data (100 customers, about 500 orders) and turns it into `fct_orders`, a clean fact table that's ready for reporting.

## How the data flows

```
seeds (CSV) ─► raw.customers, raw.orders
                 │
                 ▼
staging (views)          stg_customers, stg_orders      cast types, trim and upper-case statuses
                 │
                 ▼
intermediate (ephemeral) int_order_payments              order amount and net amount (refunds count as 0)
                 │
                 ▼
marts (incremental)      fct_orders                      orders joined with customer details
```

Run `dbt docs generate && dbt docs serve` to see the full lineage graph.

## What I used and why

- **Layers:** staging cleans one source at a time, intermediate holds the business logic, and the mart is what analysts query. Each layer has its own materialisation: staging models are views, the intermediate model is ephemeral, and `fct_orders` is a table.
- **Incremental loading:** `fct_orders` only adds orders it hasn't seen yet, so a rerun doesn't rebuild the whole table.
- **Macro:** `calculate_order_amount()` keeps the quantity × price logic in one place.
- **Tests:**
  - `unique` and `not_null` on keys.
  - A `relationships` test so every order points to a real customer.
  - `dbt_utils.accepted_range` on amounts.
  - A custom SQL test, `assert_positive_order_amounts`, that fails if any net amount is negative.
- **Snapshot:** `customers_snapshot` keeps a history of customer e-mail changes (check strategy), so an old address isn't lost when it gets updated.

## Run it

1. Install dbt for Snowflake: `pip install dbt-snowflake`
2. Copy `profiles.example.yml` into `~/.dbt/profiles.yml` and set `SNOWFLAKE_ACCOUNT`, `SNOWFLAKE_USER` and `SNOWFLAKE_PASSWORD` as environment variables.
3. Then:

```bash
dbt deps        # installs dbt_utils
dbt seed        # loads the CSVs into Snowflake
dbt run
dbt test
dbt snapshot
```

## What I'd add next

Use `status_mapping.csv` (already in `seeds/`) to map raw status codes, add a `dim_customers` model, and schedule the run with Airflow.
