# MEMORANDUM

**To:** Chief Financial Officer, Zippto  
**From:** Gade Yasaswi, Data Analyst  
**Date:** December 27, 2026  
**Subject:** Zippto Night Owl (00:00–04:00 IST) Profitability & Free-Delivery Experiment — Decision Memo

---

## 1. The Decision
**Pause blanket free delivery immediately and restructure Night Owl operations rather than scaling as-is.**  
Do **not** roll out free delivery permanently across the 00:00–04:00 IST window. Keep Night Owl running only if night store fixed costs and delivery subsidies are brought under control—specifically, replace unconditional free delivery with a minimum cart threshold above ₹500 and optimize night-store staffing/hours in the highest-loss cities (starting with Gurugram and Mumbai).

## 2. Three Pieces of Evidence

1. **Night Owl Orders Are Deeply Margin-Negative (Unit Economics):**  
   After cleaning 340,249 raw rows down to **316,981 delivered orders** (16 weeks), post-launch night orders average **₹-74.20 contribution margin per order** compared to **₹97.17** for day orders—even after accounting for the 22% gross margin on goods, ₹7.00 packaging cost, hourly rider costs, and the ₹2,300/store-night fixed overhead (including zero-order store-nights). Every city is negative at night, with **Gurugram worst at ₹-75.22/order** (Mumbai: ₹-74.90, Bengaluru: ₹-73.51, Hyderabad: ₹-73.25). Lower night AOV (**₹475.08** vs. **₹575.30** day) and higher refund rates (**3.69%** vs. **1.65%** day) further erode unit economics.

2. **Free Delivery Erodes Margin While Its Lift Fades (Experiment Readout):**  
   In a properly balanced A/B test (`control`: 20,902 users; `free_delivery`: 21,098 users; SRM p = 0.3389, city balance p = 0.4925, 0 duplicate customers), free delivery increased overall night orders/user by **+13.55%** (0.8490 vs. 0.7477, p = 1.798e-10; post-launch Q12 intent-to-treat lift: **+14.85%** at 0.7467 vs. 0.6501) and nudged conversion by **+0.43%** (p = 0.0257). However, it did **not** move AOV (**-0.16%**, p = 0.3588) and **reduced margin proxy per order by ₹2.79 (-2.96%, p = 8.402e-38)**. More importantly, the weekly lift showed a classic novelty decay: peaking at **+33.37%** in launch week (`2026-09-28`), falling to **+10–14%** in weeks 3–6, and collapsing to **+0.73%** by week 8 (`2026-11-16`).

3. **Customer Habit Exists, Giving Us Leverage to Optimize (Demand & SLA):**  
   Night Owl is **16.89%** of post-launch delivered orders, with an **85.72%** night repeat rate (customers placing ≥2 night orders) and stronger on-time SLA performance than daytime (**80.31%** vs. **66.58%**). Demand and reliability are proven—the problem is pricing, subsidy, and fixed-cost structure, not customer interest.

## 3. Key Risks & Mitigations

* **Permanent Subsidy Burn:** Keeping free delivery permanently locks in a **₹2.79/order** margin loss even as order lift approaches zero (+0.73% in week 8). *Mitigation:* End blanket free delivery; test a targeted minimum-order threshold to lift night AOV from ₹475.08 closer to day levels (₹575.30).
* **Idle Store-Night Overhead:** Spreading ₹2,300/night across low-volume stores drives every city into negative night margin. *Mitigation:* Consolidate dark stores during 02:00–04:00 IST or pause lowest-utilization stores in Gurugram and Mumbai first.
* **Post-Launch Measurement Noise:** Pre-launch weeks (`2026-08-03` to `2026-09-21`) had minimal night volume (0.003–0.005 orders/user) compared to post-launch (0.087+/user), and an 8-week post-launch window can still hide seasonal shifts. *Mitigation:* Track post-launch-only cohorts in a 4-week holdout before making any irreversible city-level shutdowns.
