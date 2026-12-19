# Member 2 – Recruitment Trends and Distribution Analysis

## 1. Overview

This folder contains the Exploratory Data Analysis (EDA) work completed by Member 2 for the Recruitment Analytics Dashboard group project.

The analysis focuses on identifying recruitment trends, monthly activity patterns, application source distributions, and job characteristics using the cleaned datasets prepared during Task 1.

The analysis was implemented using Python in Jupyter Notebook, with Pandas, Matplotlib, and Seaborn.

## 2. Objectives

The main objectives of this analysis are:

- Examine weekly and monthly application trends.
- Compare monthly job postings and application volumes.
- Analyse monthly recruitment stage activity.
- Identify the distribution of applications across recruitment sources.
- Examine job posting distributions by employment type.
- Analyse the distribution of job postings across different work patterns.
- Generate visualizations and summary tables to support recruitment insights and dashboard development.

## 3. Datasets Used

The cleaned datasets from Task 1 were used.

| Dataset | Records | Purpose |
|---|---:|---|
| applications_analysis_master.csv | 392 | Application trends and recruitment source analysis |
| applications_clean.csv | 392 | Application records |
| application_stages_clean.csv | 493 | Recruitment stage activity analysis |
| jobs_clean.csv | 70 | Job posting, employment type and work pattern analysis |
| applicants_clean.csv | 200 | Available applicant dataset |
| companies_clean.csv | 25 | Available company dataset |

The analysis primarily uses the application master dataset, job postings dataset, and recruitment stage dataset.

## 4. Analysis Performed

### 4.1 Date Parsing and Validation

Converted relevant date columns into datetime format and examined date completeness and coverage.

- Application dates: `applied_at`
- Job posting dates: `posted_on`
- Recruitment stage dates: `entered_at`

A date parsing audit was generated to verify valid, missing, and invalid date values.

### 4.2 Weekly Application Trends

Aggregated application records by week to examine changes in application activity over time.

**Key finding:** The busiest application week was 19–25 May 2025, with 34 applications.

### 4.3 Monthly Application Trends

Aggregated application records by month to identify changes in monthly application volumes.

**Key finding:** May 2025 recorded the highest monthly application volume, with 114 applications.

### 4.4 Monthly Job Postings vs Applications

Compared monthly job posting counts with monthly application counts.

The analysis uses the jobs dataset for job posting counts and the application dataset for application counts.

**Key findings:**
- May 2025 recorded the highest number of job postings, with 22.
- May also recorded the highest number of applications, with 114.
- No new job posting records were available for June 2025.

Monthly counts do not establish that applications received in a particular month were submitted for jobs posted during that same month.

### 4.5 Monthly Recruitment Stage Activity

Grouped recruitment stage events by month using the `entered_at` date.

The analysis covered five recruitment stages:

- Screened
- Interview 1
- Interview 2
- Offer
- Hired

**Key findings:**
- Screening activity peaked in May 2025, with 53 events.
- First interviews peaked in May 2025, with 36 events.
- Second interviews reached 25 events in both March and June.
- Offers peaked in June 2025, with 24 events.
- Hiring peaked in June 2025, with 14 events.

The dataset contains 493 stage events across 185 unique applications. Stage-event totals must not be interpreted as unique candidates or candidate-level conversion rates.

### 4.6 Application Source Distribution

Examined the number and percentage of applications received through each recruitment source.

| Recruitment Source | Applications | Percentage |
|---|---:|---:|
| Job Board | 240 | 61.22% |
| Company Site | 70 | 17.86% |
| Referral | 55 | 14.03% |
| Recruiter | 27 | 6.89% |

**Key finding:** Job boards were the largest application source, accounting for 61.22% of applications.

### 4.7 Job Employment Type Distribution

Examined the distribution of job postings across employment types.

| Employment Type | Job Postings | Percentage |
|---|---:|---:|
| Full-time | 47 | 67.14% |
| Contract | 12 | 17.14% |
| Part-time | 11 | 15.71% |

**Key finding:** Full-time positions represented the largest category, accounting for 67.14% of job postings.

### 4.8 Job Work Pattern Distribution

Examined the distribution of job postings across different working arrangements.

| Work Pattern | Job Postings | Percentage |
|---|---:|---:|
| Hybrid | 28 | 40.00% |
| Remote | 23 | 32.86% |
| On-site | 19 | 27.14% |

**Key finding:** Hybrid working was the most common arrangement, representing 40% of job postings.

## 5. Tools and Libraries

The analysis was performed using:

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 6. Project Structure

```text
member_2_trends_distributions/
│
├── README.md
├── member2_trends_distributions.ipynb
│
└── outputs/
    │
    ├── figures/
    │   ├── member2_weekly_application_trend.png
    │   ├── member2_monthly_application_trend.png
    │   ├── member2_monthly_postings_vs_applications.png
    │   ├── member2_monthly_stage_activity.png
    │   ├── member2_application_source_distribution.png
    │   ├── member2_employment_type_distribution.png
    │   └── member2_work_pattern_distribution.png
    │
    └── tables/
        ├── member2_date_parsing_audit.csv
        ├── member2_weekly_applications.csv
        ├── member2_monthly_applications.csv
        ├── member2_monthly_postings_vs_applications.csv
        ├── member2_monthly_stage_activity.csv
        ├── member2_stage_peak_months.csv
        ├── member2_application_source_distribution.csv
        ├── member2_employment_type_distribution.csv
        └── member2_work_pattern_distribution.csv
```

## 7. How to Run

1. Clone or download the project repository.
2. Open the project folder in Visual Studio Code.
3. Activate the project's Python virtual environment.
4. Ensure the required Python libraries are installed.
5. Open `member2_trends_distributions.ipynb`.
6. Select the appropriate Python kernel.
7. Run the notebook cells sequentially.

The notebook reads the cleaned datasets from the Task 1 dataset folder in the project repository.

Generated figures and summary tables are saved in the `outputs/figures/` and `outputs/tables/` directories.

## 8. Overall Conclusion

The analysis identified important recruitment patterns across application activity, job postings, recruitment stages, application sources, and job characteristics.

May 2025 recorded the highest monthly application volume, while job boards dominated application sources. Full-time positions were the most common employment type, and hybrid working was the most common work arrangement.

The findings provide a foundation for recruitment KPI analysis and the development of the Power BI recruitment analytics dashboard.

## 9. Limitations

- The datasets cover a limited observation period during 2025.
- Some calendar months are incomplete in the available application records.
- Monthly job posting and application counts do not establish a direct relationship between individual vacancies and applications.
- Recruitment stage counts represent events rather than unique candidates.
- Application source distributions measure application volume, not recruitment effectiveness or candidate quality.
- Findings describe the provided datasets and should not automatically be generalized beyond the available records.

---

**Contribution:** Member 2 – Recruitment Trends and Distribution Analysis
**Project:** Recruitment Analytics Dashboard
**Task:** Task 2 – Exploratory Data Analysis