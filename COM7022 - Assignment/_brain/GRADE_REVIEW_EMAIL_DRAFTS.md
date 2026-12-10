# Grade Review Email (Final)

**Subject:** Formal Grade Review Request – Student ID: 25199053 (COM7022)

Dear Priya,

I am writing to formally request a re-evaluation of my **COM7022** submission (Student ID: **25199053**, Turnitin ID: `trn:oid:::9919:426704112`), graded **63/100** (Task 1: 43, Task 2: 20).

I spared no effort on this project, and receiving the lowest mark of my MSc programme—especially in today's highly competitive job market—directly harms my academic standing and career prospects. Having already had a grading error acknowledged and formally reported in another module last term, it is deeply concerning to see clear discrepancies between my submitted report and the feedback here:

1. **Turnitin Similarity (50% → 1%):** My public GitHub repository (`https://github.com/kvmmn/_COM7022_MachineLearning`) is cited on the **cover page** and its code appears in **Appendix A**. As shown in the attached Turnitin report, excluding that single source drops **Overall Similarity from 50% to 1%** (0% Publications, <1% per source). There is no external plagiarism.
2. **Real-Time Workflow & Algorithm Justification:** **Section 7.5 (Table 15)** evaluates all four models across five production criteria (100% coverage, instant nearest-centroid scoring, refresh stability, linear scaling, explainability), and **Section 7.3 (Table 14)** provides a deployable depth-3 decision tree (89.8% CV accuracy).
3. **Critical Metrics & Independent Validation:** **Sections 4.5–4.6 & 7.2–7.5** explicitly critique metric divergence across $k$, HDBSCAN's 0.480 selection bias, DBSCAN's degenerate 91% cluster, Ward's 0.480 instability, and the `"More than 10 available"` stock artefact. Independent validation is provided via 30-resample bootstrap (**ARI 0.929 ± 0.033**), sensitivity tests (**Table 12**), and 50% randomized A/B tests with stop rules (**Section 7.6**).
4. **Dataset Scope & Measurable KPIs:** `Sales-[5444].csv` contains no profit-margin, ad-spend, or conversion fields—a constraint explicitly acknowledged in **Sections 7.6 & 9** (`price × sold` is clearly defined as an *indicative revenue proxy*). **Section 8** specifies concrete timelines (30/60-day inventory rules, 4-week ad-pause pilot) and KPIs (stock-out rates, restock/delist ratios, bundle conversion, net sales per ad dollar).

Since the Turnitin flag was misattributed and every technical critique in the feedback is already addressed in the report, **63/100** does not reflect the quality of this work. I respectfully request a full re-marking—or an independent second marking—strictly on its analytical and technical merits.

Best regards,  
[Your Full Name]  
Student ID: 25199053
