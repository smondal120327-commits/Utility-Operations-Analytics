# Utility Operations Analytics | Power BI

## Project Overview

An end-to-end Business Intelligence project designed to analyse electricity and gas utility operations using Microsoft Power BI, Power Query, DAX.

The project provides an integrated analytical view of customer management, connection lifecycle, billing, payments, complaint resolution, employee workload and meter reading operations.

## Business Objectives

- Monitor utility operational and financial performance.
- Analyse billing, payment collection and overdue accounts.
- Evaluate customer digital service adoption.
- Analyse complaint allocation and departmental workload.
- Monitor connection lifecycle and meter reading quality.
- Support data-driven operational decision-making.

## Tools and Technologies

| Technology | Application |
|---|---|
| Microsoft Power BI Desktop | Interactive dashboard development |
| Power Query | Data cleaning and transformation |
| DAX | KPI development and analytical calculations |
| Microsoft Excel and CSV | Source data management |
| GitHub | Project documentation and portfolio publication |

## Dataset Overview

| Entity | Record Count |
|---|---:|
| Customers | 7,000 |
| Connections | 9,500 |
| Registered Meters | 11,884 |
| Meter Readings | 83,431 |
| Billing Records | 83,431 |
| Payment Transactions | 75,163 |
| Complaints | 8,000 |
| Assigned Employees | 250 |
| Tariff Plans | 36 |

## Project Architecture

Source Data → Power Query → Data Transformation → Python Employee Allocation → Dimensional Data Model → DAX Measures → Interactive Power BI Dashboards

## Dashboard Pages

### 1. Executive Overview

Provides a consolidated view of customer connections, billing performance, payment collection, complaint volumes and digital service adoption.

### 2. Complaint Analysis

Analyses complaint categories, departmental assignments, allocation status and fallback assignments.

### 3. Employee Performance

Evaluates employee assignment volumes, departmental workload, average workload and workload distribution.

### 4. Billing & Payment Analysis

Analyses billed amounts, eligible payment receipts, net billing balance, collection rates, overdue bills and tariff-level financial performance.

### 5. Customer & Connection Analysis

Monitors connection status, connection types, customer segmentation, E-Bill adoption and Direct Debit adoption.

### 6. Meter & Supply Analysis

Analyses registered meter inventory, electricity and gas distribution, actual and estimated readings, and quarterly meter reading trends.

## Key Business Insights

## Dashboard Previews

### 1. Executive Overview
![Executive Overview](Utility-Operations-PowerBI-Analytics/screenshots/01_Executive_Overview.png)

### 2. Complaint Analysis
![Complaint Analysis](Utility-Operations-PowerBI-Analytics/screenshot/02_Complaint_Analysis.png)

### 3. Employee Performance
![Employee Performance](Utility-Operations-PowerBI-Analytics/screenshot/03_Employee_Performance.png)

### 4. Billing & Payment Analysis
![Billing and Payment Analysis](Utility-Operations-PowerBI-Analytics/screenshot/04_Billing_Payment_Analysis.png)

### 5. Customer & Connection Analysis
![Customer and Connection Analysis](Utility-Operations-PowerBI-Analytics/screenshot/05_Customer_Connection_Analysis.png)

### 6. Meter & Supply Analysis
![Meter and Supply Analysis](Utility-Operations-PowerBI-Analytics/screenshot/06_Meter_Supply_Analysis.png)


- Total billed amount: ₹60,473,825.66.
- Eligible payments received: ₹51,208,737.20.
- Overall collection rate: 84.68%.
- Net billing balance: ₹9,265,088.46.
- Total overdue bills: 15,038.
- Active connections: 7,500.
- Digital service adoption: 95.39%.
- E-Bill adoption: 90.34%.
- Direct Debit adoption: 49.93%.
- All 8,000 complaints allocated across 250 employees.
- Average assigned workload: 32 complaints per employee.
- Actual meter reading rate: 79.84%.
- Estimated meter reading rate: 20.16%.

## Technical Implementation

- Multi-fact dimensional data modelling.
- Active and inactive relationship management.
- Dedicated date dimension.
- DAX measures using CALCULATE, DIVIDE, DISTINCTCOUNT, COALESCE, TREATAS and filter context management.
- Python-based complaint allocation using departmental mapping.
- Virtual relationships for tariff-level payment analysis.
- Interactive slicers and synchronized report filters.
- Cross-visual interactions and report page navigation.
- Financial reconciliation and KPI validation.
- Conditional handling of blank and zero values.

## Data Validation

The project includes validation of primary identifiers, duplicate records, missing values, relationship integrity, employee allocation, financial totals and dashboard filter behaviour.

All six dashboard pages underwent individual validation and final integration testing.

## Business Metric Definitions

- Collection Rate: Eligible payment receipts divided by billed amount within the selected reporting period.
- Net Billing Balance: Billed amount minus eligible payment receipts within the selected reporting period. This is not a bill-level outstanding debt calculation.
- Digital Adoption: Customers enrolled in E-Bill, Direct Debit or both.
- Employee Workload: Number of complaints assigned to an employee, rather than a direct measure of productivity.
- Meter Reading Quality: Distribution of actual and estimated meter readings.

## Data Privacy

This project is intended for educational and professional portfolio demonstration. Source data and Power BI files will be shared only after confirming that they contain no confidential or personally identifiable information and are eligible for public distribution.

## Conclusion

This project demonstrates practical capabilities in data preparation, data modelling, DAX development, Python automation, business analysis, interactive dashboard design and end-to-end Power BI solution development.

## Author

**Soumen Mondal**

Aspiring Power BI Developer | Data Analyst

Skills: Power BI | DAX | Power Query | SQL | Python | Excel

10+ years of SAP CRM end-user experience with utility domain knowledge.