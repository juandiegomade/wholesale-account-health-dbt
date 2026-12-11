{% docs __overview__ %}
# Wholesale Account Health

A dbt project on BigQuery that answers two questions for a wholesale distributor:

1. **Which accounts have quietly stopped ordering, and how much were they worth?** (revenue at risk)
2. **How much was ordered but never shipped?** (potential unfilled revenue)

It rebuilds a Python pipeline I had already validated as tested, documented SQL models. A parity test proves the dbt version matches the Python results to the dollar.

Code, setup and write-up: [github.com/juandiegomade/wholesale-account-health-dbt](https://github.com/juandiegomade/wholesale-account-health-dbt)

## Results

| | Sunbelt Wholesale Foods (synthetic) | Online Retail II (real UK giftware wholesaler) |
|---|---|---|
| Order lines, raw → kept | 3,421 → 3,406 | 1,044,848 → 776,596 |
| Accounts | 30 | 5,852 |
| Dormant accounts (no order in 90+ days) | 9 | 2,967 |
| Revenue at risk in dormant accounts | $199,027 | £3,302,544 |
| Potential unfilled revenue | $16,368 | not measurable |

Revenue at risk is not lost revenue. It is what the now-dormant accounts bought during the period, so it sizes a win-back list rather than forecasting what comes back.

## How to explore these docs

- **Lineage graph:** click the blue button at the bottom right to see the whole flow from raw tables to marts.
- **Start at the outputs:** `mart_opportunity_summary` holds the headline numbers above; `mart_account_recency` holds the account list; `mart_data_quality` counts every excluded line by reason.
- **The business rules live in one model:** `int_order_lines__cleaned`. Each line gets an `exclusion_reason` instead of being deleted, which is what makes the data quality mart possible.
- **Each model page** lists its columns, its tests and the compiled SQL.

## Layers

| Layer | Materialization | What it does |
|---|---|---|
| Staging | views | Rename, convert types, trim, flag. No business rules and no rows removed. |
| Intermediate | views | Union both sources into one shape, then apply the business rules. |
| Marts | tables, with enforced contracts | Facts, dimensions and the analysis outputs a dashboard reads. |

## Tests

- **Parity:** Sunbelt totals must equal the Python pipeline's ($215,395) within $1.
- **Reconciliation:** no rows lost or added between raw, staging and the cleaned model; mart totals agree with the fact table.
- **Column tests** on every model: unique and filled keys, allowed values, and links from facts to dimensions.

Every push to `main` runs `dbt build` in CI and republishes this site only if every test passes.

**Stack:** BigQuery · dbt Core · sqlfluff · GitHub Actions · Power BI
{% enddocs %}
