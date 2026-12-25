# 12 Business Questions — Answer Table

| q_id | question | answer | why_this_filter | query_or_logic |
|:---|:---|:---|:---|:---|
| Q1 | Delivered orders after cleaning (all 16 weeks) | 316,981 | Excludes test orders, duplicates, refunds, and cancellations so volume reflects real completed deliveries. | COUNT(*) FROM orders_delivered_final |
| Q2 | Net GMV by city since launch (ranked) | Bengaluru: ₹32,119,888.75; Mumbai: ₹29,161,024.59; Gurugram: ₹17,013,914.02; Hyderabad: ₹16,812,980.89 | Post-launch window isolates the 8-week rollout; subtracting refunded GMV avoids overstating realized revenue. | delivered_gmv + refunded_gmv(negative) GROUP BY city_clean (IST >= 2026-09-28) |
| Q3 | Share of orders since launch that are night orders (%) | 16.89% | Uses delivered post-launch orders with IST timestamps so UTC/legacy_pos shifts do not distort night share. | AVG(is_night)*100 ON delivered since launch |
| Q4 | AOV (GMV) of night vs day orders since launch | Night: ₹475.08; Day: ₹575.30 | Delivered-only GMV prevents cancelled or refunded baskets from pulling average order value down. | AVG(gmv) GROUP BY is_night ON delivered since launch |
| Q5 | On-time % (night vs day since launch) | Night: 80.31%; Day: 66.58% | SLA compliance only applies to delivered orders with valid promised vs actual delivery times. | AVG(delivered_minutes <= promised_minutes)*100 GROUP BY is_night |
| Q6 | Contribution margin per order (night vs day since launch) | Night: ₹-74.20; Day: ₹97.17 | Includes discounts, rider cost by hour, packaging, and zero-order store-nights so fixed night overhead isn't hidden. | gm*(gmv-discount)+fee-pkg-rider_cost-night_store_alloc |
| Q7 | City with most negative contribution margin per night order | Gurugram (Gurugram: ₹-75.22, Mumbai: ₹-74.90, Bengaluru: ₹-73.51, Hyderabad: ₹-73.25) | Filtering to night delivered orders isolates where fixed store overhead and promos hit hardest. | MIN(AVG(contrib_margin)) GROUP BY city_clean WHERE is_night=True |
| Q8 | Night repeat rate (% of night customers with >=2 night orders) | 85.72% | Denominator is customers with >=1 delivered night order so one-time curiosity buyers don't dilute habit retention. | AVG(order_cnt >= 2)*100 per customer_id with >=1 night order |
| Q9 | Refund rate (refunded GMV % of GMV, night vs day) | Night: 3.69%; Day: 1.65% | Uses all non-test orders (including REFUNDED) because delivered-only tables drop refunded rows. | ABS(SUM(refunded_gmv)) / ABS(SUM(gmv)) * 100 GROUP BY is_night |
| Q10 | Duplicate order rows removed | 1,133 | Computed on raw orders.csv before deduplication so the audit trail matches source ingestion. | COUNT(*) - COUNT(DISTINCT *) ON raw orders.csv |
| Q11 | Raw rows with timestamps in UTC ('Z') | 102,224 | Counts raw 'Z' (UTC) rows to prove why mixed timezone normalization was required. | COUNT(*) WHERE created_at LIKE '%Z' ON raw orders.csv |
| Q12 | Experiment night orders per assigned user & % lift | control: 0.6501; free_delivery: 0.7467; Lift: +14.85% | Intent-to-treat denominator keeps all assigned users (including 0-order users) to avoid selection bias. | AVG(night_orders) LEFT JOIN experiment_assignment |

Source of truth: `answers_12_questions.csv` (reconciled with `02_analysis_and_12_questions.ipynb`).
