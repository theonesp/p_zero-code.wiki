**Table source:** Hospital Clinic HIS (based on SAP), mov_events.

**Table purpose:** This table contains information about various vital signs monitored for patients during their hospital stay.

**Links to:**

* ,,,,, on `patient_deid`
* ,,,,, on `hosp_stay_deid`
* dic_monitor_events on `m_item_id`, the itmes are:

| Item             | Description                                                |
|------------------|------------------------------------------------------------|
| conc_state       | The state of consciousness of the patient                   |
| hr_ecg           | Heart rate measured by EKG                                  |
| hr_osc           | Heart rate measured by oscillometry                         |
| rr_ip            | Respiratory rate measured by impedance pneumography         |
| rr               | Respiratory rate measured by other means                     |
| o2_sup           | Oxygen supplement                                          |
| pa_s             | Systolic arterial pressure                                  |
| presn            | Blood pressure (systolic and diastolic)                      |
| pulsiox          | Oxygen saturation measured by pulse oximetry                 |
| pulse            | Pulse rate                                                 |
| temp_axi         | Axillary temperature measurement                            |
| temp_bu          | Temperature measured by bladder ultrasound                   |
| temp_ct          | Core temperature measurement                                 |
| temp_tim         | Temperature measured in the tympanic region of the ear canal |


# Brief summary

This table contains information about various vital sign measurements for each patient's hospital stay, including heart rate, respiratory rate, blood pressure, oxygen saturation, temperature, and others. These vital sign measurements are typically taken by monitoring equipment such as bedside monitors, and are important indicators of a patient's overall clinical status and response to treatment. Monitoring of vital signs is a critical component of patient care, allowing healthcare providers to detect and respond to changes in a patient's condition in a timely manner. The data in this table can be used for clinical research, quality improvement initiatives, and to inform clinical decision-making.

# Table columns

| Column Name             | Data Type  | Description                                             |
|-------------------------|------------|---------------------------------------------------------|
| patient_deid            | INTEGER    | Unique identifier for each patient                      |
| hosp_stay_deid          | INTEGER    | Unique identifier for each hospital stay                |
| stay_deid               | INTEGER    | Unique identifier for each stay                          |
| m_events_datetime_deid  | TIMESTAMP | Date and time for each vital sign|
| m_events_user           | VARCHAR(50)| The user who recorded the medical event                  |
| m_events_score          | INTEGER    | The score associated with vital sign recorded in the monitor            |
| m_events_group_flag     | BOOLEAN    | Whether the vital sign is part of a group or not       |
| m_item_id               | VARCHAR(50)| The item ID associated with the vital sign recorded in the monitor |
| value                   | VARCHAR(50)| The value for the vital sign recorded in the monitor |

