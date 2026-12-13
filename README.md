# Hospital Emergency Room (ER) Analytics Dashboard

![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge)
![Power Pivot](https://img.shields.io/badge/Power%20Pivot-F2C811?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-6A5ACD?style=for-the-badge)
![Healthcare Analytics](https://img.shields.io/badge/Healthcare%20Analytics-0078D4?style=for-the-badge)
![Business Intelligence](https://img.shields.io/badge/Business%20Intelligence-008080?style=for-the-badge)

## Project Overview

This project presents an end-to-end healthcare analytics and interactive business intelligence dashboard designed to evaluate Hospital Emergency Room (ER) operations.

The dashboard transforms raw patient records into structured analytical insights, enabling the examination of patient volume, waiting times, patient satisfaction, admission status, demographic distributions, and departmental referrals.

Developed using Microsoft Excel, Power Query, Power Pivot, and Data Analysis Expressions (DAX), the project demonstrates how business intelligence techniques can support healthcare performance monitoring, operational efficiency, and evidence-based decision-making.

## Project Objectives

- Monitor emergency room patient volume.
- Analyze average patient waiting times.
- Evaluate patient satisfaction levels.
- Investigate delays in healthcare service delivery.
- Examine hospital admission patterns.
- Analyze patient demographics and age distributions.
- Identify frequently referred hospital departments.
- Develop dynamic healthcare performance indicators.
- Build an interactive executive dashboard with time-based filtering.

## Dashboard Preview

## Dashboard Preview

![Hospital ER Dashboard]
<img width="668" height="323" alt="Dashboard_1" src="https://github.com/user-attachments/assets/769d6543-ad91-47a5-bb8d-ffe44dbd1c49" />


The dashboard provides a consolidated view of emergency room
operations through interactive charts, key performance indicators,
dynamic slicers, and trend visualizations.

## Dataset Description

The project uses patient-level emergency room records available in `Raw_ER_Patient_Data.csv`.

The dataset supports analysis of patient demographics, healthcare service delivery, hospital admissions, and operational performance.

### Key Analytical Variables

| Variable | Description |
|---|---|
| Patient Identifier | Unique patient record identifier |
| Visit Date | Date of emergency room attendance |
| Patient Age | Age of the patient |
| Patient Gender | Patient demographic classification |
| Waiting Time | Time spent waiting before receiving care |
| Satisfaction Score | Recorded patient satisfaction rating |
| Admission Status | Whether the patient was admitted |
| Department Referral | Hospital department associated with the referral |

[View Raw ER Patient Dataset](Raw_ER_Patient_Data.csv)

## Tools and Technologies

| Technology | Application |
|---|---|
| Microsoft Excel | Data analysis and dashboard development |
| Power Query | Data extraction, transformation, and cleaning |
| Power Pivot | Relational data modelling |
| DAX | Dynamic calculations and KPI development |
| Pivot Tables | Data aggregation and analytical reporting |
| Pivot Charts | Interactive data visualization |
| Slicers | Dynamic month and year filtering |
| Sparklines | Compact trend visualization |
| Git and GitHub | Project documentation and version control |

## Project Methodology

The project follows a structured business intelligence and data analytics workflow.

### 1. Business Requirement Analysis

Identify the operational questions and performance indicators relevant to emergency room management, patient experience, and healthcare service delivery.

### 2. Data Understanding

Explore patient records, visit dates, demographic information, admission status, waiting times, and departmental referrals.

### 3. Data Extraction and Transformation

Power Query is used to prepare the raw dataset for analysis through:

- Data importing and integration.
- Data type standardization.
- Missing value handling.
- Data cleaning and transformation.
- Preparation of structured analytical tables.

### 4. Calendar Table Development

A dedicated calendar table enables time-based analysis and dynamic filtering across reporting years and months.

### 5. Data Modelling

Power Pivot is used to establish relationships between the patient dataset and supporting data tables.

The relational model supports consistent calculations and time-based reporting throughout the dashboard.

### 6. DAX Measure Development

Dynamic DAX measures are developed to calculate healthcare performance indicators, including patient volume, average waiting time, and patient satisfaction.

### 7. Data Visualization

Pivot Tables, Pivot Charts, and statistical visualizations are used to summarize emergency room activity and patient characteristics.

### 8. Dashboard Development

Individual visualizations and performance indicators are integrated into a consolidated executive dashboard with interactive filtering and customized formatting.

## Data Analytics Workflow

```mermaid
flowchart TD
    A[Raw ER Patient Data] --> B[Power Query]
    B --> C[Data Cleaning and Transformation]
    C --> D[Calendar Table]
    D --> E[Power Pivot Data Model]
    E --> F[DAX Measures and KPIs]
    F --> G[Pivot Tables and Charts]
    G --> H[Interactive Executive Dashboard]
    H --> I[Healthcare Operational Insights]
```

## Key Performance Indicators

The following results represent the reported dashboard selection and may change when different reporting periods are selected.

| KPI | Reported Result |
|---|---:|
| Total Patients | 519 |
| Average Waiting Time | 35.81 minutes |
| Average Patient Satisfaction | 5.15 / 10 |
| Patients Admitted | 266 |
| Patients Not Admitted | 253 |
| Admission Rate | 51% |
| Delayed Patient Attendance | 62% |
| On-Time Patient Attendance | 38% |

## Dashboard Components and Analytical Insights

### 1. Patient Volume Analysis

The dashboard tracks total emergency room patient volume using a dynamic KPI and area sparkline.

**Reported patient volume:** 519 patients.

This component supports the identification of changes in patient demand across selected reporting periods.

### 2. Patient Waiting Time Analysis

**Reported average waiting time:** 35.81 minutes.

Waiting time analysis provides insight into service delivery efficiency and supports further investigation of potential operational bottlenecks.

### 3. Patient Satisfaction Analysis

**Reported average satisfaction score:** 5.15 out of 10.

The satisfaction indicator provides a quantitative measure of reported patient experience and supports further investigation into service quality.

### 4. Patient Attendance Status

| Attendance Status | Percentage |
|---|---:|
| Delayed | 62% |
| On-Time | 38% |

A pie chart illustrates the distribution of delayed and on-time patient attendance.

The reported proportion of delayed attendance highlights an area for further investigation into patient flow, staffing, and operational capacity.

### 5. Hospital Admission Analysis

| Admission Status | Patients | Percentage |
|---|---:|---:|
| Admitted | 266 | 51% |
| Not Admitted | 253 | 49% |
| Total | 519 | 100% |

The admission analysis provides insight into the distribution of patients requiring hospital admission and those not admitted.

### 6. Patient Gender Distribution

| Gender | Percentage |
|---|---:|
| Female | 51% |
| Male | 49% |

A doughnut chart provides a visual overview of the patient demographic distribution within the selected reporting period.

### 7. Patient Age Group Analysis

Patient records are categorized into age groups ranging from 0–9 to 70–79 years.

The reported dashboard identifies the **60–69 age group**, containing 96 patients, as a group with substantial emergency room attendance.

This analysis supports demographic assessment and age-specific healthcare resource planning.

### 8. Departmental Referral Analysis

A horizontal bar chart compares patient referral volumes across hospital departments, including:

- General Practice
- Orthopedics
- Neurology
- Other referral departments

This component helps identify departmental service demand and supports further resource allocation analysis.

## Interactive Dashboard Features

| Feature | Functionality |
|---|---|
| Year Slicer | Filter patient records by reporting year |
| Month Slicer | Analyze selected monthly reporting periods |
| Dynamic KPI Cards | Display calculated operational metrics |
| Area Sparklines | Visualize changes in performance indicators |
| Pivot Charts | Present aggregated patient and operational statistics |
| Demographic Visualizations | Compare patient age and gender distributions |
| Referral Analysis | Examine departmental service demand |
| Admission Analysis | Compare admitted and non-admitted patients |

## Key Analytical Findings

- The reported dashboard selection contains 519 patient records.
- Average patient waiting time is approximately 35.81 minutes.
- The average reported patient satisfaction score is 5.15 out of 10.
- Approximately 62% of patient attendance is categorized as delayed.
- Hospital admissions account for approximately 51% of patients.
- Male and female patient representation is relatively balanced.
- The 60–69 age group represents a substantial portion of emergency room attendance.
- Departmental referral analysis provides insight into differences in healthcare service demand.

These findings describe the selected dashboard data and should not be generalized to other healthcare institutions without additional evidence.

## Business and Healthcare Recommendations

The dashboard can support further investigation and operational planning in the following areas:

| Area | Recommended Action |
|---|---|
| Waiting Times | Investigate service bottlenecks and patient processing times |
| Patient Experience | Examine factors associated with satisfaction scores |
| Resource Allocation | Evaluate staffing requirements during periods of higher patient demand |
| Admission Planning | Monitor admission volumes alongside hospital capacity |
| Departmental Demand | Assess resource requirements across referral departments |
| Demographic Analysis | Investigate age-specific patient service requirements |
| Performance Monitoring | Establish regular reporting of emergency room operational KPIs |

These recommendations represent potential analytical applications rather than clinically validated or implemented healthcare interventions.

## Repository Structure

## Repository Structure

```text
hospital-ER-dashboard/
├── README.md
├── Raw_ER_Patient_Data.csv
├── dashboard_worksheet.xlsx
└── hospital_er_dashboard.png
```

### File Description

| File | Description |
|---|---|
| `README.md` | Project documentation and analytical overview |
| `Raw_ER_Patient_Data.csv` | Raw emergency room patient dataset |
| `dashboard_worksheet.xlsx` | Excel data model, DAX calculations, and interactive dashboard |
| `hospital_er_dashboard.png` | Executive dashboard preview image |

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/sunbalsharif52/hospital-ER-dashboard.git
```

### 2. Navigate to the Project Directory

```bash
cd hospital-ER-dashboard
```

### 3. Open the Excel Dashboard

Open the following file using Microsoft Excel:

```text
dashboard_worksheet.xlsx
```

For full functionality, use a desktop version of Microsoft Excel that supports Power Query and Power Pivot.

### 4. Explore the Dashboard

- Select the desired reporting year.
- Select a month using the available slicers.
- Observe changes in the performance indicators.
- Explore patient demographics and admission statistics.
- Compare waiting times and departmental referrals.

### 5. Refresh the Data

If the workbook requires an updated data connection, ensure the source CSV file is available and update the Power Query source path as necessary.

Use Excel's Refresh All functionality to refresh the connected data and analytical outputs.

## Practical Applications

The project demonstrates analytical techniques relevant to:

- Healthcare Analytics
- Hospital Operations Management
- Business Intelligence
- Healthcare Economics
- Patient Experience Analysis
- Operational Performance Monitoring
- Healthcare Resource Planning
- Executive Reporting
- Data-Driven Decision-Making

## Project Limitations

- The analysis is descriptive and does not establish causal relationships.
- Results depend on the quality and completeness of the underlying dataset.
- Reported performance indicators vary with the selected reporting period.
- Average waiting time may conceal differences between individual patients.
- Patient satisfaction scores may be influenced by multiple unobserved factors.
- The dashboard does not independently establish clinical performance or healthcare outcomes.
- The project is intended for educational and analytical purposes rather than direct clinical decision-making.

## Future Enhancements

- Develop an interactive Power BI version of the dashboard.
- Integrate SQL-based healthcare data management.
- Introduce automated data refresh and reporting.
- Analyze patient demand by day of the week and hour of attendance.
- Develop additional healthcare operational KPIs.
- Investigate relationships between waiting times and patient satisfaction.
- Implement predictive analytics for emergency room patient demand.
- Incorporate hospital capacity and staffing information.
- Develop healthcare cost and resource utilization analysis.
- Apply statistical modelling to investigate operational performance.

## Skills Demonstrated

- Advanced Microsoft Excel
- Power Query
- Power Pivot
- Data Analysis Expressions (DAX)
- Data Cleaning and Transformation
- Extract, Transform, Load (ETL)
- Relational Data Modelling
- KPI Development
- Pivot Tables and Pivot Charts
- Interactive Dashboard Development
- Healthcare Analytics
- Business Intelligence
- Operational Performance Analysis
- Data Visualization
- Data Storytelling
- Executive Reporting

## Author

**Sunbal Sharif**

Economics | Data Analytics | Business Intelligence | Machine Learning

Focused on applying economic reasoning, statistical methods, and business intelligence technologies to real-world healthcare, socioeconomic, and business challenges.

**GitHub:** [sunbalsharif52](https://github.com/sunbalsharif52)

---

*Transforming healthcare data into meaningful operational insights through business intelligence, advanced Excel, and analytical thinking.*
