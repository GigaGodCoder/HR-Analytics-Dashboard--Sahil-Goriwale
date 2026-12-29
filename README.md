# HR-Analytics-Dashboard--Sahil-Goriwale
An interactive Power BI HR Analytics dashboard built on a cleaned 1,473-row dataset. Prepared data in Power Query by removing duplicates, imputing missing values, fixing categories, and renaming fields. Created DAX measures and styled KPI cards tracking Total Employees (1,473), Attrition Rate (16.09%), and Average Monthly Income ($6,500.23).
HR Analytics Dashboard (Power BI)

An interactive Power BI dashboard built on the HR_Analytics dataset (1,480 raw records, 1,473 cleaned rows across 38 features) to track workforce metrics, employee attrition, and compensation.

What I did:

Data Preparation (Power Query): Imported and cleaned the dataset by removing 7 exact duplicate rows, flagging 3 conflicting employee ID records (RM1465–RM1467), standardizing inconsistent BusinessTravel labels (TravelRarely → Travel_Rarely), imputing 57 missing values in YearsWithCurrManager with the median (3), dropping zero-variance columns (EmployeeCount, Over18, StandardHours), enforcing proper data types, and renaming fields into readable report labels.

KPI Modeling (DAX): Created dynamic DAX measures for Total Employees (1,473), Employees Left (237), Attrition Rate (16.09%), and Average Monthly Income ($6,500.23), using DIVIDE() for safe percentage calculations.

Dashboard Design: Built a clean, consistently styled top-row KPI header strip (uniform typography, #FFFFFF cards on #F4F6F9 canvas, aligned borders and spacing) for quick executive highlights.
