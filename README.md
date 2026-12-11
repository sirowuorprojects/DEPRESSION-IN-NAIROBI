![SQL](https://img.shields.io/badge/SQL-Analysis-blue)
![Database](https://img.shields.io/badge/Database-depression-informational)
![Records](https://img.shields.io/badge/Consolidated%20CSV-936%20rows-success)
![Focus](https://img.shields.io/badge/Focus-Depression%20care%20and%20access-purple)

## Project level
**Level:** Beginner to intermediate SQL data analysis project.

## Database name
**Database:** `depression`

## Schema and tables
The SQL examples use the `depression` database/schema and these eight tables:

| Table | Purpose | Records represented in supplied CSV |
|---|---|---:|
| `patients` | Patient demographics, location, employment, income, depression severity, stress and treatment status | 120 |
| `treatment_sessions` | Treatment session type, date, attendance, cost, outcome scores and follow-up status | 300 |
| `long_term_outcomes` | Post-treatment follow-up, relapse, social support and quality-of-life indicators | 66 |
| `access_barriers` | Patient access, out-of-pocket cost, distance, insurance, delayed care and missed work | 100 |
| `community_support` | Community programmes, providers, target groups, capacity, duration, cost and activity status | 40 |
| `challenges` | Reported challenges, severity, dates and resolution status | 160 |
| `causes` | Reported primary causes and severity scores | 120 |
| `care_centers` | Facility name, ownership, level, service type, cost band, SHIF acceptance and inpatient beds | 30 |

> **Data layout note:** The uploaded `merged_output.csv` is a consolidated, wide extract in which each dataset occupies its own populated columns and unrelated columns are blank for that row. The counts above are obtained by identifying records through each dataset's identifying field. They are not a claim that the original relational database contains one 936-row table.

## Project overview
This project explores a depression-related dataset using SQL. It focuses on patient demographics and circumstances, depression severity, stress, treatment participation, treatment-session costs, reported causes and challenges, long-term outcomes, community support programmes, and the availability and characteristics of care centres.

The analysis is expressed through 21 SQL questions. The queries demonstrate how to retrieve, filter, sort and count records across the eight subject areas. The project is intended for descriptive exploration and portfolio demonstration; it does not diagnose depression or establish clinical causation.

## Objectives
- Retrieve patient records and examine demographic characteristics.
- Identify patient groups by age, gender, employment status and sub-county.
- Explore depression severity, stress and treatment status.
- Examine treatment-session types, costs and follow-up completeness.
- Identify reported causes and unresolved challenges.
- Review relapse and social-support indicators in long-term outcomes.
- Compare community-support programme costs and activity status.
- Explore care-centre ownership, SHIF acceptance and inpatient-bed information.
- Demonstrate practical SQL filtering, sorting, aggregation and NULL handling.

## Project structure
A suggested GitHub repository layout is:

```text
depression-analysis-sql/
├── README.md
├── data/
│   └── merged_output.csv
├── sql/
│   └── depression_analysis.sql
└── docs/
    └── data_dictionary.md
```

Only `merged_output.csv` was supplied for this README preparation. The folders and SQL script shown above are a suggested structure; create them in your repository if you intend to use this layout.

## Datasets
The project covers eight logical datasets:

1. **Patients** — `patient_id`, `age`, `gender`, `sub_county`, `employment_status`, `monthly_income_kes`, `depression_severity`, `stress_level`, `treatment_status`, and `referral_source`.
2. **Treatment sessions** — `session_id`, `patient_id`, `center_id`, `session_type`, `session_date`, `sessions_attended`, `cost_kes`, `outcome_score_before`, `outcome_score_after`, and `follow_up_status`.
3. **Long-term outcomes** — `outcome_id`, `patient_id`, `months_since_treatment`, `current_employment`, `relapse`, `social_support`, `quality_of_life_score`, and `still_attending_support_group`.
4. **Access barriers** — `record_id`, `patient_id`, `out_of_pocket_cost_kes`, `distance_to_facility_km`, `has_insurance`, `delayed_care`, and `missed_work_days`.
5. **Community support** — `program_id`, `organization_name`, `program_type`, `target_group`, `sub_county`, `slots_available`, `duration_weeks`, `cost_kes`, and `active_status`.
6. **Challenges** — `challenge_id`, `patient_id`, `challenge_type`, `severity`, `reported_date`, and `resolved`.
7. **Causes** — `cause_id`, `patient_id`, `primary_cause`, `age_of_onset`, `severity_score`, and `reported_year`.
8. **Care centres** — `center_id`, `center_name`, `sub_county`, `ownership`, `facility_level`, `service_type`, `cost_band`, `accepts_shif`, and `inpatient_beds`.

## Database setup
The queries assume that a database/schema named `depression` exists and that the eight tables have been created and populated.

Example setup for a MySQL-compatible environment:

```sql
CREATE DATABASE depression;
USE depression;
```

Next, import or create the eight relational tables using the appropriate column definitions and data types. The consolidated CSV is not itself a normalized SQL schema: it contains fields from multiple datasets side by side. Load each dataset into its corresponding table rather than importing the entire wide file as though it were one of the eight tables.

Some queries qualify the table with `depression.` while others use the unqualified table name. Run them after selecting the `depression` database, or retain the schema qualification where applicable. The supplied query text is preserved below without edits.

## Data quality checks
The following checks are supported by inspection of the uploaded consolidated CSV:

- **Consolidated file size:** 936 rows and 56 columns.
- **Logical dataset record counts:** patients 120; treatment sessions 300; long-term outcomes 66; access barriers 100; community support 40; challenges 160; causes 120; care centres 30.
- **Identifiers:** the dataset-specific identifiers are populated for the records counted above. `center_id` repeats in treatment-session records because it links sessions to facilities; it is not unique across the consolidated file.
- **Missing values:** blank values in columns belonging to other logical datasets are expected in this wide, stacked extract. Missingness should be assessed within each logical table, not across the entire 936-row file.
- **Treatment follow-up:** the treatment-session data includes records with a missing `follow_up_status`; Question 18 counts them.
- **Facility capacity:** `inpatient_beds` includes missing values; Question 9 identifies care centres without a recorded bed count. A missing value means “not recorded” and should not automatically be interpreted as zero beds.
- **Category consistency:** the SQL relies on exact category labels such as `Female`, `Student`, `Severe`, `In treatment`, `Public`, `Yes`, and `Active`. Check spelling and capitalization against the loaded database before execution.

These checks describe the supplied CSV extract. They do not replace database constraints, referential-integrity checks, or validation against the original source systems.

## Depression questions and SQL queries
The following 21 questions and SQL statements are reproduced exactly as supplied. Each question includes a result preview derived from the matching records in `merged_output.csv`.

**Important interpretation:** These tables are CSV-based previews, not captured output from a live SQL client. They are provided to make the README informative in GitHub's rendered Preview. Your live SQL output may differ if the database contains updated records, different NULL handling, or different table-loading choices. For exact database output, execute each statement against the `depression` schema.

<details>
<summary><strong>Question 1: First 10 patients</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 1. The list of the first 10 patients
SELECT * 
FROM depression.patients
LIMIT 10;
```

**Result preview from the uploaded CSV:**

| patient_id | age | gender | sub_county | employment_status | monthly_income_kes | depression_severity | stress_level | treatment_status | referral_source |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P001 | 56.0 | Female | Langata | Casual worker | 5000.0 | Moderate | Medium | In treatment | Religious leader |
| P002 | 46.0 | Female | Westlands | Employed | 45000.0 | Moderate | Medium | Not started | Community health worker |
| P003 | 32.0 | Female | Kamukunji | Employed | 15000.0 | Moderate | High | In treatment | NGO |
| P004 | 60.0 | Male | Makadara | Unemployed | 10000.0 | Severe | Medium | In treatment | Religious leader |
| P005 | 25.0 | Male | Kibra | Self-employed | 10000.0 | Moderate | Medium | In treatment | Religious leader |
| P006 | 38.0 | Male | Makadara | Unemployed | 0.0 | Moderate | Medium | In treatment | Self |
| P007 | 56.0 | Female | Kibra | Student | 0.0 | Moderate | Medium | In treatment | Family |
| P008 | 36.0 | Female | Embakasi | Unemployed | 15000.0 | Mild | Medium | In treatment | Family |
| P009 | 40.0 | Male | Embakasi | Casual worker | 10000.0 | Mild | High | Completed | Self |
| P010 | 28.0 | Male | Embakasi | Unemployed | 5000.0 | Mild | Medium | Not started | Community health worker |

</details>
<details>
<summary><strong>Question 2: Female patients</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 2.  list all the female patients
SELECT patient_id, age, sub_county, employment_status
FROM depression.patients
WHERE gender = 'Female';
```

**Result preview from the uploaded CSV:**

| patient_id | age | sub_county | employment_status |
| --- | --- | --- | --- |
| P001 | 56.0 | Langata | Casual worker |
| P002 | 46.0 | Westlands | Employed |
| P003 | 32.0 | Kamukunji | Employed |
| P007 | 56.0 | Kibra | Student |
| P008 | 36.0 | Embakasi | Unemployed |
| P013 | 53.0 | Kibra | Unemployed |
| P014 | 57.0 | Kamukunji | Student |
| P015 | 41.0 | Kasarani | Employed |
| P016 | 20.0 | Kamukunji | Employed |
| P017 | 39.0 | Kasarani | Casual worker |
| P018 | 19.0 | Starehe | Student |
| P020 | 61.0 | Westlands | Unemployed |
| P021 | 47.0 | Westlands | Unemployed |
| P023 | 19.0 | Makadara | Employed |
| P024 | 38.0 | Kasarani | Employed |
| P026 | 29.0 | Mathare | Unemployed |
| P027 | 39.0 | Ruaraka | Self-employed |
| P028 | 61.0 | Makadara | Employed |
| P029 | 42.0 | Langata | Casual worker |
| P035 | 64.0 | Langata | Self-employed |
| P037 | 20.0 | Ruaraka | Self-employed |
| P040 | 38.0 | Starehe | Employed |
| P041 | 26.0 | Kasarani | Self-employed |
| P042 | 56.0 | Mathare | Employed |
| P043 | 35.0 | Kasarani | Employed |
| P046 | 31.0 | Makadara | Employed |
| P047 | 26.0 | Kamukunji | Unemployed |
| P048 | 43.0 | Makadara | Casual worker |
| P049 | 19.0 | Kasarani | Employed |
| P050 | 37.0 | Kasarani | Employed |
| P051 | 45.0 | Mathare | Student |
| P053 | 24.0 | Starehe | Unemployed |
| P054 | 61.0 | Langata | Unemployed |
| P056 | 64.0 | Mathare | Employed |
| P059 | 34.0 | Westlands | Employed |
| P060 | 53.0 | Kasarani | Employed |
| P061 | 57.0 | Starehe | Casual worker |
| P062 | 21.0 | Makadara | Unemployed |
| P063 | 19.0 | Mathare | Self-employed |
| P065 | 59.0 | Kamukunji | Self-employed |
| P066 | 21.0 | Starehe | Casual worker |
| P067 | 46.0 | Dagoretti | Casual worker |
| P069 | 43.0 | Makadara | Self-employed |
| P070 | 61.0 | Embakasi | Student |
| P071 | 51.0 | Kibra | Self-employed |
| P073 | 53.0 | Langata | Employed |
| P076 | 65.0 | Westlands | Self-employed |
| P078 | 25.0 | Embakasi | Self-employed |
| P081 | 57.0 | Embakasi | Employed |
| P082 | 38.0 | Ruaraka | Unemployed |
| P084 | 62.0 | Embakasi | Self-employed |
| P085 | 35.0 | Roysambu | Unemployed |
| P086 | 64.0 | Kasarani | Self-employed |
| P089 | 42.0 | Kibra | Unemployed |
| P090 | 62.0 | Ruaraka | Employed |
| P091 | 58.0 | Langata | Unemployed |
| P093 | 32.0 | Roysambu | Unemployed |
| P095 | 18.0 | Roysambu | Employed |
| P097 | 24.0 | Embakasi | Casual worker |
| P098 | 26.0 | Kibra | Self-employed |
| P099 | 41.0 | Westlands | Unemployed |
| P102 | 25.0 | Dagoretti | Student |
| P105 | 34.0 | Kamukunji | Self-employed |
| P106 | 25.0 | Kasarani | Casual worker |
| P107 | 52.0 | Westlands | Self-employed |
| P108 | 52.0 | Mathare | Employed |
| P112 | 56.0 | Embakasi | Unemployed |
| P113 | 58.0 | Embakasi | Self-employed |
| P119 | 51.0 | Langata | Casual worker |
| P120 | 50.0 | Roysambu | Student |

</details>
<details>
<summary><strong>Question 3: Students aged 18–25</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 3. find students aged 18 to 25
SELECT patient_id, age, sub_county, depression_severity
FROM patients
WHERE age BETWEEN 18 AND 25
AND employment_status = 'Student';
```

**Result preview from the uploaded CSV:**

| patient_id | age | sub_county | depression_severity |
| --- | --- | --- | --- |
| P018 | 19.0 | Starehe | Minimal |
| P039 | 24.0 | Embakasi | Minimal |
| P102 | 25.0 | Dagoretti | Moderate |
| P110 | 22.0 | Dagoretti | Moderate |

</details>
<details>
<summary><strong>Question 4: Unemployed patients or casual workers</strong></summary>

**SQL query (preserved as supplied):**

```sql
 -- 4.  List unemployed patients or casual workers
SELECT patient_id, age, employment_status, stress_level
FROM patients
WHERE employment_status = 'Unemployed'
OR employment_status = 'Casual worker';
```

**Result preview from the uploaded CSV:**

| patient_id | age | employment_status | stress_level |
| --- | --- | --- | --- |
| P001 | 56.0 | Casual worker | Medium |
| P004 | 60.0 | Unemployed | Medium |
| P006 | 38.0 | Unemployed | Medium |
| P008 | 36.0 | Unemployed | Medium |
| P009 | 40.0 | Casual worker | High |
| P010 | 28.0 | Unemployed | Medium |
| P013 | 53.0 | Unemployed | Medium |
| P017 | 39.0 | Casual worker | Medium |
| P020 | 61.0 | Unemployed | Low |
| P021 | 47.0 | Unemployed | High |
| P026 | 29.0 | Unemployed | High |
| P029 | 42.0 | Casual worker | Medium |
| P030 | 44.0 | Unemployed | High |
| P034 | 32.0 | Casual worker | High |
| P038 | 54.0 | Unemployed | Medium |
| P044 | 21.0 | Unemployed | High |
| P047 | 26.0 | Unemployed | High |
| P048 | 43.0 | Casual worker | Low |
| P053 | 24.0 | Unemployed | Medium |
| P054 | 61.0 | Unemployed | Medium |
| P057 | 52.0 | Casual worker | Low |
| P058 | 31.0 | Casual worker | High |
| P061 | 57.0 | Casual worker | Low |
| P062 | 21.0 | Unemployed | Low |
| P066 | 21.0 | Casual worker | Low |
| P067 | 46.0 | Casual worker | High |
| P068 | 35.0 | Casual worker | High |
| P080 | 40.0 | Unemployed | High |
| P082 | 38.0 | Unemployed | Low |
| P085 | 35.0 | Unemployed | High |
| P087 | 41.0 | Unemployed | Medium |
| P089 | 42.0 | Unemployed | Medium |
| P091 | 58.0 | Unemployed | High |
| P093 | 32.0 | Unemployed | Medium |
| P094 | 62.0 | Casual worker | Medium |
| P096 | 42.0 | Unemployed | Medium |
| P097 | 24.0 | Casual worker | Medium |
| P099 | 41.0 | Unemployed | Low |
| P106 | 25.0 | Casual worker | Low |
| P112 | 56.0 | Unemployed | High |
| P114 | 45.0 | Unemployed | High |
| P115 | 24.0 | Unemployed | Low |
| P116 | 26.0 | Unemployed | Low |
| P119 | 51.0 | Casual worker | High |

</details>
<details>
<summary><strong>Question 5: Patients not in treatment</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 5.  patients who are not in treatment
SELECT patient_id, depression_severity, treatment_status
FROM patients
WHERE NOT treatment_status = 'In treatment';
```

**Result preview from the uploaded CSV:**

| patient_id | depression_severity | treatment_status |
| --- | --- | --- |
| P002 | Moderate | Not started |
| P009 | Mild | Completed |
| P010 | Mild | Not started |
| P015 | Moderate | Completed |
| P016 | Minimal | Dropped out |
| P017 | Mild | Not started |
| P018 | Minimal | Not started |
| P020 | Moderate | Not started |
| P022 | Mild | Dropped out |
| P023 | Severe | Not started |
| P024 | Severe | Not started |
| P025 | Minimal | Not started |
| P026 | Moderate | Completed |
| P028 | Moderate | Not started |
| P029 | Mild | Dropped out |
| P030 | Moderate | Completed |
| P031 | Moderate | Not started |
| P033 | Severe | Completed |
| P034 | Moderate | Not started |
| P035 | Severe | Not started |
| P036 | Moderate | Not started |
| P037 | Moderate | Not started |
| P038 | Moderate | Completed |
| P039 | Minimal | Dropped out |
| P040 | Moderate | Not started |
| P041 | Moderate | Not started |
| P042 | Moderate | Not started |
| P043 | Severe | Not started |
| P044 | Mild | Completed |
| P045 | Moderate | Not started |
| P046 | Moderate | Not started |
| P047 | Moderate | Not started |
| P049 | Severe | Not started |
| P050 | Moderate | Completed |
| P051 | Minimal | Not started |
| P052 | Minimal | Completed |
| P054 | Mild | Not started |
| P056 | Moderate | Completed |
| P057 | Mild | Dropped out |
| P060 | Moderate | Dropped out |
| P062 | Moderate | Not started |
| P063 | Mild | Dropped out |
| P064 | Moderate | Not started |
| P066 | Severe | Not started |
| P067 | Moderate | Not started |
| P068 | Severe | Not started |
| P069 | Moderate | Completed |
| P070 | Mild | Not started |
| P071 | Severe | Not started |
| P072 | Mild | Not started |
| P074 | Minimal | Dropped out |
| P077 | Mild | Completed |
| P079 | Minimal | Not started |
| P080 | Mild | Not started |
| P081 | Mild | Not started |
| P084 | Moderate | Completed |
| P085 | Moderate | Not started |
| P088 | Minimal | Not started |
| P089 | Severe | Completed |
| P091 | Moderate | Not started |
| P097 | Moderate | Completed |
| P098 | Moderate | Not started |
| P099 | Minimal | Not started |
| P100 | Minimal | Not started |
| P101 | Minimal | Completed |
| P102 | Moderate | Not started |
| P103 | Severe | Completed |
| P105 | Minimal | Completed |
| P106 | Severe | Dropped out |
| P107 | Mild | Completed |
| P108 | Mild | Completed |
| P111 | Mild | Not started |
| P112 | Moderate | Not started |
| P115 | Moderate | Not started |
| P117 | Mild | Completed |
| P119 | Mild | Completed |
| P120 | Moderate | Completed |

</details>
<details>
<summary><strong>Question 6: Selected sub-counties</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 6. List patients from Embakassy,Kasarani and Staree subcounties.
SELECT patient_id, sub_county, age, stress_level
FROM patients
WHERE sub_county IN ('Kasarani', 'Embakasi', 'Starehe');
```

**Result preview from the uploaded CSV:**

| patient_id | sub_county | age | stress_level |
| --- | --- | --- | --- |
| P008 | Embakasi | 36.0 | Medium |
| P009 | Embakasi | 40.0 | High |
| P010 | Embakasi | 28.0 | Medium |
| P015 | Kasarani | 41.0 | Low |
| P017 | Kasarani | 39.0 | Medium |
| P018 | Starehe | 19.0 | Medium |
| P024 | Kasarani | 38.0 | Low |
| P025 | Kasarani | 50.0 | Low |
| P039 | Embakasi | 24.0 | High |
| P040 | Starehe | 38.0 | Low |
| P041 | Kasarani | 26.0 | High |
| P043 | Kasarani | 35.0 | Low |
| P044 | Starehe | 21.0 | High |
| P049 | Kasarani | 19.0 | Medium |
| P050 | Kasarani | 37.0 | High |
| P053 | Starehe | 24.0 | Medium |
| P058 | Starehe | 31.0 | High |
| P060 | Kasarani | 53.0 | Low |
| P061 | Starehe | 57.0 | Low |
| P064 | Kasarani | 23.0 | Medium |
| P066 | Starehe | 21.0 | Low |
| P068 | Kasarani | 35.0 | High |
| P070 | Embakasi | 61.0 | High |
| P078 | Embakasi | 25.0 | High |
| P081 | Embakasi | 57.0 | High |
| P084 | Embakasi | 62.0 | Medium |
| P086 | Kasarani | 64.0 | Medium |
| P088 | Kasarani | 43.0 | High |
| P097 | Embakasi | 24.0 | Medium |
| P106 | Kasarani | 25.0 | Low |
| P112 | Embakasi | 56.0 | High |
| P113 | Embakasi | 58.0 | High |

</details>
<details>
<summary><strong>Question 7: Aged 30–45 with severe depression</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 7.  Find patients aged 30 to 45 with severe depression
SELECT patient_id, age, sub_county, depression_severity
FROM patients
WHERE age BETWEEN 30 AND 45
AND depression_severity = 'Severe';
```

**Result preview from the uploaded CSV:**

| patient_id | age | sub_county | depression_severity |
| --- | --- | --- | --- |
| P024 | 38.0 | Kasarani | Severe |
| P032 | 45.0 | Langata | Severe |
| P033 | 33.0 | Langata | Severe |
| P043 | 35.0 | Kasarani | Severe |
| P068 | 35.0 | Kasarani | Severe |
| P089 | 42.0 | Kibra | Severe |
| P103 | 41.0 | Kibra | Severe |

</details>
<details>
<summary><strong>Question 8: 10 highest-income patients</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 8. Show the 10 highest-income patients
SELECT patient_id, monthly_income_kes, employment_status
FROM patients
ORDER BY monthly_income_kes DESC
LIMIT 10;
```

**Result preview from the uploaded CSV:**

| patient_id | monthly_income_kes | employment_status |
| --- | --- | --- |
| P016 | 60000.0 | Employed |
| P074 | 60000.0 | Student |
| P110 | 60000.0 | Student |
| P002 | 45000.0 | Employed |
| P015 | 45000.0 | Employed |
| P021 | 45000.0 | Unemployed |
| P011 | 45000.0 | Student |
| P014 | 45000.0 | Student |
| P062 | 45000.0 | Unemployed |
| P079 | 45000.0 | Employed |

</details>
<details>
<summary><strong>Question 9: Care centres without recorded inpatient beds</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 9. Find care centres without recorded inpatient beds
SELECT center_id, center_name, sub_county, service_type
FROM care_centers
WHERE inpatient_beds IS NULL;
```

**Result preview from the uploaded CSV:**

| center_id | center_name | sub_county | service_type |
| --- | --- | --- | --- |
| CC02 | Nairobi Care Centre 02 | Roysambu | Outpatient counselling |
| CC05 | Nairobi Care Centre 05 | Roysambu | Outpatient counselling |
| CC15 | Nairobi Care Centre 15 | Kasarani | Outpatient counselling |
| CC18 | Nairobi Care Centre 18 | Kamukunji | Psychiatric clinic |
| CC19 | Nairobi Care Centre 19 | Mathare | Outpatient counselling |
| CC20 | Nairobi Care Centre 20 | Kibra | Outpatient counselling |
| CC22 | Nairobi Care Centre 22 | Starehe | Outpatient counselling |
| CC26 | Nairobi Care Centre 26 | Kasarani | Psychiatric clinic |
| CC27 | Nairobi Care Centre 27 | Kasarani | Community outreach |
| CC29 | Nairobi Care Centre 29 | Mathare | Outpatient counselling |
| CC30 | Nairobi Care Centre 30 | Westlands | Outpatient counselling |

</details>
<details>
<summary><strong>Question 10: Public care centres accepting SHIF</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 10. Show public care centres that accept SHIF
SELECT center_id, center_name, sub_county, cost_band
FROM care_centers
WHERE accepts_shif = 'Yes'
AND ownership = 'Public';
```

**Result preview from the uploaded CSV:**

| center_id | center_name | sub_county | cost_band |
| --- | --- | --- | --- |
| CC03 | Nairobi Care Centre 03 | Makadara | Free |
| CC04 | Nairobi Care Centre 04 | Langata | Free |
| CC05 | Nairobi Care Centre 05 | Roysambu | Medium (KES 2,000-10,000) |
| CC06 | Nairobi Care Centre 06 | Roysambu | Medium (KES 2,000-10,000) |
| CC10 | Nairobi Care Centre 10 | Starehe | High (above KES 10,000) |
| CC15 | Nairobi Care Centre 15 | Kasarani | Low (under KES 2,000) |
| CC16 | Nairobi Care Centre 16 | Kibra | Low (under KES 2,000) |
| CC19 | Nairobi Care Centre 19 | Mathare | Medium (KES 2,000-10,000) |
| CC28 | Nairobi Care Centre 28 | Westlands | High (above KES 10,000) |

</details>
<details>
<summary><strong>Question 11: Total patient count</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 11. calculate the number of all patients in the database.
SELECT COUNT(*) AS total_patients
FROM patients;
```

**Result preview from the uploaded CSV:**

| total_patients |
| --- |
| 120 |

</details>
<details>
<summary><strong>Question 12: Severe depression count</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 12. Calculate the number of patients with severe depression cases
SELECT COUNT(*) AS severe_depression_cases
FROM patients
WHERE depression_severity = 'Severe';
```

**Result preview from the uploaded CSV:**

| severe_depression_cases |
| --- |
| 20 |

</details>
<details>
<summary><strong>Question 13: 10 most expensive treatment sessions</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 13. Show the 10 most expensive treatment sessions
SELECT session_id, patient_id, session_type, cost_kes
FROM treatment_sessions
ORDER BY cost_kes DESC
LIMIT 10;
```

**Result preview from the uploaded CSV:**

| session_id | patient_id | session_type | cost_kes |
| --- | --- | --- | --- |
| S068 | P087 | Psychiatric review | 15000.0 |
| S210 | P003 | Psychiatric review | 15000.0 |
| S177 | P006 | Group therapy | 15000.0 |
| S179 | P080 | Individual therapy | 15000.0 |
| S172 | P030 | Individual therapy | 15000.0 |
| S091 | P062 | Crisis support | 15000.0 |
| S110 | P005 | Individual therapy | 15000.0 |
| S112 | P104 | Family counselling | 15000.0 |
| S156 | P022 | Individual therapy | 15000.0 |
| S165 | P111 | Group therapy | 15000.0 |

</details>
<details>
<summary><strong>Question 14: Individual therapy sessions costing KES 1,000–4,000</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 14. Find individual therapy sessions costing KES 1,000 to 4,000
SELECT session_id, patient_id, session_type, cost_kes
FROM treatment_sessions
WHERE cost_kes BETWEEN 1000 AND 4000
AND session_type = 'Individual therapy';
```

**Result preview from the uploaded CSV:**

| session_id | patient_id | session_type | cost_kes |
| --- | --- | --- | --- |
| S001 | P010 | Individual therapy | 1500.0 |
| S009 | P035 | Individual therapy | 1500.0 |
| S013 | P067 | Individual therapy | 1500.0 |
| S016 | P039 | Individual therapy | 2500.0 |
| S017 | P041 | Individual therapy | 1500.0 |
| S033 | P036 | Individual therapy | 1500.0 |
| S034 | P104 | Individual therapy | 1000.0 |
| S044 | P103 | Individual therapy | 1500.0 |
| S046 | P013 | Individual therapy | 1500.0 |
| S048 | P060 | Individual therapy | 4000.0 |
| S053 | P027 | Individual therapy | 1000.0 |
| S062 | P044 | Individual therapy | 1000.0 |
| S065 | P086 | Individual therapy | 1000.0 |
| S072 | P081 | Individual therapy | 2500.0 |
| S074 | P098 | Individual therapy | 1000.0 |
| S094 | P016 | Individual therapy | 4000.0 |
| S095 | P012 | Individual therapy | 2500.0 |
| S096 | P017 | Individual therapy | 2500.0 |
| S097 | P016 | Individual therapy | 1000.0 |
| S104 | P109 | Individual therapy | 2500.0 |
| S105 | P023 | Individual therapy | 1000.0 |
| S111 | P084 | Individual therapy | 1000.0 |
| S125 | P033 | Individual therapy | 1500.0 |
| S132 | P014 | Individual therapy | 1500.0 |
| S136 | P114 | Individual therapy | 1500.0 |
| S140 | P085 | Individual therapy | 1000.0 |
| S146 | P067 | Individual therapy | 2500.0 |
| S149 | P023 | Individual therapy | 1000.0 |
| S152 | P082 | Individual therapy | 1000.0 |
| S158 | P015 | Individual therapy | 4000.0 |
| S168 | P038 | Individual therapy | 1000.0 |
| S169 | P082 | Individual therapy | 1000.0 |
| S171 | P035 | Individual therapy | 1500.0 |
| S178 | P067 | Individual therapy | 1000.0 |
| S180 | P007 | Individual therapy | 2500.0 |
| S186 | P035 | Individual therapy | 1500.0 |
| S188 | P091 | Individual therapy | 1000.0 |
| S189 | P002 | Individual therapy | 2500.0 |
| S190 | P035 | Individual therapy | 1000.0 |
| S196 | P025 | Individual therapy | 1500.0 |
| S205 | P110 | Individual therapy | 1500.0 |
| S212 | P041 | Individual therapy | 2500.0 |
| S218 | P008 | Individual therapy | 1000.0 |
| S229 | P096 | Individual therapy | 1000.0 |
| S238 | P063 | Individual therapy | 1000.0 |
| S244 | P060 | Individual therapy | 4000.0 |
| S248 | P115 | Individual therapy | 2500.0 |
| S249 | P005 | Individual therapy | 1000.0 |
| S250 | P083 | Individual therapy | 1000.0 |
| S255 | P011 | Individual therapy | 4000.0 |
| S262 | P083 | Individual therapy | 2500.0 |
| S263 | P009 | Individual therapy | 4000.0 |
| S265 | P021 | Individual therapy | 1500.0 |
| S266 | P073 | Individual therapy | 2500.0 |
| S267 | P028 | Individual therapy | 1500.0 |
| S269 | P110 | Individual therapy | 4000.0 |
| S272 | P080 | Individual therapy | 1000.0 |
| S278 | P040 | Individual therapy | 1000.0 |
| S289 | P063 | Individual therapy | 1500.0 |
| S290 | P101 | Individual therapy | 2500.0 |
| S295 | P007 | Individual therapy | 1500.0 |

</details>
<details>
<summary><strong>Question 15: Unemployment or financial-stress causes</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 15. Find distress caused by unemployment or financial stress
SELECT patient_id, primary_cause, severity_score
FROM causes
WHERE primary_cause = 'Unemployment'
OR primary_cause = 'Poverty/financial stress';
```

**Result preview from the uploaded CSV:**

| patient_id | primary_cause | severity_score |
| --- | --- | --- |
| P003 | Unemployment | 7.0 |
| P005 | Unemployment | 9.0 |
| P010 | Poverty/financial stress | 5.0 |
| P011 | Unemployment | 6.0 |
| P013 | Poverty/financial stress | 4.0 |
| P014 | Unemployment | 9.0 |
| P018 | Unemployment | 5.0 |
| P023 | Poverty/financial stress | 6.0 |
| P041 | Unemployment | 6.0 |
| P042 | Poverty/financial stress | 8.0 |
| P045 | Unemployment | 7.0 |
| P046 | Unemployment | 5.0 |
| P047 | Unemployment | 10.0 |
| P048 | Unemployment | 3.0 |
| P049 | Unemployment | 3.0 |
| P052 | Poverty/financial stress | 4.0 |
| P054 | Unemployment | 6.0 |
| P055 | Poverty/financial stress | 10.0 |
| P058 | Unemployment | 6.0 |
| P060 | Poverty/financial stress | 3.0 |
| P064 | Poverty/financial stress | 10.0 |
| P066 | Unemployment | 5.0 |
| P067 | Unemployment | 8.0 |
| P069 | Unemployment | 6.0 |
| P072 | Poverty/financial stress | 7.0 |
| P080 | Unemployment | 6.0 |
| P083 | Poverty/financial stress | 3.0 |
| P085 | Unemployment | 8.0 |
| P086 | Unemployment | 9.0 |
| P088 | Unemployment | 8.0 |
| P093 | Poverty/financial stress | 8.0 |
| P097 | Poverty/financial stress | 9.0 |
| P105 | Unemployment | 5.0 |
| P110 | Poverty/financial stress | 7.0 |
| P112 | Unemployment | 8.0 |
| P114 | Unemployment | 4.0 |
| P115 | Poverty/financial stress | 8.0 |
| P118 | Poverty/financial stress | 8.0 |
| P119 | Poverty/financial stress | 10.0 |
| P120 | Unemployment | 5.0 |

</details>
<details>
<summary><strong>Question 16: High-severity unresolved/partially resolved challenges</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 16. Show high-severity challenges that are not resolved
SELECT challenge_id, patient_id, challenge_type, severity, resolved
FROM challenges
WHERE severity = 'High'
AND NOT resolved = 'Yes';
```

**Result preview from the uploaded CSV:**

| challenge_id | patient_id | challenge_type | severity | resolved |
| --- | --- | --- | --- | --- |
| CH003 | P036 | Stigma | High | Partially |
| CH008 | P026 | Lack of specialist | High | No |
| CH020 | P031 | Work absence | High | No |
| CH036 | P112 | Long waiting time | High | No |
| CH037 | P060 | Lack of specialist | High | No |
| CH041 | P065 | Cost of care | High | No |
| CH047 | P055 | Cost of care | High | No |
| CH050 | P056 | Cost of care | High | No |
| CH051 | P098 | Family rejection | High | Partially |
| CH055 | P089 | Cost of care | High | No |
| CH057 | P018 | Transport cost | High | Partially |
| CH058 | P115 | Distance to facility | High | No |
| CH067 | P119 | Cost of care | High | No |
| CH072 | P009 | Stigma | High | Partially |
| CH078 | P082 | Stigma | High | No |
| CH079 | P077 | Lack of specialist | High | No |
| CH092 | P016 | Lack of specialist | High | Partially |
| CH096 | P059 | Cost of care | High | No |
| CH101 | P013 | Medication shortage | High | No |
| CH105 | P101 | Cost of care | High | Partially |
| CH113 | P054 | Stigma | High | No |
| CH114 | P004 | Distance to facility | High | No |
| CH116 | P072 | Family rejection | High | Partially |
| CH118 | P077 | Long waiting time | High | No |
| CH121 | P102 | Family rejection | High | No |
| CH123 | P038 | Cost of care | High | No |
| CH132 | P118 | Lack of specialist | High | No |
| CH133 | P098 | Stigma | High | No |
| CH138 | P072 | Transport cost | High | No |
| CH143 | P006 | Distance to facility | High | No |
| CH160 | P031 | Stigma | High | Partially |

</details>
<details>
<summary><strong>Question 17: Patients outside two sub-counties</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 17. Exclude two sub-counties from the patient list
SELECT patient_id, sub_county, depression_severity
FROM patients
WHERE sub_county NOT IN ('Kasarani', 'Embakasi')
ORDER BY sub_county;
```

**Result preview from the uploaded CSV:**

| patient_id | sub_county | depression_severity |
| --- | --- | --- |
| P030 | Dagoretti | Moderate |
| P092 | Dagoretti | Severe |
| P110 | Dagoretti | Moderate |
| P094 | Dagoretti | Severe |
| P080 | Dagoretti | Mild |
| P022 | Dagoretti | Mild |
| P067 | Dagoretti | Moderate |
| P102 | Dagoretti | Moderate |
| P114 | Dagoretti | Minimal |
| P047 | Kamukunji | Moderate |
| P104 | Kamukunji | Moderate |
| P019 | Kamukunji | Moderate |
| P105 | Kamukunji | Minimal |
| P016 | Kamukunji | Minimal |
| P065 | Kamukunji | Mild |
| P003 | Kamukunji | Moderate |
| P014 | Kamukunji | Severe |
| P057 | Kibra | Mild |
| P071 | Kibra | Severe |
| P098 | Kibra | Moderate |
| P103 | Kibra | Severe |
| P089 | Kibra | Severe |
| P117 | Kibra | Mild |
| P013 | Kibra | Mild |
| P005 | Kibra | Moderate |
| P007 | Kibra | Moderate |
| P119 | Langata | Mild |
| P054 | Langata | Mild |
| P115 | Langata | Moderate |
| P011 | Langata | Mild |
| P073 | Langata | Mild |
| P029 | Langata | Mild |
| P001 | Langata | Moderate |
| P079 | Langata | Minimal |
| P035 | Langata | Severe |
| P033 | Langata | Severe |
| P032 | Langata | Severe |
| P031 | Langata | Moderate |
| P091 | Langata | Moderate |
| P075 | Makadara | Moderate |
| P096 | Makadara | Moderate |
| P069 | Makadara | Moderate |
| P012 | Makadara | Mild |
| P062 | Makadara | Moderate |
| P004 | Makadara | Severe |
| P006 | Makadara | Moderate |
| P028 | Makadara | Moderate |
| P055 | Makadara | Mild |
| P034 | Makadara | Moderate |
| P109 | Makadara | Minimal |
| P046 | Makadara | Moderate |
| P023 | Makadara | Severe |
| P116 | Makadara | Mild |
| P048 | Makadara | Moderate |
| P051 | Mathare | Minimal |
| P100 | Mathare | Minimal |
| P045 | Mathare | Moderate |
| P056 | Mathare | Moderate |
| P108 | Mathare | Mild |
| P063 | Mathare | Mild |
| P026 | Mathare | Moderate |
| P111 | Mathare | Mild |
| P052 | Mathare | Minimal |
| P042 | Mathare | Moderate |
| P101 | Roysambu | Minimal |
| P095 | Roysambu | Mild |
| P093 | Roysambu | Moderate |
| P118 | Roysambu | Moderate |
| P120 | Roysambu | Moderate |
| P085 | Roysambu | Moderate |
| P083 | Roysambu | Moderate |
| P074 | Roysambu | Minimal |
| P072 | Roysambu | Mild |
| P082 | Ruaraka | Minimal |
| P027 | Ruaraka | Moderate |
| P037 | Ruaraka | Moderate |
| P038 | Ruaraka | Moderate |
| P090 | Ruaraka | Minimal |
| P053 | Starehe | Moderate |
| P018 | Starehe | Minimal |
| P040 | Starehe | Moderate |
| P044 | Starehe | Mild |
| P061 | Starehe | Mild |
| P066 | Starehe | Severe |
| P058 | Starehe | Moderate |
| P107 | Westlands | Mild |
| P059 | Westlands | Moderate |
| P099 | Westlands | Minimal |
| P036 | Westlands | Moderate |
| P076 | Westlands | Moderate |
| P021 | Westlands | Severe |
| P020 | Westlands | Moderate |
| P077 | Westlands | Mild |
| P002 | Westlands | Moderate |
| P087 | Westlands | Mild |

</details>
<details>
<summary><strong>Question 18: Missing follow-up statuses</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 18. Count sessions with a missing follow-up status
SELECT COUNT(*) AS missing_follow_up_records
FROM treatment_sessions
WHERE follow_up_status IS NULL;
```

**Result preview from the uploaded CSV:**

| missing_follow_up_records |
| --- |
| 13 |

</details>
<details>
<summary><strong>Question 19: Relapse with weak social support</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 19. Find survivors who relapsed and have weak social support
SELECT outcome_id, patient_id, months_since_treatment, quality_of_life_score
FROM long_term_outcomes
WHERE relapse = 'Yes'
AND social_support = 'Weak';
```

**Result preview from the uploaded CSV:**

| outcome_id | patient_id | months_since_treatment | quality_of_life_score |
| --- | --- | --- | --- |
| O010 | P012 | 13.0 | 57.0 |
| O027 | P055 | 14.0 | 93.0 |
| O051 | P097 | 34.0 | 68.0 |
| O054 | P104 | 4.0 | 59.0 |

</details>
<details>
<summary><strong>Question 20: Five lowest-cost active support programmes</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 20. Show the five lowest-cost active support programmes
SELECT program_id, organization_name, program_type, sub_county, cost_kes
FROM community_support
WHERE active_status = 'Active'
ORDER BY cost_kes ASC
LIMIT 5;
```

**Result preview from the uploaded CSV:**

| program_id | organization_name | program_type | sub_county | cost_kes |
| --- | --- | --- | --- | --- |
| SP03 | Community Mental Health Partner 03 | Counselling | Langata | 0.0 |
| SP10 | Community Mental Health Partner 10 | Livelihood grant | Dagoretti | 0.0 |
| SP09 | Community Mental Health Partner 09 | Vocational training | Westlands | 0.0 |
| SP06 | Community Mental Health Partner 06 | Community outreach | Ruaraka | 0.0 |
| SP20 | Community Mental Health Partner 20 | Vocational training | Ruaraka | 0.0 |

</details>
<details>
<summary><strong>Question 21: High-stress patients in treatment</strong></summary>

**SQL query (preserved as supplied):**

```sql
-- 21. Count high-stress patients currently in treatment
SELECT COUNT(*) AS high_stress_in_treatment
FROM patients
WHERE treatment_status = 'In treatment'
AND stress_level = 'High';
```

**Result preview from the uploaded CSV:**

| high_stress_in_treatment |
| --- |
| 15 |

</details>

## Depression analysis
The 21 queries cover five broad analytical themes:

1. **Patient profile:** demographic, employment, income and geographic filtering.
2. **Depression and stress:** severity categories, stress levels and treatment status.
3. **Treatment delivery:** session type, cost, attendance-related fields and missing follow-up status.
4. **Contributing circumstances and longer-term outcomes:** reported causes, challenges, relapse and social support.
5. **Service availability:** community programme costs and care-centre characteristics, including SHIF acceptance and inpatient-bed recording.

The queries are descriptive. They identify patterns and subsets in the available records but do not test statistical significance or prove that a reported factor caused depression.

## Key findings from the supplied CSV
- The consolidated extract contains **936 rows across eight logical datasets**.
- The patient dataset contains **120 patient records**.
- Within those 120 patient records, the supplied data includes **20 records labelled `Severe`** for depression severity.
- The treatment-session dataset contains **300 sessions**. Individual therapy is the most frequently recorded session type in the extract (**113 sessions**).
- Recorded treatment-session costs range from **KES 0 to KES 15,000**; the median recorded cost is **KES 1,000**.
- The causes dataset contains **120 records**. `Unemployment` is the most frequently recorded primary cause (**24 records**), followed by `Family conflict` (**21 records**).
- The community-support dataset contains **40 programmes**, of which **29** are labelled `Active`.
- The long-term-outcomes dataset contains **66 records**. Relapse and social-support categories are available for descriptive review.
- Missing follow-up status and missing inpatient-bed records are explicitly investigated by the supplied SQL.

These are descriptive counts from the uploaded CSV and should be rechecked against the live database before being treated as final project results.

## Recommendations
- Prioritize complete and consistent recording of follow-up status after treatment sessions.
- Review facilities with missing inpatient-bed information and update facility records where possible.
- Examine affordability alongside treatment-session costs and access-barrier fields such as out-of-pocket cost and distance to facilities.
- Use the causes and challenges tables to guide further investigation into employment-related, financial and family-related support needs.
- Review long-term outcomes and social-support indicators to identify areas that may warrant follow-up.
- Validate category labels, primary keys and patient/facility relationships before running production analysis.
- Extend the project with SQL joins, grouped summaries, percentages, views and visual dashboards once the relational tables are loaded.

## Limitations
- The supplied file is a consolidated extract, not eight separate table files or a database dump.
- The README's result previews are calculated from the CSV structure; they are not execution logs from MySQL, PostgreSQL or another SQL engine.
- The queries are mostly descriptive and do not establish causality.
- The analysis depends on the completeness, accuracy and consistency of the underlying records.
- Missing values may represent information that was not recorded; they should not be interpreted as negative responses or zero values without confirmation.
- The supplied SQL uses exact text filters. Differences in spelling, capitalization or category definitions may affect results.
- No clinical conclusions should be drawn from this portfolio analysis. Depression assessment and treatment decisions require qualified professionals and appropriate clinical processes.

## Skills demonstrated
- SQL querying and relational database concepts
- `SELECT` and column selection
- `WHERE` filtering
- `AND`, `OR` and `NOT` logical operators
- `BETWEEN` and `IN` / `NOT IN`
- `ORDER BY` and `LIMIT`
- `COUNT()` aggregate function
- `IS NULL` handling
- Working with multiple related datasets
- Data profiling and quality awareness
- Translating analytical questions into SQL queries
- Documenting analytical workflows in Markdown and GitHub

## How to use
1. Clone or download this repository.
2. Create the `depression` database/schema in your SQL environment.
3. Create the eight relational tables with appropriate data types and keys.
4. Load each dataset into its corresponding table. Do not load the wide consolidated CSV directly into a single logical table.
5. Open the SQL script and execute the queries in order.
6. Compare live query results with the CSV-based previews in this README.
7. Investigate any differences caused by data updates, data cleaning, table design or NULL handling.

## Skills and tools
**Core skills:** SQL, data analysis, data cleaning awareness, data quality checks, analytical thinking and technical documentation.

**Tools:** SQL database environment, CSV dataset, GitHub and Markdown.

---

## GitHub README preview and publishing
To add this content to your repository on GitHub:

1. Open your repository and select `README.md`. If it does not exist, create a new file named `README.md` in the repository.
2. Click the pencil-shaped **Edit** control.
3. Paste the contents of this Markdown document into the editor.
4. Select **Preview** or **Preview changes** above the editor to inspect the rendered headings, tables and SQL code blocks.
5. Check that all 21 expandable question sections display correctly and that the tables are readable.
6. Select **Commit changes...**, enter a message such as `Add comprehensive depression SQL analysis README`, and confirm the commit.

GitHub renders Markdown headings, tables and fenced SQL code blocks in the repository README. The question outputs use collapsible `<details>` sections so the page remains navigable while retaining a result table for every question.

For the official editing workflow, see [GitHub Docs: Editing files](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files).

---
*Project documentation prepared from the SQL statements and the uploaded `merged_output.csv` extract.*







