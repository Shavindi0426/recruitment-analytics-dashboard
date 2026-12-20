# Task 3 – Recruitment KPI Analysis

## Member 2: Recruitment Source & Applicant KPIs

### Scope

This folder contains Member 2's analysis of recruitment sources and applicants:

- Applications by recruitment source
- Recruitment source contribution percentages
- Applicant distribution by city
- Applicant experience analysis
- Application trends over time
- Average time between job posting and application

Totals by job title, employment type, work pattern, company and salary are covered by Member 1. Hiring stages, funnel conversion and time-to-hire are outside this member's scope.

### Project structure

```text
Task_3_KPI_Analysis/
└── member_2_recruitment_source_applicant_kpis/
    ├── member2_kpi_analysis.ipynb
    ├── Task_3_Member2_KPI_Report.docx
    ├── README.md
    └── outputs/
        ├── tables/
        └── figures/
```

### Input data

The notebook reads the following cleaned files from the repository's `Task_1_Cleaned_Datasets_and_Report/` folder:

- `applications_clean.csv` (one row per application; `source`, `applied_at`)
- `jobs_clean.csv` (`posted_on`)
- `applicants_clean.csv` (`city`, `years_experience`)

Applications are joined to jobs and applicants as many-to-one, so the join does not multiply application rows. Applicant names and emails are not used or exported.

### How to run

Run the notebook from either the repository root or this member folder.

1. Open `member2_kpi_analysis.ipynb` in VS Code or Jupyter.
2. Select the project's `.venv` Python interpreter/kernel.
3. If required, install the dependencies:

   ```bash
   pip install pandas numpy matplotlib jupyter
   ```

4. Run all notebook cells in order.

The notebook creates `outputs/tables/` and `outputs/figures/` if they do not exist, then saves every table and chart there.

### KPI definitions

| KPI | Calculation |
| --- | --- |
| Applications by source | Number of applications grouped by `source` |
| Source contribution (%) | Source applications ÷ total applications × 100 |
| Unique applicants by source | Distinct `applicant_id` per source |
| Applications per applicant (by source) | Source applications ÷ source unique applicants |
| Applicants by city | Distinct `applicant_id` grouped by the applicant's `city` |
| City share (%) | City unique applicants ÷ total unique applicants × 100 |
| Average / median experience | Mean / median of `years_experience` across unique applicants |
| Experience band share (%) | Applicants in band (0–2, 3–5, 6–10, 11–15, 16+ years) ÷ unique applicants × 100 |
| Monthly applications | Applications grouped by month of `applied_at` |
| Month-on-month change (%) | (Current month − previous month) ÷ previous month × 100 |
| Days from posting to application | Date of `applied_at` − `posted_on`, in days, per application |
| Average time to apply | Mean of days from posting to application (median also reported) |

### Main findings

- 392 applications came from 160 unique applicants through 4 recruitment sources.
- Job boards are the main source: 240 applications (61.2%). Company site 17.9%, referral 14.0% and recruiter 6.9%. Job boards and the company site together supply 79.1% of applications.
- Job-board applicants apply most often (1.88 applications per applicant); recruiter applicants least (1.08).
- New York has the most applicants (32, 20.0%), followed by Chicago (15, 9.4%). The top 3 cities hold 36.3% of applicants across 22 cities.
- Applicants average 8.6 years of experience (median 7). The largest band is 0–2 years (30.6%), followed by 16+ years (23.1%), so the pool is split between early-career and very experienced candidates.
- Referral applicants have the highest median experience (6 years); job-board applicants the lowest (5 years).
- Monthly applications rose from 84 in March to a peak of 114 in May 2025, then fell 36.8% to 72 in June.
- Candidates applied 17.3 days after posting on average (median 17, range 0–34). 42.4% applied within 14 days. Recruiter (16.5 days) and job-board (16.8 days) applicants apply soonest; company-site applicants latest (18.7 days).

### Outputs

| File | Content |
| --- | --- |
| `m2_01_headline_kpis.csv` | Headline KPI values for dashboard cards |
| `m2_02_applications_by_source.csv` | Applications, unique applicants and contribution % by source |
| `m2_03_monthly_applications_by_source.csv` / `_share_pct.csv` | Monthly source mix (counts and %) |
| `m2_04_applicants_by_city.csv` | Applicants and applications by city |
| `m2_05_source_mix_top5_cities_pct.csv` | Source mix in the top 5 cities |
| `m2_06_experience_summary.csv` | Experience statistics |
| `m2_07_applicants_by_experience_band.csv` | Applicants by experience band |
| `m2_08_experience_by_source.csv` / `_band_by_source_pct.csv` | Experience profile of each source |
| `m2_09_monthly_application_trend.csv` | Monthly applications and MoM change |
| `m2_10_weekly_application_trend.csv` | Weekly applications with 4-week rolling average |
| `m2_11` – `m2_13` | Days from posting to application (overall, by source, by window) |
| `m2_14_data_checks.csv` | Validation checks |
| `m2_15_key_findings.csv` | Key findings generated from the data |

### Notes and limitations

- The data covers about five months (5 February – 27 June 2025). February is a partial month.
- Applicant-level KPIs (city, experience) count each person once; application-level KPIs count every application.
- City is the applicant's home city, not the job location.
- Days to apply uses calendar dates (time of day ignored). No application is dated before its job posting.
- Days to apply measures how quickly people apply, not time-to-hire.
- The recruiter source (27 applications) and smaller cities have few records; interpret them with care.
- The analysis is descriptive and does not establish causal relationships.
