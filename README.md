# NYPD Crime Complaints Dashboard

## Project Overview

This interactive dashboard explores historical NYPD crime complaints across New York City. It allows users to analyze complaint volume, crime severity, offense types, and geographic differences across boroughs.
## Live Interactive Dashboard

[Access the NYPD Crime Complaints Dashboard](https://nhu28.github.io/nypd-crime-analytics-dashboard/)

## Data Source

The dashboard uses historical NYPD Complaint Data from NYC Open Data, accessed through a Parquet file hosted on Hugging Face.

The dataset used in this dashboard contains 1,260,000 complaint records.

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

- The analyzed dataset contains 1,260,000 complaints, including 376,879 felony complaints and 741,614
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

