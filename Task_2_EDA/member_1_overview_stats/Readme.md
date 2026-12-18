# Task 2 – EDA | Member 1: Data Overview & Statistical Analysis

## Scope
- Data overview, schema & grain verification
- Data quality summary (missingness, duplicates, referential integrity)
- Descriptive statistics (numeric, categorical, date ranges, stage counts)
- Initial findings & handoff notes for Members 2, 3, and Tasks 3–4

## Files
- `member1_eda_overview.ipynb` — Main EDA notebook with markdown explanations
- `outputs/tables/member1_data_quality_summary.csv` — Null & duplicate audit across all 6 cleaned tables
- `outputs/tables/member1_numeric_stats_master.csv` — Numeric summary (mean, std, IQR, skewness)
- `outputs/tables/member1_categorical_stats_master.csv` — Unique counts & top-category shares
- `outputs/tables/member1_date_coverage.csv` — Valid counts & min/max date ranges
- `outputs/figures/member1_missingness_by_table.png` — Missing cell percentage by table

## Key Takeaways
- **Primary grain:** `applications_analysis_master.csv` (392 rows × 24 cols, 1 row = 1 application).
- **Data quality:** 0 nulls and 0 full-row duplicates across 5 of 6 tables; 100% referential integrity.
- **Structured missingness:** The 272 missing values (55.17%) in `application_stages_clean.csv` for `interview_format`, `panel_size`, and `score` occur strictly on non-interview stages (`screened`: 185, `offer`: 61, `hired`: 26). All 221 interview rows (`interview_1`: 132, `interview_2`: 89) are complete.
- **Funnel snapshot:** 392 applications → 185 screened → 132 interview_1 → 89 interview_2 → 61 offers → 26 hires (~6.63% overall hire rate).
- **Handoff notes:** Drop mirrored ID columns (`id_job`, `id`, `id_applicant`) before modeling/dashboarding; parse date columns as datetimes before trend or time-to-hire calculations.