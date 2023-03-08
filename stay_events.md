**Table source:** Hospital Clinic HIS (based on SAP), mov_events.

**Table purpose:** Contains stay basic information for all patients and stays.

**Links to:**

* ,,,,, on `patient_deid`
* ,,,,, on `hosp_stay_deid`
* ,,,,, on `stay_deid`

# Brief summary

This table contains information about hospital stays for patients. Each row represents a unique hospital stay and the columns provide information about the patient, the hospital stay, and clinical outcomes.

# Table columns

| Column Name              | Data Type    | Description                                                             |
|--------------------------|--------------|-------------------------------------------------------------------------|
| patient_deid             | Unknown      | Unique identifier for each patient                                       |
| hosp_stay_deid           | Unknown      | Unique identifier for each hospital stay                                 |
| stay_deid                | Unknown      | Unique identifier for each stay                                          |
| stay_type                | Unknown      | Type of hospital stay (ROOM or ICU) |
| hosp_adm_date_deid       | timestamp    | Hospital admission date for each stay                                     |
| hosp_disch_date_deid     | timestamp    | Hospital discharge date for each stay                                     |
| hosp_stay_seq_num        | Unknown      | Sequence number of hospital stays for each patient                       |
| to_icu                   | Unknown      | Whether the patient was transferred to ICU or not                         |
| icu_los                  | Unknown      | ICU length of stay                                                        |
| hosp_los                 | Unknown      | Hospital length of stay                                                   |
| hosp_mortality_bin       | Unknown      | Whether the patient died in the hospital or not                           |
| hosp_mortality_date_deid | timestamp    | Hospital mortality date for each patient                                  |
| load_date_deid           | timestamp    | Date on which the data was loaded into the system                         |
