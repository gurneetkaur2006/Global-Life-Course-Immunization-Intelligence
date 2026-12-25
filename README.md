# Global Life-Course Immunization Intelligence System

An end-to-end **Data Engineering, Supervised Machine Learning, and Power BI** pipeline evaluating global vaccination equity, clinical dropout gaps, and post-COVID recovery across childhood, adolescent, and adult life stages.

## Key Engineering & Analytical Highlights
* **Multi-Source ETL Pipeline:** Integrated 5 real-world datasets (WHO/UNICEF WUENIC, World Bank WDI, UN Population Prospects, WHO VPD Surveillance, COVID-19) using Pandas (`melt`, `pivot_table`, relational left joins) into **8,370 authentic country-year records across 22 variables**.
* **Domain Feature Engineering:**
  * **System Dropout Rate (%):** Attrition gap between initial DTP1 access and third-dose DTP3 completion.
  * **Zero-Dose Child Burden:** Exact headcount of unprotected infants derived using UN surviving infant populations.
  * **Pandemic Recovery Score:** Post-COVID 2024 DTP3 coverage benchmarked against 2019 baselines.
* **Machine Learning Regression (80/20 Split):**
  * **Random Forest Regressor:** **68.51% R²** | **7.90% MAE**
  * **Linear Regression (Baseline):** 53.28% R²
  * **Top Socioeconomic Predictors:** Infant Mortality (~0.63) and Fertility Rate (~0.18).
* **Interactive Business Intelligence:** Multi-page Microsoft Power BI dashboard (`visual.pbix`) with KPI cards, regional slicers, and outbreak scatter diagnostics.

## Tech Stack
* **Languages & Libraries:** Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
* **BI & Environment:** Microsoft Power BI Desktop, Jupyter Notebook
