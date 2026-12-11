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
- The Mosiria Care Centre has been announced as a facility open to everyone in Nairobi.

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
SELECT respondent_id, age, sub_county, employment_status
FROM respondents
WHERE employment_status = 'Unemployed'
  AND age BETWEEN 18 AND 35
ORDER BY age;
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
