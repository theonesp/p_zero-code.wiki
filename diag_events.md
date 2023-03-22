**Table source:** Hospital Clinic HIS (based on SAP), diag_events_stage.

**Table purpose:** This table contains information about diagnoses ICD codes (version 10) for each patient's hospital stay.

**Links to:**

* ,,,,, on `patient_deid`
* ,,,,, on `hosp_stay_deid`
* ,,,,, on `stay_deid`

# Brief summary

This table contains data on diagnoses for patients for each of their hospital stays. Each row represents a unique diagnosis for a patient during a hospital stay, and the columns provide information about the diagnosis, including the ICD code, the type of diagnosis (primary or secondary), and the date on which the diagnosis was registered. The table also includes identifiers for the patient and the hospital stay. The `descr` column provides a description of the diagnosis.

# Table columns

| Column Name    | Data Type          | Description                                 |
|----------------|--------------------|---------------------------------------------|
| patient_id     | integer            | Unique identifier for each patient          |
| hosp_stay_id   | integer            | Unique identifier for each hospital stay    |
| icd            | character varying  | ICD code for the diagnosis                   |
| diag_type      | character varying  | Type of diagnosis (primary or secondary)     |
| reg_date       | date               | Date on which the diagnosis was registered  |
| descr          | character varying  | Description of the diagnosis                 |
