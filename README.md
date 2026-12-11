
## Dataset

The project contains **8 tables**, **400 respondents**, **17 Nairobi sub-counties**, **24 care centres**, **850 service visits** and **18 integration programmes**.

| File | Rows | Grain | Key columns |
|---|---:|---|---|
| `respondents.csv` | 400 | One row per respondent | `respondent_id`, `age`, `gender`, `sub_county`, `employment_status`, `monthly_income_kes`, `diagnosed_depression`, `currently_in_treatment` |
| `stressors.csv` | 734 | One row per stressor | `stressor_id`, `respondent_id`, `stressor_category`, `severity_score`, `duration_months`, `is_primary_stressor` |
| `depression_assessments.csv` | 400 | One row per respondent | `assessment_id`, `respondent_id`, `phq9_score`, `depression_severity`, `gad7_score`, `anxiety_level`, `reported_suicidal_thoughts` |
| `care_centers.csv` | 24 | One row per facility | `center_id`, `center_name`, `sub_county`, `ownership`, `facility_level`, `offers_counselling`, `offers_psychiatry`, `free_or_subsidized`, `average_wait_days` |
| `service_visits.csv` | 850 | One row per visit | `visit_id`, `respondent_id`, `center_id`, `service_type`, `travel_minutes`, `cost_kes`, `missed_work_days`, `satisfaction_score` |
| `coping_strategies.csv` | 1,000 | One row per coping record | `strategy_id`, `respondent_id`, `strategy`, `use_frequency`, `helpfulness_score` |
| `effects.csv` | 1,100 | One row per reported effect | `effect_id`, `respondent_id`, `effect_domain`, `severity_score`, `duration_months` |
| `integration_programs.csv` | 18 | One row per programme | `program_id`, `program_name`, `provider_type`, `activity`, `duration_weeks`, `stipend_kes`, `completion_rate_pct` |

### Relationships

- `respondents.respondent_id` links to `stressors`, `depression_assessments`, `service_visits`, `coping_strategies` and `effects`.
- `care_centers.center_id` links to `service_visits`.
- Every respondent has one depression assessment but may have several stressors, visits, coping strategies and reported effects.

## Database Setup

### Option 1: SQLite

Open the included `mental_health_kenya.db` file in DB Browser for SQLite, DBeaver or another SQLite client. All eight tables are already loaded.

```sql
SELECT name
FROM sqlite_master
WHERE type = 'table';
```

### Option 2: PostgreSQL

Create the database and schema:

```sql
CREATE DATABASE depression_db;

-- Connect to depression_db, then run:
CREATE SCHEMA depression;
SET search_path TO depression, public;
```

Import each CSV as a table with the same name:

```text
respondents.csv              -> respondents
stressors.csv                -> stressors
depression_assessments.csv   -> depression_assessments
care_centers.csv             -> care_centers
service_visits.csv           -> service_visits
coping_strategies.csv        -> coping_strategies
effects.csv                  -> effects
integration_programs.csv     -> integration_programs
```

In psql, use:

```text
\copy respondents FROM 'respondents.csv' WITH (FORMAT csv, HEADER true)
```

In pgAdmin, right-click each table and use **Import/Export Data**, select the matching CSV file and turn **Header** on.

## Data Quality Checks

```sql
-- Record counts for all tables
SELECT 'respondents' AS table_name, COUNT(*) AS rows FROM respondents
UNION ALL
SELECT 'stressors', COUNT(*) FROM stressors
UNION ALL
SELECT 'depression_assessments', COUNT(*) FROM depression_assessments
UNION ALL
SELECT 'care_centers', COUNT(*) FROM care_centers
UNION ALL
SELECT 'service_visits', COUNT(*) FROM service_visits
UNION ALL
SELECT 'coping_strategies', COUNT(*) FROM coping_strategies
UNION ALL
SELECT 'effects', COUNT(*) FROM effects
UNION ALL
SELECT 'integration_programs', COUNT(*) FROM integration_programs;
```

```sql
-- Check for duplicate respondent IDs
SELECT respondent_id, COUNT(*) AS records
FROM respondents
GROUP BY respondent_id
HAVING COUNT(*) > 1;
```

```sql
-- Count missing treatment status
SELECT COUNT(*) AS missing_treatment_status
FROM respondents
WHERE currently_in_treatment IS NULL;
```

```sql
-- Check that assessments are linked to valid respondents
SELECT a.assessment_id, a.respondent_id
FROM depression_assessments AS a
LEFT JOIN respondents AS r
ON a.respondent_id = r.respondent_id
WHERE r.respondent_id IS NULL;
```

**Result:** 400 respondents, 734 stressors, 400 assessments, 24 centres, 850 visits, 1,000 coping records, 1,100 effects and 18 programmes. The 241 missing treatment values represent respondents who were not diagnosed and therefore had no treatment status recorded.

## Business Questions and SQL Queries

### Q1. Preview the first 10 respondents

```sql
SELECT *
FROM respondents
LIMIT 10;
```

**Result:** 10 rows

### Q2. List all respondents from Kibra

```sql
SELECT *
FROM respondents
WHERE sub_county = 'Kibra';
```

**Result:** 27 rows

### Q3. Show respondents aged 18 to 30

```sql
SELECT respondent_id, age, gender, employment_status
FROM respondents
WHERE age BETWEEN 18 AND 30
ORDER BY age;
```

**Result:** 167 rows

### Q4. Find unemployed respondents and students

```sql
SELECT respondent_id, employment_status, monthly_income_kes
FROM respondents
WHERE employment_status IN ('Unemployed', 'Student');
```

**Result:** 152 rows

### Q5. Find diagnosed respondents who are not in treatment

```sql
SELECT respondent_id, diagnosed_depression, currently_in_treatment
FROM respondents
WHERE diagnosed_depression = 'Yes'
  AND currently_in_treatment = 'No';
```

**Result:** 70 rows

### Q6. Find respondents with no recorded treatment status

```sql
SELECT respondent_id, diagnosed_depression, currently_in_treatment
FROM respondents
WHERE currently_in_treatment IS NULL;
```

**Result:** 241 rows

### Q7. Show the 10 highest PHQ-9 scores

```sql
SELECT respondent_id, phq9_score, depression_severity
FROM depression_assessments
WHERE phq9_score BETWEEN 20 AND 27
ORDER BY phq9_score DESC
LIMIT 10;
```

**Result:** 10 rows

### Q8. Find severe cases with reported suicidal thoughts

```sql
SELECT respondent_id, phq9_score, depression_severity, reported_suicidal_thoughts
FROM depression_assessments
WHERE depression_severity IN ('Moderately severe', 'Severe')
  AND reported_suicidal_thoughts = 'Yes';
```

**Result:** 24 rows

### Q9. Find the main economic stressors

```sql
SELECT stressor_id, respondent_id, stressor_category, severity_score
FROM stressors
WHERE stressor_category IN ('Unemployment', 'Financial debt', 'Poverty')
ORDER BY severity_score DESC;
```

**Result:** 200 rows

### Q10. Find severe stressors that are not bereavement

```sql
SELECT stressor_id, respondent_id, stressor_category, severity_score
FROM stressors
WHERE severity_score BETWEEN 8 AND 10
  AND NOT stressor_category = 'Bereavement';
```

**Result:** 239 rows

## Treatment Gap Analysis

```sql
SELECT diagnosed_depression,
       currently_in_treatment,
       COUNT(*) AS respondents
FROM respondents
GROUP BY diagnosed_depression, currently_in_treatment
ORDER BY respondents DESC;
```

| Diagnosed | In treatment | Respondents |
|---|---|---:|
| No | NULL | 241 |
| Yes | Yes | 89 |
| Yes | No | 70 |

About **44% of diagnosed respondents** were not in treatment. A further 241 respondents had no treatment status because they were not diagnosed.

## Care Centre Analysis

```sql
SELECT ownership,
       COUNT(*) AS centres,
       ROUND(AVG(average_wait_days), 1) AS average_wait_days
FROM care_centers
GROUP BY ownership
ORDER BY centres DESC;
```

```sql
SELECT center_id, center_name, ownership, average_wait_days
FROM care_centers
WHERE free_or_subsidized = 'Yes'
  AND offers_psychiatry = 'Yes'
ORDER BY average_wait_days;
```

**Result:** 10 centres were free or subsidised and offered psychiatry.

## Service Access Analysis

```sql
SELECT service_type,
       COUNT(*) AS visits,
       ROUND(AVG(cost_kes), 2) AS average_cost,
       ROUND(AVG(travel_minutes), 1) AS average_travel_minutes
FROM service_visits
GROUP BY service_type
ORDER BY visits DESC;
```

```sql
SELECT COUNT(*) AS visits_with_access_barriers
FROM service_visits
WHERE travel_minutes > 60
   OR missed_work_days >= 3;
```

**Result:** 558 visits involved long travel or at least three missed workdays.

## Effects and Coping Analysis

```sql
SELECT effect_domain,
       COUNT(*) AS records,
       ROUND(AVG(severity_score), 1) AS average_severity
FROM effects
GROUP BY effect_domain
ORDER BY average_severity DESC;
```

```sql
SELECT strategy,
       COUNT(*) AS records,
       ROUND(AVG(helpfulness_score), 1) AS average_helpfulness
FROM coping_strategies
GROUP BY strategy
ORDER BY average_helpfulness DESC;
```

**Result:** 82 records showed severe effects on work and income or relationships.

## Integration Opportunities

```sql
SELECT activity,
       COUNT(*) AS programmes,
       ROUND(AVG(completion_rate_pct), 1) AS average_completion_rate
FROM integration_programs
GROUP BY activity
ORDER BY average_completion_rate DESC;
```

```sql
SELECT program_id, program_name, activity, duration_weeks, stipend_kes
FROM integration_programs
WHERE stipend_kes BETWEEN 1000 AND 3000
  AND duration_weeks <= 12
ORDER BY stipend_kes DESC;
```

**Result:** 6 short programmes offered stipends of between KSh 1,000 and KSh 3,000.

## Key Findings

- **159 of 400 respondents** were diagnosed with depression in the synthetic sample.
- **70 diagnosed respondents were not in treatment**, representing about 44% of diagnosed cases.
- **241 respondents had no treatment status**, showing the importance of complete data capture.
- **24 respondents** had moderately severe or severe depression together with reported suicidal thoughts.
- **200 stressor records** involved unemployment, financial debt or poverty.
- **10 care centres** were free or subsidised and offered psychiatry.
- **488 visits cost KSh 500 or less**, showing that low-cost care is available but not universal.
- **558 visits** involved long travel or three or more missed workdays.
- **82 effect records** showed severe damage to work, income or relationships.
- **6 integration programmes** offered short-term stipends of KSh 1,000 to KSh 3,000.

## Recommendations

1. **Prioritise severe cases:** create a fast-track pathway for respondents with severe depression and suicidal thoughts.
2. **Close the treatment gap:** follow up with the 70 diagnosed respondents who are not in treatment.
3. **Improve records:** reduce missing treatment status through consistent intake and follow-up forms.
4. **Reduce access barriers:** expand community clinics and telehealth in areas with long travel times.
5. **Protect income:** offer evening clinics and employer-supported mental health days to reduce missed work.
6. **Expand affordable care:** increase psychiatry availability at free and subsidised centres.
7. **Link care to livelihoods:** refer survivors to skills training, job placement, grants and peer support.
8. **Use severity data for planning:** allocate staff and funding based on depression and anxiety levels.

## Limitations

- The dataset is synthetic and does not represent real patients or facility performance.
- The sample is small and limited to Nairobi.
- The project shows associations, not cause and effect.
- Assessment scores are simplified and should not be treated as clinical diagnoses.
- Service costs and waiting times are illustrative.
- The dataset covers a limited period and cannot confirm long-term trends.

## Skills Demonstrated

`SELECT` · `WHERE` · `AND` · `OR` · `NOT` · `IN` · `BETWEEN` · `IS NULL` · `ORDER BY` · `LIMIT` · `COUNT` · `GROUP BY` · `AVG` · `ROUND` · `JOIN` · Data quality checks · Business reporting

## How to Use

1. Clone or download this repository.
2. Open `mental_health_kenya.db` in DB Browser for SQLite, or import the CSV files into PostgreSQL.
3. Open `sql_practice_questions.sql` and run the queries one at a time.
4. Save your own analysis queries in a separate `queries.sql` file.
5. Add screenshots, charts or a short findings report to complete the portfolio project.

## Ethical Note

This is synthetic data created for education. It is inspired by published mental health evidence but does not represent real people or real facility performance. Do not use it to make decisions about individuals.

## Author

**ISAAC OWUOR OMBEDHO**  
GitHub: [OWUORISAAC](https://github.com/owuorisaac)
