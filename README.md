# AI Data Platform — CIA + PandasAI

Data Analyst Intern capstone submission covering SQL data foundations, multi-table profiling, and Python for data analysis (Pandas, NumPy, visualization, and statistics) on the synthetic Indian Business Dataset (`practice_nse500_companies_synthetic.csv`).

## Week 1 Progress (5/5 lessons)
- **Day 1 — SQL Fundamentals:** `SELECT`, `FROM`, `WHERE`, filtering operators (`AND` / `OR` / `NOT`, `LIKE`, `IN`, `BETWEEN`, `IS NULL`)
- **Day 2 — SQL Joins:** Combining tables and validating join keys
- **Day 3 — SQL Aggregations:** `GROUP BY`, `HAVING`, row-count profiling, null/duplicate checks
- **Day 4 — SQL Subqueries & CTEs:** Multi-step query structuring and summary metrics
- **Day 5 — Python for Data (Pandas Basics):** Initial DataFrame inspection and EDA setup

## Week 2 Progress — Python for Data Analysis
- **Data Cleaning (Day 4):** Missing values (`isnull().sum()`, deletion vs. imputation), duplicate removal, string standardization, and IQR outlier detection/capping (`cleaned_dataset.csv`, `cleaning_log.md`)
- **Data Visualization:** Matplotlib & Seaborn basics, line charts for trends, heatmaps, and `pairplot()`
- **Statistics Fundamentals:** Standard deviation, normal distribution, p-values, and correlation vs. causation
- **NumPy for Data (Day 5):** 1D/2D/3D arrays, vectorization vs. loops, broadcasting, indexing/masking, and summary stats (`numpy_analysis.ipynb`, `project_task_day5.py`)
- **Project & Git Workflow:** Applied EDA to the Indian Business Dataset and committed/pushed deliverables across feature branches and `main`

## Planned Repository Structure
- `README.md` — Project overview and weekly progress
- `sql/` — Week 1 SQL queries (Days 1–4)
- `notebooks/` — EDA & NumPy notebooks (`.ipynb`) and Python scripts (`project_task_day5.py`)
- `data/` — Cleaned datasets and logs (`cleaned_dataset.csv`, `cleaning_log.md`)
