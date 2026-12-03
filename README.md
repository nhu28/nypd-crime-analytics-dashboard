# NYPD Crime Complaints Dashboard

## Project Overview

This interactive dashboard explores historical NYPD crime complaints across New York City. It allows users to analyze complaint volume, crime severity, offense types, and geographic differences across boroughs.
## Live Interactive Dashboard

[Access the NYPD Crime Complaints Dashboard](https://nhu28.github.io/nypd-crime-analytics-dashboard/)

## Data Source

The dashboard uses historical NYPD Complaint Data from NYC Open Data, accessed through a Parquet file hosted on Hugging Face.

The dataset used in this dashboard contains 1,260,000 complaint records. Each row represents one crime complaint recorded by the New York City Police Department (NYPD).

- **Original Data Source:** NYC Open Data
- **Data Format:** Parquet
- **Data Hosting:** Hugging Face
- **Query Engine:** DuckDB-WASM
- **Dataset:** [Hugging Face Dataset](https://huggingface.co/datasets/ehong/nypd_complaint_data_historic_ds)
- **Direct Data File:** [Parquet File](https://huggingface.co/datasets/ehong/nypd_complaint_data_historic_ds/resolve/refs%2Fconvert%2Fparquet/default/train/0000.parquet)


## Data Access Strategy: Option B

I chose Option B because my Parquet dataset is already hosted on Hugging Face.

This approach allows the dashboard to query the data directly through DuckDB-WASM without storing a large dataset in the GitHub repository.

## Dashboard Features

### Key Performance Indicators

- Total Complaints
- Felony Complaints
- Misdemeanor Complaints
- Felony Rate

### Visualizations

- Complaints by Borough
- Crime Severity Distribution
- Top 10 Reported Offenses
- Felony Rate by Borough

### Interactive Filters

- **Borough:** Select a specific borough.
- **Crime Severity:** Select multiple legal classifications, including felony, misdemeanor, and violation.
- **Complaint Date:** Filter complaints using a selected date range.
- **Offense:** Search for specific offense types with dynamic suggestions based on the selected borough.

All KPIs and visualizations respond to the selected filters.

## Key Findings

- The analyzed dataset contains 1,260,000 complaints, including 376,879 felony complaints and 741,614 misdemeanor complaints.
- Felony complaints account for 29.91% of all reported complaints in the dataset.
- Brooklyn has the highest number of reported complaints, followed by the Bronx and Manhattan.
- Less serious complaints are more common than serious complaints.
- Petit larceny is the most frequently reported offense.
- Queens has the highest proportion of felony complaints among the five NYC boroughs.


## Dashboard Screenshots

### 1. Dashboard Overview
![Dashboard Overview](screenshots/01_overall_dashboard.png)

### 2. Crime Severity Filter
![Crime Severity Filter](screenshots/02_crime_severity_filter.png)

### 3. Brooklyn Multi-Select Filter

![Brooklyn Multi-Select Filter](screenshots/03_brooklyn_multiselect.png)

This screenshot demonstrates the dashboard's ability
to combine borough filtering with multiple crime
severity selections. All KPIs and visualizations
dynamically update based on the selected filters.

## Filter Purpose

- **Borough:** Which boroughs have the highest number of reported crime complaints?

- **Crime Severity:** How does the distribution of complaints differ across legal severity classifications?

- **Complaint Date:** How do reported crime complaints vary across different time periods?

- **Offense:** What are the most frequently reported offenses within the selected borough?

The filters can be combined to explore more specific analytical questions.
## Analytical Questions

1. Which boroughs have the highest number of reported crime complaints?
2. How are crime complaints distributed across severity categories?
3. What are the most frequently reported offenses?
4. Which boroughs have the highest felony rates?

## AI-Assisted Development and Validation

I used AI to assist with Malloy code development, dashboard creation, and documentation.

### Issue Identified

The AI-generated source description of `complaints_views` contained 345 characters, exceeding the recommended length of 300 characters.

### How I Detected the Issue

I ran `malloyyo lint` to validate the semantic model and dashboard code. The tool reported a documentation warning regarding the source description.

### Manual Validation

I manually tested the dashboard using borough selection, multiple crime severity selections, custom date ranges, and offense filters.

I also verified that the KPI cards and visualizations updated in response to the selected filters.

### Lesson Learned

AI-generated output should be reviewed and validated rather than accepted without verification. Automated validation and manual testing are important for ensuring dashboard reliability.
