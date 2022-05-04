**Table source:** CareVue and Metavision ICU databases.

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
usuari | NUMBER(7,0) | Y |
vpid | NUMBER(7,0) | Y | 
store_date| DATE  | Y | 
store_time| NUMBER(7,0) | Y | 
item_id| DATE | Y | 
value| DATE | Y | 


# Detailed Description

## `patnr`

Identifiers which specify the patient: `patnr` is unique to a patient.

## `itemid`

Identifier for a single measurement type in the database. Each row associated with one `ITEMID` (e.g. 212) corresponds to an instantiation of the same measurement (e.g. heart rate).

## `CHARTTIME`, `STORETIME`

`CHARTTIME` records the time at which an observation was made, and is usually the closest proxy to the time the data was actually measured. `STORETIME` records the time at which an observation was manually input or manually validated by a member of the clinical staff.

## `VALUE`, `VALUENUM`

`VALUE` contains the value measured for the concept identified by the `ITEMID`. If this value is numeric, then `VALUENUM` contains the same data in a numeric format. If this data is not numeric, `VALUENUM` is null. In some cases (e.g. scores like Glasgow Coma Scale, Richmond Sedation Agitation Scale and Code Status), `VALUENUM` contains the score and `VALUE` contains the score and text describing the meaning of the score.

## `patnr`

`VALUEUOM` is the unit of measurement for the `VALUE`, if appropriate.

