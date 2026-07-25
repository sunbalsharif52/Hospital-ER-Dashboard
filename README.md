# 🏥 Hospital Emergency Room (ER) Dashboard

An end-to-end data analytics and dynamic dashboard project designed to analyze Hospital Emergency Room (ER) operations, patient trends, wait times, and admission statistics using Excel, Power Query, and Power Pivot.

---

## 📸 Dashboard Overview

![Hospital ER Dashboard]<img width="668" height="323" alt="Dashboard_1" src="https://github.com/user-attachments/assets/1b0c94c7-7457-4881-a32b-6432cf9ddf02" />


---

## 📑 Project Workflow & Methodology

1. **Business Requirement Gathering:** Defined core operational metrics and key performance indicators (KPIs).
2. **Understanding of Data:** Explored raw ER patient logs, demographic data, visit dates, and department referral records.
3. **Data Connection & Cleaning (Power Query):** Imported raw patient logs, resolved data type inconsistencies, and handled null values.
4. **Calendar Table Creation:** Built a dedicated Calendar Table to enable dynamic filtering by Year and Month.
5. **Data Modeling & DAX Measures (Power Pivot):** Designed relationships between raw data and dimensions, writing dynamic DAX measures for core KPIs.
6. **Pivot Tables & Visualizations:** Built summary tables and mapped them to interactive Excel charts.
7. **Dashboard Assembly & UI:** Structured executive layout using interactive Slicers (Year/Month), custom formatting, and Area Sparklines.

---

## 📊 Key Performance Indicators (KPIs)

* **Total Patients (519):** Tracks overall patient volume using an **Area Sparkline** to identify peak influx periods.
* **Average Wait Time (35.81 mins):** Measures patient wait times prior to clinical evaluation.
* **Patient Satisfaction Score (5.15):** Tracks average patient satisfaction scores (scale out of 10).

---

## 📈 Key Dashboard Insights & Visualizations

* **Patient Attend Status:** Pie chart breaking down **Delay (62%)** vs. **On-time (38%)** care delivery.
* **Gender Wise Analysis:** Doughnut chart displaying demographic spread (**51% Female**, **49% Male**).
* **Admission Status:** Dynamic breakdown of **Admitted (266 / 51%)** vs. **Not Admitted (253 / 49%)** patients.
* **Age Group Distribution:** Column chart categorizing patient volume across age brackets (`0-9` through `70-79`), highlighting high volume in the `60-69` group (96 patients).
* **Departmental Referrals:** Horizontal bar chart identifying top referral departments (e.g., General Practice, Orthopedics, Neurology).

---

## 🛠️ Tools & Technologies Used

* **Core Tool:** Microsoft Excel
* **Data ETL:** Power Query
* **Data Modeling:** Power Pivot & DAX
* **Visualizations:** Pivot Charts, Slicers, Sparklines, Custom Formatting

---

## 🚀 How to Use / View

1. Download or clone this repository.
2. Open `Hospital_ER_Dashboard.xlsx` in **Microsoft Excel**.
3. Use the timeline slicers on the left (Months) and top (Years) to dynamically filter metrics across the entire dashboard.
