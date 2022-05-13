**Table source:** Hospital Clinic HIS (based on SAP).

**Table purpose:** Contains all charted data for all patients.

**Number of rows:** 330,712,483

**Links to:**

* dic_items on `ITEMID`

# Brief summary

CHARTEVENTS contains all the charted data available for a patient. During their hospital stay, the primary repository of a patient's information is their electronic chart. The electronic chart displays patients' routine vital signs and any additional information relevant to their care: ventilator settings, laboratory values, code status, mental status, and so on. As a result, the bulk of information about a patient's stay is contained in CHARTEVENTS. Furthermore, even though laboratory values are captured elsewhere (LABEVENTS), they are frequently repeated within CHARTEVENTS. This occurs because it is desirable to display the laboratory values on the patient's electronic chart, and so the values are copied from the database storing laboratory values to the database storing the CHARTEVENTS.

# Table columns

Name | Postgres data type | In r_monitor_parsed | In futuresources
---- | -------- | ----  | ----
patnr | INT | Y | 
usuari | NUMBER() | Y |
vpid | NUMBER() | Y | 
store_date| DATE  | Y | 
store_time| NUMBER() | Y | 
item_id| DATE | Y | 
value| DATE | Y | 


# Detailed Description

## `patnr`

Identifier that specifies is unique to a patient, the medical history number.

## `usuari`

Is the user who has triggered the NEWS_2 calculation by entering one of the variables. If the user is WSBETTERCARE it means that it has been using a data capture equipment, either an ICU monitor or a mobile device.

## `vpid`

If all the required clinical records are present, the parameter NEWS_2 is calculated as a clinical record. In the vpid field is the ID of the created clinical record, which is linked to the VPID of the clinical records table.

## `itemid`

Identifier for a single measurement type in the database. Each row associated with one `ITEMID` (e.g. 212) corresponds to an instantiation of the same measurement (e.g. heart rate).

## `store_date`

Records the date at which an observation was stored by the monitor.

## `store_time`

Records the time at which an observation was stored by the monitor.

## `value`

Contains the value measured for the concept identified by the `ITEMID`.

