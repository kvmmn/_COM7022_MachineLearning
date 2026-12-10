# Grade Review & Point-by-Point Rebuttal (2026-12-09)

## 1. Assessment & Turnitin Record
- **Module:** COM7022 - Machine Learning (Arden University Berlin)
- **Student Number:** `25199053`
- **Grader:** Priya Pattanaik
- **Graded On:** Wednesday, 9 December 2026, 12:34 PM
- **Grade:** **63.00 / 100.00** (`Task 1: 43`, `Task 2: 20`)
- **Turnitin Submission ID:** `trn:oid:::9919:426704112` (Submitted Nov 15, 2026, 5:29 PM GMT+1)
- **Turnitin Similarity:** `50%` (default) → **`1%` Overall Similarity** when excluding 1 source (the student's own public GitHub repository: `https://github.com/kvmmn/_COM7022_MachineLearning`):
  - Internet sources: `1%` (all individual sources `<1%`)
  - Publications: `0%`
  - Submitted works: `1%` (all individual sources `<1%`)

---

## 2. Point-by-Point Rebuttal Against Submitted Portfolio

| Feedback Item | Evidence in Submitted Portfolio (`COM7022_Portfolio_25199053_final.docx`) & Dataset (`Sales-[5444].csv`) |
|---|---|
| **1. 50% Turnitin similarity / plagiarism** | The public GitHub repository (`https://github.com/kvmmn/_COM7022_MachineLearning`) is explicitly cited on the **cover page** and its code is reproduced in **Appendix A**. Turnitin report `trn:oid:::9919:426704112` confirms that excluding this single source drops overall similarity to **1%** (`0%` publications, `<1%` per individual source). |
| **2. Model architectures, real-time workflow & algorithm justification** | **Section 3.2 (Table 5)** compares all four architectures. **Section 7.5 (Table 15)** evaluates K-Means, Ward, DBSCAN, and HDBSCAN across five real-time production criteria (100% coverage, instant nearest-centroid scoring for new listings, refresh stability, linear scalability, and managerial explainability). **Section 7.3 (Table 14)** provides a deployable depth-3 decision tree (`89.8%` CV accuracy). **Sections 7.1–7.2** justify unsupervised clustering and `k = 4` on this continuous market spectrum. |
| **3. Critical interpretation of evaluation metrics & independent validation** | **Section 4.5 (Table 10)** critiques each metric's assumptions. **Sections 4.6, 7.2, 7.4 & 7.5** expose selection bias in HDBSCAN's Silhouette (`0.480` on only `53%` non-noise points), DBSCAN's degenerate `90.7%` single cluster (`ARI 0.749`), Ward's instability (`ARI 0.480`), and the `"More than 10 available"` stock-censoring artefact. Independent validation is provided via 30-resample bootstrap (`ARI 0.929 ± 0.033`), seed/outlier sensitivity checks (**Table 12**: `0.964` and `0.943`), supervised rule extraction (**Table 14**), and controlled 50% randomized A/B tests with explicit stop rules (**Section 7.6**). |
| **4. Business evidence, financial assumptions, implementation steps & KPIs** | `Sales-[5444].csv` contains only 10 columns and has **no** profit-margin, ad-spend, or conversion-rate fields. **Sections 7.6 & 9 (Limitations)** explicitly state this constraint and define `price × sold` strictly as an *indicative revenue proxy* rather than accounting profit. **Sections 7.6 & 8** define concrete timelines (30-day restock notices, 60-day delisting, 4-week 50% ad-pause pilot) and measurable KPIs (stock-out rates, 30-day restock/delist ratios, bundle conversion, net sales per advertising dollar). |
