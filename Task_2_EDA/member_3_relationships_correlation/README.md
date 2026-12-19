# Task 2 – EDA | Member 3: Recruitment Relationships & Correlation Analysis

**Project:** Recruitment Analytics Dashboard
**Branch:** `task-2-eda`
**Notebook:** `member3_relationships_correlation.ipynb`
**Input:** Cleaned Task 1 datasets (`Task_1_Cleaned_Datasets_and_Report/`) 

## 1. Purpose

This analysis examines relationships between recruitment variables: candidate experience, salary, job characteristics, application source, interview scores, application timing and recruitment outcome. Correlation does not imply causation.

## 2. Record grain and data preparation

Record grain was chosen per question to avoid duplicated rows, as advised in the Member 2 handoff.

| Question | Grain | Rows |
|---|---|---|
| Numeric correlations, source vs outcome, timing vs stage | Application (master table + aggregated stages) | 392 |
| Salary by work pattern / employment type | Job (`jobs_clean.csv`) | 70 |
| Interview score analysis | Interview event (interview_1 / interview_2 with a score) | 221 |

**Preparation steps**
- Parsed `applied_at`, `posted_on`, `joined_on` and `entered_at` as datetimes.
- Aggregated `application_stages_clean.csv` to one row per application (`furthest_stage_rank`, `n_stage_events`, `avg_interview_score`, `last_stage_date`) before a left join to the master table. Row count stayed at 392 (checked with an assertion).
- Stage rank: 1 = screened, 2 = interview 1, 3 = interview 2, 4 = offer, 5 = hired. 0 = no stage record.
- Derived variables: `salary_mid = (salary_min + salary_max) / 2`, `salary_range = salary_max - salary_min`, `days_posted_to_applied`.
- Excluded identifiers (`id_application`, `job_id`, `applicant_id`, etc.) and personal fields (`first_name`, `last_name`, `email`).
- Missing `score`, `panel_size` and `interview_format` values occur only on non-interview stages by design and were **not imputed**.
- `n_stage_events` is identical to `furthest_stage_rank`, so only the latter was used.
- Data checks: no salary_min > salary_max and no negative day counts.

**Outcome grouping used for source analysis:** No stage record (207) / Screened or interview (stages 1-3) / Offer or hired (stages 4-5).

## 3. Methods

| Data type | Method |
|---|---|
| Numeric vs numeric | Spearman rank correlation (data are skewed or ordinal) |
| Numeric across groups | Kruskal-Wallis test, box plots |
| Categorical vs categorical | Chi-square test and Cramér's V |

Significance level: 0.05. About 20 tests were run, so isolated significant results should be treated as exploratory.

## 4. Key findings

| # | Relationship | Result | Interpretation |
|---|---|---|---|
| 1 | Years of experience vs salary midpoint (n=392) | r = 0.02, p = 0.66 | No relationship |
| 2 | Years of experience vs salary range, application timing, stage reached | all \|r\| < 0.08, p > 0.15 | No relationship |
| 3 | Salary midpoint vs salary range | r = 0.23, p < 0.001 | Significant, but expected because both are derived from the same salary fields |
| 4 | Salary midpoint by work pattern (70 jobs) | Kruskal-Wallis p = 0.17 | No significant difference. Hybrid median is lower (about 64k vs about 87k for remote and on-site) |
| 5 | Salary midpoint by employment type (70 jobs) | Kruskal-Wallis p = 0.69 | No significant difference |
| 6 | Application source vs outcome (n=392) | Chi-square p = 0.21, Cramér's V = 0.10 | No significant association. Referral and recruiter applications show the highest offer/hired share (about 22-24%) and job board the lowest (about 12%), descriptive only |
| 7 | Interview score vs panel size (n=221) | r = -0.14, p = 0.034 | Weak negative relationship. Panels of 4 have lower scores. Exploratory |
| 8 | Interview score vs years of experience (n=221) | r = -0.08, p = 0.24 | No relationship |
| 9 | Interview score by interview format | Kruskal-Wallis p = 0.99 | No difference between phone, video and on-site |
| 10 | Days from posting to application vs furthest stage | r = 0.03, p = 0.54 (n=392); r = 0.05, p = 0.55 (n=185) | No relationship |

**Overall insight:** In this dataset, candidate experience, salary, job type, source and application timing show little or no measurable relationship with how far an application progresses. Interview scores are also largely independent of format and experience. The one weak signal (panel size vs score) should be checked with more data before acting on it.

## 5. Limitations

- **Repeated values:** job and company attributes repeat across applications, and applicants and interview events repeat, so observations are not fully independent.
- **Missing stage records:** 207 of 392 applications (53%) have no stage record. It is unknown whether these were rejected, withdrawn or not recorded, so they are labelled "No stage record" only.
- **Chi-square assumption:** the minimum expected cell count was 4.2 (below the usual 5). The result is non-significant either way, but it should be interpreted cautiously.
- **Multiple testing:** about 20 tests were run with no correction, so the panel-size result (p = 0.034) could be due to chance.
- **Small job-level sample:** salary comparisons by work pattern and employment type use only 70 jobs, which limits power.
- **Stage rank is ordinal:** treated with Spearman, so distances between stages are not assumed equal.
- **Correlation is not causation.**

## 6. Output files

**Figures (`figures/`)**
1. `01_spearman_heatmap.png`
2. `02_experience_vs_salary.png`
3. `03_salary_by_group.png`
4. `04_source_vs_outcome.png`
5. `05_interview_scores.png`
6. `06_timing_vs_stage.png`

**Tables (`tables/`)**
- `spearman_pairs.csv`, `spearman_matrix.csv`
- `salary_by_work_pattern.csv`, `salary_by_employment_type.csv`
- `source_vs_outcome_counts.csv`, `source_vs_outcome_percent.csv`
- `score_by_format.csv`
- `summary_tests.csv`

## 7. Reproducing

Pull `task-2-eda`, install `pandas numpy matplotlib seaborn scipy`, and run `member3_relationships_correlation.ipynb` from top to bottom.
