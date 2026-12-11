# Nairobi Depression & Stress Analysis

## Project Overview
This beginner SQL project explores depression and stress in Nairobi, Kenya. It uses eight synthetic CSV datasets built around patterns reported in public health research, including the high burden of depressive symptoms, low treatment coverage, financial strain, and the growth of mental health care centres.

The data is for SQL practice and portfolio use only. It does not contain real patient records and must not be used for diagnosis or clinical decisions.

## Why This Project Matters
- A community study in Nairobi, Mombasa and Kwale found depressive symptoms among 25.9% of adults.
- National self-reported depression diagnosis was 2.6% in the 2022 Kenya Demographic and Health Survey.
- An estimated 75-85% of people with mental illness in Kenya go untreated.
- Mental illness is estimated to cost Kenya about KSh 62.2 billion each year through lost productivity.
- Nairobi has at least 30 free mental health service points, yet cost, distance, stigma and waiting time still limit access.

## Learning Objectives
1. Describe the social and economic causes of depression and stress in Nairobi.
2. Compare depression and anxiety severity across age, gender and sub-county.
3. Identify the most severe stressors and how long they last.
4. Measure the treatment gap among people diagnosed with depression.
5. Examine barriers to care such as cost, travel time and missed work.
6. Analyse the effects of depression on income, relationships, health and housing.
7. Identify coping strategies that users find helpful or unhelpful.
8. Map care centres and integration programmes that support survivors.

## Dataset Files
| File | Rows | What it contains |
|---|---:|---|
| respondents.csv | 400 | Age, gender, sub-county, education, employment, income, housing and treatment status |
| stressors.csv | 734 | Causes of stress, severity and duration |
| depression_assessments.csv | 400 | PHQ-9 and GAD-7 scores, severity and suicidal thoughts |
| care_centers.csv | 24 | Facility type, ownership, services, cost and waiting time |
| service_visits.csv | 850 | Service used, referral source, travel time, cost and satisfaction |
| coping_strategies.csv | 1,000 | Coping method, frequency and helpfulness |
| effects.csv | 1,100 | Effects on work, relationships, health, housing and education |
| integration_programs.csv | 18 | Skills, jobs, grants, housing and peer support opportunities |

## Relationships
- respondents.respondent_id links to stressors, depression_assessments, service_visits, coping_strategies and effects.
- care_centers.center_id links to service_visits.
- Every respondent has one assessment and may have several stressors, visits, coping strategies and reported effects.

## Tools
- SQLite, DB Browser for SQLite, MySQL, PostgreSQL or Microsoft SQL Server
- Excel or Google Sheets for quick checks
- GitHub for publishing the project

## Suggested Workflow
1. Open the included SQLite database or import the CSV files into your SQL tool.
2. Start with SELECT, WHERE and ORDER BY.
3. Progress to IN, BETWEEN, IS NULL, AND, OR and NOT.
4. Use COUNT to measure treatment gaps and service use.
5. Save your best queries in a queries.sql file.
6. Add screenshots or short findings to this README.

## Example Query
```sql
-- 1. The list of the first 10 patients
SELECT * 
FROM depression.patients
LIMIT 10;

--2.  list all the female patients
SELECT patient_id, age, sub_county, employment_status
FROM depression.patients
WHERE gender = 'Female';

-- 3. find students aged 18 to 25
SELECT patient_id, age, sub_county, depression_severity
FROM patients
WHERE age BETWEEN 18 AND 25
AND employment_status = 'Student';

 -- 4.  List unemployed patients or casual workers
SELECT patient_id, age, employment_status, stress_level
FROM patients
WHERE employment_status = 'Unemployed'
OR employment_status = 'Casual worker';

-- 5.  patients who are not in treatment
SELECT patient_id, depression_severity, treatment_status
FROM patients
WHERE NOT treatment_status = 'In treatment';

-- 6. List patients from Embakassy,Kasarani and Staree subcounties.
SELECT patient_id, sub_county, age, stress_level
FROM patients
WHERE sub_county IN ('Kasarani', 'Embakasi', 'Starehe');

-- 7.  Find patients aged 30 to 45 with severe depression
SELECT patient_id, age, sub_county, depression_severity
FROM patients
WHERE age BETWEEN 30 AND 45
AND depression_severity = 'Severe';

-- 8. Show the 10 highest-income patients
SELECT patient_id, monthly_income_kes, employment_status
FROM patients
ORDER BY monthly_income_kes DESC
LIMIT 10;

-- 9. Find care centres without recorded inpatient beds
SELECT center_id, center_name, sub_county, service_type
FROM care_centers
WHERE inpatient_beds IS NULL;


-- 10. Show public care centres that accept SHIF
SELECT center_id, center_name, sub_county, cost_band
FROM care_centers
WHERE accepts_shif = 'Yes'
AND ownership = 'Public';

-- 11. calculate the number of all patients in the database.
SELECT COUNT(*) AS total_patients
FROM patients;

-- 12. Calculate the number of patients with severe depression cases
SELECT COUNT(*) AS severe_depression_cases
FROM patients
WHERE depression_severity = 'Severe';

-- 13. Show the 10 most expensive treatment sessions
SELECT session_id, patient_id, session_type, cost_kes
FROM treatment_sessions
ORDER BY cost_kes DESC
LIMIT 10;

-- 14. Find individual therapy sessions costing KES 1,000 to 4,000
SELECT session_id, patient_id, session_type, cost_kes
FROM treatment_sessions
WHERE cost_kes BETWEEN 1000 AND 4000
AND session_type = 'Individual therapy';

-- 15. Find distress caused by unemployment or financial stress
SELECT patient_id, primary_cause, severity_score
FROM causes
WHERE primary_cause = 'Unemployment'
OR primary_cause = 'Poverty/financial stress';

-- 16. Show high-severity challenges that are not resolved
SELECT challenge_id, patient_id, challenge_type, severity, resolved
FROM challenges
WHERE severity = 'High'
AND NOT resolved = 'Yes';

-- 17. Exclude two sub-counties from the patient list
SELECT patient_id, sub_county, depression_severity
FROM patients
WHERE sub_county NOT IN ('Kasarani', 'Embakasi')
ORDER BY sub_county;

-- 18. Count sessions with a missing follow-up status
SELECT COUNT(*) AS missing_follow_up_records
FROM treatment_sessions
WHERE follow_up_status IS NULL;

-- 19. Find survivors who relapsed and have weak social support
SELECT outcome_id, patient_id, months_since_treatment, quality_of_life_score
FROM long_term_outcomes
WHERE relapse = 'Yes'
AND social_support = 'Weak';

-- 20. Show the five lowest-cost active support programmes
SELECT program_id, organization_name, program_type, sub_county, cost_kes
FROM community_support
WHERE active_status = 'Active'
ORDER BY cost_kes ASC
LIMIT 5;

-- 21. Count high-stress patients currently in treatment
SELECT COUNT(*) AS high_stress_in_treatment
FROM patients
WHERE treatment_status = 'In treatment'
AND stress_level = 'High';

```

## Portfolio Deliverables
- Eight cleaned CSV files
- A ready-to-open SQLite database
- Twenty beginner SQL practice questions
- A short findings section with three charts or tables
- A one-page recommendation for Nairobi care centres

## Ethical Note
This is synthetic data created for education. It is inspired by published mental health evidence but does not represent real people or real facility performance. Do not use it to make decisions about individuals.

## Author
Your Name  
GitHub: your-username  
LinkedIn: your-profile
