**Table source:** Hospital Clinic HIS (based on SAP), mov_events.

**Table purpose:** Contains stay basic information for all patients and stays.

**Links to:**

* ,,,,, on `patient_deid`
* ,,,,, on `hosp_stay_deid`
* ,,,,, on `stay_deid`

# Brief summary

Every row in the `stay_events` table represents a period of time spent in the hospital's conventional ward during a `hosp_stay`. Each row in the table corresponds to a `stay` that starts either on the day of admission or at the discharge from the ICU if it was required and ended either with the patient's discharge or transfer to the ICU. The table also contains information on the length of stay `hosp_los`, mortality during  `hosp_stay`. If the patient required an ICU transfer, this information was also recorded in `to_icu` field.
# Table columns

It's important to note that each patient can have one or multiple `hosp_stay`, and each hospital stay can have one or multiple stays. Within each `hosp_stay`, there is a field called 'hosp_stay_seq_num', which sequentially numbers the order of `stays`. 


| Column Name            | Data Type        | Description                                           |
|------------------------|-------------------|-------------------------------------------------------|
| patient_deid           | INTEGER           | Unique identifier for each patient                    |
| hosp_stay_deid         | INTEGER           | Unique identifier for each hospital stay              |
| stay_deid              | INTEGER           | Unique identifier for each stay                        |
| stay_type              | VARCHAR(10)       | Type of hospital stay (ROOM or ICU)                    |
| hosp_adm_date_deid     | TIMESTAMP         | Hospital admission date for each stay                  |
| hosp_disch_date_deid   | TIMESTAMP         | Hospital discharge date for each stay                  |
| hosp_stay_seq_num      | INTEGER           | Sequence number of hospital stays for each patient     |
| to_icu                 | VARCHAR(5)        | Whether the patient was transferred to ICU or not      |
| icu_los                | DECIMAL(10,2)     | ICU length of stay                                    |
| hosp_los               | DECIMAL(10,2)     | Hospital length of stay                               |
| hosp_mortality_bin     | VARCHAR(5)        | Whether the patient died in the hospital or not        |
| hosp_mortality_date_deid | TIMESTAMP       | Hospital mortality date for each patient              |
| load_date_deid         | TIMESTAMP         | Date on which the data was loaded into the system      |
