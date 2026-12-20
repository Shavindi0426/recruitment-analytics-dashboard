# Task 3 – Recruitment KPI Analysis

## Member 1: Recruitment Activity & Job Market KPIs

### Scope

This folder contains Member 1's analysis of recruitment activity and job-market KPIs:

- Total applications and unique applicants
- Applications by job title
- Applications by employment type and work pattern
- Job postings by company and company size
- Advertised salary statistics
- Recruitment activity trends by month, week and weekday

Recruitment sources, hiring stages, funnel conversion and time-to-hire are outside this member's assigned scope and are handled by the other Task 3 members.

### Project structure

```text
Task_3_KPI_Analysis/
└── member_1_recruitment_activity_kpis/
    ├── member1_kpi_analysis.ipynb
    ├── Task_3_Member1_KPI_Report.docx
    ├── README.md
    └── outputs/
        ├── tables/
        └── figures/
```

### Input data

The notebook reads the following cleaned files from the repository's `Task_1_Cleaned_Datasets_and_Report/` folder:

- `applications_clean.csv`
- `jobs_clean.csv`
- `companies_clean.csv`
- `applicants_clean.csv`

The application-level analysis uses one row per application. Applications are joined to job and company information using their keys. The join is validated as many-to-one so that application records are not multiplied by the join.

### How to run

Run the notebook from either the repository root or this member folder.

1. Open `member1_kpi_analysis.ipynb` in VS Code or Jupyter.
2. Select the project's `.venv` Python interpreter/kernel.
3. If required, install the dependencies:

   ```bash
   pip install pandas numpy matplotlib jupyter
   ```

4. Run all notebook cells in order.

The notebook creates the `outputs/tables/` and `outputs/figures/` folders if they do not already exist, then saves the analysis outputs there.

### KPI definitions

| KPI                                | Calculation                                                                                                                                                                                                         |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Total applications                 | Number of application records                                                                                                                                                                                       |
| Unique applicants                  | Distinct applicant IDs in the application table                                                                                                                                                                     |
| Applications per applicant         | Total applications divided by unique applicants                                                                                                                                                                     |
| Applications per job posting       | Total applications divided by total job postings                                                                                                                                                                    |
| Application/posting share          | Category count divided by the relevant total, multiplied by 100                                                                                                                                                     |
| Salary midpoint                    | (Salary minimum + salary maximum) / 2 for each posting                                                                                                                                                              |
| Average advertised minimum/maximum | Mean of `salary_min` / `salary_max` across postings                                                                                                                                                                 |
| Monthly activity                   | Counts grouped by application month or posting month                                                                                                                                                                |
| Month-on-month change              | (Current month count − previous month count) / previous month count × 100                                                                                                                                           |
| Weekly activity                    | Application counts by Monday-starting calendar week, with a 4-week rolling average (available weeks for the first three weeks, then the current and previous three calendar weeks; zero-application weeks included) |
| Weekday activity                   | Application counts by day of the week                                                                                                                                                                               |

### Main findings

- There were 392 application records from 160 unique applicants, giving 2.45 applications per applicant.
- The dataset contains 70 job postings from 20 companies. The average was 5.60 applications per posting.
- Full-time roles accounted for 67.6% of applications. Hybrid, remote and onsite roles accounted for 39.8%, 33.2% and 27.0%, respectively.
- Companies with 201–1000 employees accounted for 44.3% of postings and had 4.65 applications per posting.
- The average advertised minimum salary was 68,647 and the average advertised maximum was 97,672. The data does not specify currency or pay period.
- Monthly applications peaked at 114 in May 2025 and decreased to 72 in June. No postings had a posting date in June; this may be relevant to the decrease, but the data does not establish causation.

### Notes and limitations

- The dataset covers approximately five months and contains 70 job postings. Results for small groups should be interpreted cautiously.
- Only one company in the 1–10 employee size band posted jobs.
- Several job titles have only two to four postings.
- Eighteen repeated job–applicant application records were retained as present in the cleaned data. Application counts represent records; unique applicants represent distinct applicant IDs.
- Salary values have no stated currency or pay period. Salary statistics are calculated per posting, not weighted by applications.
- February is a partial month because the first application date is 5 February 2025.
- The analysis is descriptive and does not establish causal relationships.
- Applicant contact details are not included in the analysis outputs.
