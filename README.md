# 🏥 Hospital Emergency Room (ER) Dashboard

An end-to-end data analytics and interactive dashboard project designed to analyze Hospital Emergency Room (ER) operations, patient trends, wait times, and satisfaction scores using Excel, Power Query, and Power Pivot (DAX).

---

## 📸 Dashboard Overview

<p align="center">
  <img src="dashboard_screenshot.png" alt="Hospital ER Dashboard" width="100%">
</p>

---

## 📑 Project Workflow & Methodology

This project follows a structured end-to-end data analysis pipeline:

1. **Business Requirement Gathering:** Defined core operational metrics and key performance indicators (KPIs).
2. **Understanding of Data:** Explored raw ER patient logs, demographic data, visit dates, and department referral records.
3. **Data Connection & Cleaning (Power Query):**
   * Imported data into Excel via **Power Query**.
   * Performed data quality checks, handled missing values, and cleaned text/date formats.
4. **Calendar Table Creation (Power Query):**
   * Built a custom Calendar Table to support dynamic date-based analysis (Year, Month, Day).
5. **Data Modeling & DAX Measures (Power Pivot):**
   * Designed a relational data model in **Power Pivot**.
   * Created calculated columns and dynamic **DAX measures** for KPIs and aggregations.
6. **Pivot Tables & Layout Design:** Structured summary tables and planned an executive-level UI layout.
7. **Charts Development & Formatting:** Created customized visualizations matching ER operational objectives.
8. **Dashboard Development:** Combined slicers, KPI cards, sparklines, and charts into a single interactive view.
9. **Insights Generation:** Analyzed operational bottlenecks, wait times, and department loads.

---

## 📊 Key Performance Indicators (KPIs)

* **Number of Patients:**
  * Tracks total daily ER patient volume.
  * Uses an **Area Sparkline** to identify peak days, busy hours, and seasonal trends.
* **Average Wait Time:**
  * Measures the average time patients wait before seeing a medical professional.
  * Includes an **Area Sparkline** to monitor daily variations and flag excessive wait times.
* **Patient Satisfaction Score:**
  * Calculates average daily satisfaction ratings (scale out of 10) to assess service quality.
  * Uses an **Area Sparkline** to spot drops in satisfaction linked to operational spikes.

---

## 📈 Visualizations & Key Charts

* **Patient Admission Status:** Horizontal bar chart comparing admitted vs. non-admitted patients.
* **Patient Age Distribution:** Column chart categorizing patient volume across age brackets (`0-9` to `70-79`).
* **Timeliness (Patient Attend Status):** Pie chart measuring service timeliness (Percentage of patients seen within 30 minutes vs. delayed).
* **Gender Wise Analysis:** Doughnut chart highlighting patient distribution by gender (Male vs. Female).
* **Department Referrals:** Ranked horizontal bar chart displaying top departments where ER patients are referred (e.g., General Practice, Orthopedics, Physiotherapy).
* **Dynamic Slicers:** Interactive timeline filters for **Year (2023, 2024)** and **Month (Jan - Dec)**.

---

## 🛠️ Tools & Technologies

* **Tool:** Microsoft Excel
* **Data ETL:** Power Query
* **Data Modeling & DAX:** Power Pivot
* **Data Visualization:** Custom Formatting, Sparklines, Interactive Slicers, KPI Cards

---

## 💡 Key Business Insights

* **Wait Time Correlations:** Spikes in wait times directly correlate with lower patient satisfaction scores.
* **Peak Age Groups:** Senior age brackets (50-69 years) represent a major portion of ER visits.
* **Departmental Load:** General Practice and Orthopedics receive the highest volume of ER referrals.

---

## 🚀 How to Run the Project

1. Download or clone this repository.
2. Open `Hospital_ER_Dashboard.xlsx` in **Microsoft Excel 2016** or newer (with Power Pivot enabled).
3. Use the Slicers on the left and top panels to dynamically filter the metrics by Month and Year.
