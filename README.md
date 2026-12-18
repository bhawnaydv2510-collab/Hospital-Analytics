# Hospital & Healthcare Analytics | Power BI

## Project Overview
A Power BI report analyzing patient admissions, department activity, length of stay, and resource utilization with synthetic or anonymized data.

## Business Problem
Hospital operations teams need descriptive reporting to understand patient volumes, workload patterns, and resource use.

## Objectives
- Track patient visits and admissions.
- Compare activity by department and period.
- Examine average length of stay.
- Review bed occupancy where reliable capacity data exists.
- Explore readmission patterns using a documented definition.

## Suggested Data Tables
Admissions, Departments, Doctors, Beds, Calendar, and optionally Visits. Use synthetic or de-identified data and document table grain.

## Tools
Power BI Desktop, Power Query, DAX, data modeling, drill-through, tooltips.

## Report Pages
1. Hospital Overview
2. Admissions & Visit Trends
3. Department Analysis
4. Resource Utilization

## Suggested KPIs
- Total Admissions
- Total Visits
- Average Length of Stay
- Bed Occupancy Rate (with defined numerator and denominator)
- Readmission Rate (with a defined follow-up window)
- Department-wise Patient Count

## Analysis Workflow
1. Profile data and validate dates and identifiers.
2. Remove or resolve duplicate records according to business rules.
3. Create relationships and a Date table.
4. Define measures and their calculation windows.
5. Build department and time-based report pages.
6. Validate totals and test filter behavior.

## Key Findings
Add actual validated observations:
- Busiest department: [result]
- Period with highest admissions: [result]
- Average length of stay: [result]
- Resource utilization observation: [result]

## Repository Structure
```text
Hospital-Analytics-PowerBI/
├── README.md
├── data/
├── report/
│   └── Hospital_Analytics.pbix
└── screenshots/
```

## Responsible Data Use
Use synthetic or properly de-identified data. Do not publish patient names, contact details, medical record numbers, or identifiable health information. This is an operational analytics demonstration, not clinical advice.

## How to Use
Open the PBIX in Power BI Desktop, update source paths, and refresh.

## Conclusion
This project demonstrates healthcare operations reporting while emphasizing privacy and careful metric definitions.

## Author
[Bhawana] | [LinkedIn] | [Portfolio]
