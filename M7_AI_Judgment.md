# M7: AI Judgment & Verification

## 1. Where AI Helped
AI accelerated the technical workflow across the project: structuring the M1 cleaning audit pipeline (exact duplicates, test orders, `order_id` deduplication, UTC-to-IST normalization), scaffolding SQL/Python aggregations for the 12 business questions in M3, drafting the SRM/city-balance/novelty-decay experiment readout in M4, and setting up the initial Looker Studio layout and KPI cards in M5.

## 2. How I Verified AI's Output
Rather than trusting AI-generated code or numbers blindly, I verified every stage against the raw dataset and business rules:
* Audited exact row counts at every cleaning step (`340,249` raw → `339,116` after exact duplicates → `338,205` after test orders → `335,647` after `order_id` dedup → **`316,981` delivered orders**).
* Confirmed `102,224` raw UTC (`'Z'`) timestamps were properly converted to IST before defining the 00:00–04:00 IST night window.
* Cross-checked dashboard KPI totals in Looker Studio against my Colab notebook outputs (`316,981` orders, `₹566.69` AOV, `₹92.82` margin/order, `99.14%` repeat rate, `67.82%` on-time %) and tested the live dashboard in an Incognito window.

## 3. Concrete Places Where AI Was Wrong (and How I Fixed Them)
1. **Q9 Refund Rate Sign Error (M2/M3):** AI's initial calculation for night vs. day refund rate returned a **negative value** because `refunded_gmv` is stored as negative rows in the dataset. I caught the sign issue against the business question definition, updated the formula to use `ABS(SUM(refunded_gmv)) / ABS(SUM(gmv)) * 100`, and got the correct positive rates (**Night: 3.69% | Day: 1.65%**).
2. **Colab Drive Mount / File Path Error:** While running the second notebook (`02_analysis_and_12_questions.ipynb`), AI-suggested code failed to load the dataset because Google Drive was not mounted properly and the file path didn't match `/content/drive/MyDrive/Zippto_Project/`. I verified the directory structure, mounted Drive explicitly, and corrected the path before re-running the analysis.
3. **Looker Studio Data Source & Chart Setup Errors (M5):** When building the M5 dashboard, the initial chart setup ran into errors referencing the wrong source/field configuration for `Weekly Orders Trend`. I adjusted the chart edit settings and data source mapping so both `control` and `free_delivery` trend lines and the city × hour-band bar chart rendered cleanly without errors.
