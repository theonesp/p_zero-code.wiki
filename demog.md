**Table source:** Hospital Clinic HIS (based on SAP), demog_scope.

**Table purpose:** Contains basic demographic information on all patients and stays.

**Links to:**

* ,,,,, on `patient_deid`

# Brief summary

This table contains information about hospital stays for patients. Each row represents a unique hospital stay and the columns provide information about the patient id and the sex of that patient.

# Table columns

| Column Name            | Data Type        | Description                                           |
|------------------------|-------------------|-------------------------------------------------------|
| patient_deid           | INTEGER           | Unique identifier for each patient                    |
| sex                    | VARCHAR(10)       | Patient sex                                          |

