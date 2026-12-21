# Outpatient-Clinic-Appointments-Analysis-Data-Analytics-Project

## Project Title
Outpatient Clinic Appointments Analysis: Patient Trend, Revenue Performance and Follow-up Insights (2025–2026)

## Project Overview
This project analyss outpatient clinic appointment data to understand patient attendance patterns, revenue generation, departmental performance and follow-up requirements.
The dataset contains 984 appointment records across four clinical departments: Cardiology, Orthopaedics, Neurology and General Medicine. Using Microsoft Excel, the project examines key performance indicators (KPIs), identifies appointment trends, evaluates billing performance and explores patient demographics.
The aim is to transform raw appointment data into meaningful insights that can support healthcare management, improve operational efficiency and inform better resource allocation and patient follow-up planning.

## Problem Statement
Healthcare facilities generate large volumes of appointment and billing data. However, without proper analysis, it can be difficult for management to understand appointment trends, monitor performance by each department, identify revenue patterns and determine the level of patient follow-up required.
The clinic needs a data-driven approach to answer questions such as:
•	How many appointments does the clinic handle?
•	Which departments record the highest number of appointments?
•	Which months experience the highest and lowest appointment volumes?
•	How much revenue does the clinic generate?
•	What is the average billing amount per appointment?
•	What percentage of patients require follow-up?
•	What are the demographic characteristics of patients attending the clinic such as age and gender?
•	How far in advance do patients book their appointments?
This project addresses these questions through the analysis.

## Project Objectives
The main objectives are to:
1.	Analyse the total number of outpatient appointments recorded.
2.	Identify monthly and daily appointment trends.
3.	Evaluate appointment distribution across clinical departments.
4.	Analyse clinic revenue and average billing per appointment.
5.	Examine patient demographics, including age and gender distribution.
6.	Determine the proportion of patients requiring follow-up appointments.
7.	Calculate the average and median booking lead time.
8.	Develop an interactive dashboard to communicate findings.
9.	Provide recommendations to improve clinic operations and patient management.
  
## Dataset Overview
The dataset was obtained from the uploaded Excel workbook, the Clinic appointments worksheet with 984 patients in the dataset, total appointment records 18 columns, 4 Clinical departments for year 2025–2026.
Departments covered are: 
•	Cardiology
•	Orthopedics
•	Neurology
•	General

## Tools Used
Tool	Purpose
Microsoft Excel	Data inspection, cleaning, initial analysis and validation
## Data Cleaning and Preparation
The dataset was inspected and prepared to improve data quality and ensure reliable analysis.

The following activities were identified:
- Data inspection
•	Reviewed the dataset structure and column names.
•	Checked the data types of each column.
•	Identified missing values and unnecessary columns.
•	Trimmed and re-arrange the patient names, doctors, and department.
- Handling missing values
  
The initial inspection identified:
Column	Missing records
Gender	49
Billing amount	50
Booking day	22
Other unused columns	Mostly empty
Missing gender and billing values should be retained as N/A or blank unless reliable replacement information is available.

- Data type formatting
•	Converted appointment dates and booking dates to date format.
•	Ensured age was stored as a whole number.
•	Formatted billing amounts as decimal/currency values.

- Removing unnecessary columns
All empty and unused columns removed. 
- Data validation
•	Checked for duplicate records.
•	Confirmed that patient IDs were unique in this dataset.
•	Validated the booking day calculation.

- Calculated columns
Retained useful date-related fields:
•	Appointment year
•	Appointment month
•	Month name
•	Day name
•	Booking day which represents the number of days between booking and appointment dates.


## Key Insights and Findings
The analysis produced the following findings from the uploaded dataset.

### Key performance indicators (KPIs)
- Total appointments -984
- Total recorded revenue - $257,970.46
- Average billing per appointment - $276.20
- Follow-up rate - 51.42%
- Average patient age - 53.72
- Median booking lead time (days) - 269.5

![](https://github.com/GraceMo327/Outpatient-Clinic-Appointments-Analysis-Data-Analytics-Project/blob/main/Clinic%20KPIs.png)

### Performance per department
Neurology recorded the highest appointment volume and revenue, while General had the highest average billing per appointment.
- Department		Appointments	Revenue
- Neurology		266	$69,576.86
- Orthopaedics		259	$68,388.64
- Cardiology		232	$57,644.78
- General		227	$62,360.18
  
![](https://github.com/GraceMo327/Outpatient-Clinic-Appointments-Analysis-Data-Analytics-Project/blob/main/Clinic%20Appt.png)


### Monthly appointment trends
-	October 2025 recorded the highest appointment volume, with 100 appointments.
-	February 2026 recorded 89 appointments.
-	November 2025 recorded 88 appointments.
-	The lowest recorded monthly volume was November 2026, with one appointment.

![](https://github.com/GraceMo327/Outpatient-Clinic-Appointments-Analysis-Data-Analytics-Project/blob/main/ClinicMonthly.png)

### Patient demographics
-	Average patient age was approximately 54 years.
-	Female patients accounted for 471 records.
-	Male patients accounted for 464 records.
-	No gender was not recorded for 49 appointments.

![](https://github.com/GraceMo327/Outpatient-Clinic-Appointments-Analysis-Data-Analytics-Project/blob/main/Clinic%20Gender.png)

### Patient follow-up
-	506 appointments required follow-up.
-	478 appointments did not require follow-up.
-	Approximately 51.42% of appointments required follow-up.
This indicates that follow-up management is an important aspect of the clinic's patient-care operations.

![](https://github.com/GraceMo327/Outpatient-Clinic-Appointments-Analysis-Data-Analytics-Project/blob/main/Clinic%20follow%20up.png)

### Booking lead time
The average booking lead time was approximately 285 days, while the median was 269.5 days. This suggests that the dataset contains relatively long booking intervals. Further investigation is needed to understand whether these represent genuine waiting times or advance bookings.

## Analysis and Methodology
The project uses descriptive and comparative data analysis.
Analysis	Method
Appointment analysis	Count of appointment records
Revenue analysis	Sum of billing amounts
Average billing	Revenue divided by appointments with billing data
Department analysis	Grouping appointments by department
Monthly trends	Grouping appointments by month and year
Patient demographics	Analysis by age and gender
Follow-up analysis	Count of Yes and No responses
Booking analysis	Average and median booking lead time

## Dashboard and Visualisation

![](https://github.com/GraceMo327/Outpatient-Clinic-Appointments-Analysis-Data-Analytics-Project/blob/main/Clinic%20dashboard.png)

## Recommendations
Based on the findings, the following recommendations are proposed:
•	Improve appointment scheduling: Investigate the long booking lead times to determine whether appointment availability and scheduling processes need improvement.
•	 Strengthen follow-up management: Since approximately 51.42% of appointments require follow-up, the clinic should establish an effective system for tracking and managing follow-up patients.
•	 Optimise departmental resources: Neurology and Orthopaedics recorded the highest appointment volumes. Management should review staffing and resource allocation to support demand.
•	 Monitor revenue performance: Regularly evaluate departmental revenue and average billing to identify financial performance trends.
•	 Improve data quality: Ensure patient gender and billing information are consistently recorded to improve accuracy.
•	 Monitor monthly trends: Use historical appointment data to anticipate busy periods and plan staffing requirements.
•	 Improve patient experience: Review appointment waiting times and scheduling practices to improve accessibility and patient satisfaction.

## Limitations and Next Steps

### Limitations
•	The dataset contains missing gender and billing information.
•	The dataset covers only the available appointment records, which may not represent the entire clinic's operations.
•	There is no explicit appointment status field to distinguish completed, cancelled or missed appointments.
•	Patient satisfaction and clinical outcomes are not included.
•	The data does not contain staffing levels or doctor availability.
•	Booking lead times are unusually long and require further validation.

### Next steps are to:
•	Obtain additional appointment data to improve trend analysis.
•	Include cancellation and do not attend information.
•	Analyse patient waiting times and appointment completion rates.
•	Include doctor’s workload and availability.
•	Investigate factors influencing follow-up requirements.
•	Explore how to predict future appointment demand and revenue.

## Project Conclusion
This project demonstrates how healthcare appointment data can be transformed into actionable business insights using Excel. The analysis identified important patterns in appointment volumes, departmental performance, revenue generation, patient demographics and follow-up requirements.
Neurology recorded the highest appointment volume and total revenue, while more than half of the appointments required follow-up.
The findings can help clinic management make informed decisions regarding resource allocation, appointment scheduling, financial monitoring and patient follow-up management.

