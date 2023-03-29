**Table source:** Hospital Clinic HIS (based on SAP), mov_events.

**Table purpose:** Contains stay basic information for all patients and stays.

**Links to:**

* ,,,,, on `patient_deid`
* ,,,,, on `hosp_stay_deid`
* ,,,,, on `ward_stay_deid`

# Brief summary
!! TODO improve this: review all tables names
Every row in the `stay_events` table represents a period of time spent in the hospital's conventional ward during a `hosp_stay`. 
The start time of every stay event can be the begining of the hospital admission or when the patient has left the ICU.
The end time of every stay event can be the when the patient has left the hospital, when the patient died o when the patient returned to the ICU.
There can be several episodes of being discharged and admited again in the ICU for every hospital stay.
The table also contains information on the length of stay `hosp_los`, mortality during  `hosp_stay`. If the patient required an ICU transfer, this information was also recorded in `to_icu` field.
# Table columns

It's important to note that each patient can have one or multiple `hosp_stay`, and each `hosp_stay` can have one or multiple `stays`. Within each `stay`, there is a field called 'hosp_stay_seq_num', which sequentially numbers the order of `stays`. 


| Column Name            | Data Type        | Description                                           |
|------------------------|-------------------|-------------------------------------------------------|
| patient_deid           | INTEGER           | Unique identifier for each patient                    |
| hosp_stay_deid         | INTEGER           | Unique identifier for each hospital stay              |
| ward_stay_deid              | INTEGER           | Unique identifier for each stay                        |
| ward_stay_type              | VARCHAR(10)       | Type of hospital stay (ROOM or ICU)                    |
|!!! hosp_adm_date_deid     | TIMESTAMP         | Stay admission date for each stay                  |
| !!!hosp_disch_date_deid   | TIMESTAMP         | Stay discharge date for each stay                  |
|!!! hosp_stay_seq_num      | INTEGER           | Stay Sequence number within the same hospital stay     |
| to_icu                 | VARCHAR(5)        | Whether the patient was transferred to ICU or not      |
| icu_los                | DECIMAL(10,2)     | ICU length of stay                                    |
| hosp_los               | DECIMAL(10,2)     | Hospital length of stay                               |
| hosp_mortality_bin     | VARCHAR(5)        | Whether the patient died in the hospital or not        |
| hosp_mortality_date_deid | TIMESTAMP       | Hospital mortality date for each patient              |
| load_date_deid         | TIMESTAMP         | Date on which the data was loaded into the system      |
