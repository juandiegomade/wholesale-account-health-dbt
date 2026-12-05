# Dashboard spec (Power BI)

Three pages, built only on the dbt marts. Every number on the dashboard must also be
a column in a mart, so the dashboard never re-implements business logic.

## Connect

1. Power BI Desktop → **Get data → Google BigQuery** → sign in with the Google account that owns the project.
2. Project `excellent-badge-514402-s5` → dataset `dbt_dev`. (Switch to `analytics` once a prod run exists.)
3. Load these tables, **Import** mode (the largest is 780k rows):
   `mart_opportunity_summary`, `mart_account_recency`, `mart_fulfillment_gaps`, `mart_data_quality`, `fct_order_lines`, `dim_accounts`, `dim_products`.
4. Relationships (built and checked on 2026-12-04). Delete whatever Power BI auto-detects first: it treats `mart_opportunity_summary` as a lookup table for `source_system`, which makes paths ambiguous and silently deactivates `fct_order_lines → dim_products`.

   | From (many) | To (one) | Direction |
   |---|---|---|
   | `fct_order_lines[account_key]` | `dim_accounts[account_key]` | single |
   | `fct_order_lines[product_key]` | `dim_products[product_key]` | single |
   | `mart_account_recency[account_key]` | `dim_accounts[account_key]` | single |
   | `dim_accounts[source_system]` | `Source[source_system]` | single |
   | `mart_opportunity_summary[source_system]` | `Source[source_system]` | single |
   | `mart_data_quality[source_system]` | `Source[source_system]` | single |
   | `mart_fulfillment_gaps[source_system]` | `Source[source_system]` | single |

   `Source` is a calculated table, `DISTINCT ( mart_opportunity_summary[source_system] )`. Every filter on source flows from it, so one slicer filters every page. `fct_order_lines` and `mart_account_recency` get the source filter through `dim_accounts`, which keeps a single path to each table.

## Global rule: never mix sources

Sunbelt is in USD and Online Retail II in GBP. Every page gets a **single-select slicer on
`Source[source_system]`** (sync it across pages: View → Sync slicers), default `sunbelt`. Never show a total that adds both.

## Measures (DAX)

```DAX
Revenue at Risk = SUM ( mart_opportunity_summary[revenue_at_risk_dormant] )
Potential Unfilled Revenue = SUM ( mart_opportunity_summary[potential_unfilled_revenue] )
Total Opportunity = SUM ( mart_opportunity_summary[total_revenue_opportunity] )
Dormant Accounts = SUM ( mart_opportunity_summary[dormant_account_count] )
Share of Revenue at Risk = DIVIDE ( [Revenue at Risk], SUM ( mart_opportunity_summary[total_revenue] ) )
Lines Kept % = DIVIDE (
    CALCULATE ( SUM ( mart_data_quality[line_count] ), mart_data_quality[is_included] = TRUE () ),
    SUM ( mart_data_quality[line_count] )
)
Unfilled Display =
    IF ( SELECTEDVALUE ( mart_opportunity_summary[has_fulfillment_tracking] ),
         FORMAT ( [Potential Unfilled Revenue], "#,0" ), "Not measurable" )
```

Calculated column on `mart_account_recency` (for the page 2 slicer):
```DAX
Buyer Type = IF ( mart_account_recency[order_count] = 1, "One-time", "Repeat" )
```

## Page 1: Opportunity overview

The answer in five seconds.

| Visual | Fields | Note |
|---|---|---|
| 4 cards | Total Opportunity · Revenue at Risk · Unfilled Display · Dormant Accounts | Card titles use "revenue at risk" and "potential unfilled revenue", never "lost revenue" |
| Stacked bar (1 bar) | Revenue at Risk + Potential Unfilled Revenue | Shows how the total splits; Sunbelt: 199,027 + 16,368 |
| Donut or 100% bar | `mart_account_recency[account_status]`, sum of `total_revenue` | Active / At Risk / Dormant, fixed colors (green / amber / red) |
| Text box | "As of" `as_of_date` | Reminds the reader the data is historical |

## Page 2: Win-back list

What the sales team would act on.

| Visual | Fields | Note |
|---|---|---|
| Slicers | `account_status` (default Dormant), Buyer Type, `country` | Buyer Type matters: 1,251 of the 2,967 dormant Online Retail accounts ordered only once |
| Table | account_name, country, last_order_date, days_since_last_order, order_count, total_revenue | Sorted by total_revenue descending; conditional formatting on days_since_last_order |
| Histogram (column chart) | days_since_last_order in 30-day bins, count of accounts | Shows how far past the thresholds accounts sit |
| Reference lines | 45 and 90 on the histogram | The thresholds from `dbt_project.yml` |

## Page 3: Fulfillment and data quality

Proof the numbers can be trusted.

| Visual | Fields | Note |
|---|---|---|
| Bar chart (top 10) | `mart_fulfillment_gaps` sku/product_name, potential_unfilled_revenue | Sunbelt only; for Online Retail show the text "Fulfillment not tracked in this source" |
| Table | sku, fill_rate (%), short_line_count, potential_unfilled_revenue | |
| Bar chart | `mart_data_quality` line_status, line_count | "included" first, then each exclusion reason |
| Card | Lines Kept % | Sunbelt 99.6%, Online Retail 74.3% |

## Model check (DAX, run 2026-12-04)

| | Sunbelt | Online Retail II |
|---|---|---|
| Total Opportunity | 215,395 | 3,302,544 |
| Revenue at Risk | 199,027 | 3,302,544 |
| Unfilled Display | 16,368 | Not measurable |
| Dormant Accounts | 9 | 2,967 |
| Share of Revenue at Risk | 17.7% | 19.3% |
| Lines Kept % | 99.6% | 74.3% |
| Fact lines / revenue | 3,406 / 1,121,892 | 776,596 / 17,068,583 |
| One-time dormant accounts | 0 | 1,251 |

All match the BigQuery marts.

## Check before you screenshot

Page 1 with Sunbelt selected must show **215,395 / 199,027 / 16,368 / 9 dormant**. If not,
a relationship or filter is wrong; the marts are tested to those values.

## Deliverables

- `dashboards/wholesale_account_health.pbix`
- `dashboards/screenshots/page1_overview.png`, `page2_winback.png`, `page3_quality.png` (Sunbelt selected)
- One extra screenshot of page 2 with Online Retail II selected, for the README's real-data section
