# Zippto Night Owl: Late-Night Delivery Profitability Analysis

Working notes and analysis for the 16-week late-night delivery dataset (00:00–04:00 IST), unit economics, and free-delivery experiment evaluation.
End-to-end analysis of Zippto's late-night delivery window (`00:00–04:00` IST) and free-delivery A/B test across 16 weeks.

## Quick Links
- **Live Dashboard (Looker Studio):** [https://datastudio.google.com/reporting/145d91aa-4dfb-424f-86b4-85a126a332b1]
- **Full Report (M1–M7):** [https://docs.google.com/document/d/1WrSQlQyMl3J8nDoU2WRfKivymscypUiCSG3YCT4qqno/edit?usp=drivesdk]
- **CFO Memo (1-page):** `M6_CFO_Memo.md`
- **AI Judgment & Verification:** `M7_AI_Judgment.md`

## Key Numbers
- **Audit Trail:** `340,249` raw rows → `316,981` delivered orders (`102,224` raw UTC `'Z'` rows normalized; `29,343` night-owl delivered orders)
- **Contribution Margin / Order:** Night `₹-74.20` vs. Day `₹97.17` (most negative city: Gurugram at `₹-75.22`)
- **Night Habit & SLA:** `16.89%` post-launch night share | `85.72%` repeat rate (≥2 night orders) | `80.31%` on-time (vs. `66.58%` day)
- **Experiment (Free Delivery vs. Control):** `+13.55%` night orders/user (`p = 1.798e-10`), `-₹2.79` margin proxy/order (`p = 8.402e-38`), novelty faded from `+33.37%` (week 1) to `+0.73%` (week 8)

## Recommendation
Pause blanket free delivery, introduce a minimum-cart threshold (above ₹500) rather than unconditional waivers, and restructure night-store hours/costs in underperforming cities (starting with Gurugram and Mumbai).

## Repo Contents
- Cleaning & analysis notebooks / SQL queries
- `answers_12_questions.csv` (or M3 answers table)
- `M6_CFO_Memo.md`
- `M7_AI_Judgment.md`


