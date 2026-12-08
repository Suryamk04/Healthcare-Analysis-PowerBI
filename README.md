# Healthcare Analysis Dashboard

An interactive healthcare analytics dashboard built in Power BI, analyzing hospital admissions, patient demographics, medical conditions, and billing across multiple hospitals.

## Overview

This project turns patient admission records into a interactive dashboard, surfacing patterns in patient demographics, medical conditions, admission trends, and hospital-level performance.

## Key Metrics (KPIs)

- **Admitted Patients:** 55,500
- **Rooms / Bedspace:** 400
- **Average Bill Amount:** $25,539
- **Doctors:** 40,341
- **Average Length of Stay:** 16 days
- **Average Patient Age:** 52

## Dashboard Components

1. **Admitted Patients by Age Group and Gender** – Bar chart of patient counts across age brackets (13–89), split by Female/Male
2. **Admitted Patients by Medical Condition and Gender** – Bar chart comparing Obesity, Hypertension, Diabetes, Cancer, Asthma, and Arthritis cases by gender
3. **Gender Distribution of Admitted Patients** – Donut chart showing overall Female (55.56%) vs Male (44.44%) split
4. **Admissions Trend Over Time** – Line chart tracking Elective, Emergency, and Urgent admission types by month (January–December)
5. **Hospital Breakdown Table** – Admission counts by hospital (UCSF Medical Center, UCLA Medical Center, Northwestern Memorial, NewYork-Presbyterian, Mayo Clinic, Massachusetts General, Johns Hopkins, Houston Methodist, Cleveland Clinic, Cedars-Sinai) across each medical condition, with totals
6. **Medical Condition Totals** – Supporting bar chart of condition counts by hospital selection

## Interactive Filters

- **Year**
- **Month**
- **Medical Condition**
- **Hospital**
- Metric toggle: Admitted Patients / Avg. Length of Stay / Avg. Billing Amount

## Data

The underlying dataset includes the following fields:

| Column | Description |
|---|---|
| Patient ID | Unique patient identifier |
| Age / Age (groups) | Patient age and bucketed age group |
| Gender | Patient gender |
| Blood Type | Patient blood type |
| Medical Condition | Diagnosed condition (Obesity, Hypertension, Diabetes, Cancer, Asthma, Arthritis) |
| Date of Admission / Discharge Date | Admission and discharge dates |
| Doctor | Attending doctor |
| Hospital | Hospital name |
| Hospital Latitude / Longitude | Hospital location coordinates |
| Insurance Provider | Patient's insurance provider |
| Billing Amount | Total billed amount |
| Room Number | Assigned room |
| Admission Type | Elective, Emergency, or Urgent |
| Medication | Prescribed medication |
| Test Results | Lab/test outcome |
| Length of Stay | Duration of hospital stay |

## Workbook Structure

- **Page 1** – Main dashboard (KPIs, demographics, condition breakdown, trends, hospital table)
- **Data Dictionary** – Field definitions and metadata
- **KPI** – Supporting KPI calculations

## Tools Used

- Microsoft Power BI (Power Query, DAX measures, interactive visuals and filters)

## How to Use

1. Open the `.pbix` file in Power BI Desktop.
2. Use the **Year**, **Month**, **Medical Condition**, and **Hospital** slicers to filter the data.
3. Click a hospital row in the table to drill through to detailed condition-level data.
