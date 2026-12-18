# IT Incident Management Performance & Data Quality Analysis

## Project Overview

This project analyzes historical IT incident management data to evaluate operational performance, incident resolution patterns, and data quality.

Using Python and Tableau, the project transforms event-level records into an incident-level dataset, develops operational KPIs, examines the relationship between incident reassignment and resolution time, and identifies opportunities for process improvement.

## Objectives

- Assess data quality and validate incident records.
- Develop KPIs for IT incident management performance.
- Analyze resolution time across incident priorities.
- Evaluate the relationship between incident reassignment and resolution time.
- Develop data-driven recommendations for incident management process improvement.

## Dataset

**Source:** UCI Machine Learning Repository

**Dataset:** Incident Management Process Enriched Event Log

**Authors:** Claudio Amaral, Marcelo Fantinato, and Sarajane Peres (2018).

**DOI:** https://doi.org/10.24432/C57S4H

**Dataset URL:** https://archive.ics.uci.edu/dataset/498/incident+management+process+enriched+event+log

The original dataset contains 141,712 event records representing 24,918 unique IT incidents and 36 attributes.

The data was anonymized by the original authors.

**License:** Creative Commons Attribution 4.0 International (CC BY 4.0).

## Tools & Technologies

- Python
- Pandas
- NumPy
- SciPy
- Tableau
- Microsoft Excel

## Methodology

### 1. Data Preparation
- Data profiling and quality assessment.
- Missing value identification.
- Timestamp conversion and validation.
- Event-level to incident-level aggregation.
- Consistency checks across incident attributes.

### 2. KPI Development

The project evaluates the following indicators:

- Total Incidents.
- Mean, Median, and P90 Resolution Time.
- Mean and Median Closure Time.
- Incident Reopen Rate.
- Incident Reassignment Rate.
- Priority Escalation Rate.
- Closure Delay.

### 3. Statistical Analysis

Mann–Whitney U tests were conducted to examine differences in resolution time between reassigned and non-reassigned incidents across priority levels.

### 4. Dashboard Development

An interactive Tableau dashboard was developed to monitor incident volume, resolution performance, reassignment patterns, and data quality indicators.

## Key Findings

- 141,712 event records represent 24,918 unique incidents.
- Median incident resolution time was 22.10 hours, compared with a mean of 178.17 hours.
- The incident reassignment rate was 45.63%.
- The incident reopen rate was 1.10%.
- 1,556 incidents had missing resolution timestamps.
- 9,114 incidents exhibited changes in the legacy `made_sla` indicator.
- The relationship between reassignment and resolution time varied across priority levels.

## Recommendations

- Monitor median and P90 resolution time alongside average resolution time.
- Review initial incident assignment and escalation procedures, particularly for Moderate and Low priority incidents.
- Investigate incidents with exceptionally long resolution durations.
- Validate incident closure procedures and timestamp consistency.
- Improve data quality controls before using operational indicators for management reporting.

## Repository Structure

```text
IT-Incident-Management-Analysis/
├── notebooks/
├── dashboard/
├── reports/
├── outputs/
├── README.md
├── requirements.txt
└── .gitignore
```

## Limitations

- The dataset is historical and anonymized.
- The available data does not include the organization's actual SLA policies or service calendars.
- The legacy `made_sla` indicator exhibited inconsistent values and was excluded from direct SLA compliance measurement.
- Missing resolution timestamps limited some analyses.
- Observational comparisons do not establish causal relationships between reassignment and resolution time.
- Proposed controls are analytical recommendations, not verified assessments of the data owner's actual IT controls.

## Author

Mathematics Undergraduate | Data Analytics | IT Governance Interest