\# Task 01: Define Interfaces - Virtual Sensor Interface Specification



Embedded Systems Internship, Curriculum V2. All data in this project is SYNTHETIC

(fictional practice data). No real hardware, accounts, credentials or personal

data are used.



\## 1. What this project delivers

\- Interface spec: output/interface-spec.md (fields, types, units, rules, error handling)

\- A Python validator that checks a sensor JSON file against the spec

\- Five validation tests with expected result, observed result and evidence



\## 2. Tools used

\- Python \[YOUR PYTHON VERSION] (standard library only: json, re, os, sys, datetime)

\- Windows Command Prompt and Notepad

\- No extra packages need to be installed



\## 3. Folder structure

```

task01-define-interfaces/

&#x20; README.md

&#x20; input/      mock-input.json            ORIGINAL input (never edited)

&#x20; work/       working-copy.json          separate working copy

&#x20;             assumptions.md             input assumptions, written before changes

&#x20;             explore.py                 explores the data

&#x20;             validate.py                the validator

&#x20;             make\_test\_files.py         creates the synthetic test inputs

&#x20; output/     interface-spec.md          main deliverable

&#x20;             report-\*.json              validator reports (working output)

&#x20; evidence/   synthetic-\*.json           synthetic test inputs

&#x20;             T01-log.txt ... T05-log.txt  test logs

&#x20;             step2-data-exploration.txt   data exploration output

&#x20;             T03-screenshot.png           screenshot of a test run

&#x20;             validation-template.csv    completed test record

```



\## 4. Original-to-output workflow

1\. input/mock-input.json (original, unchanged)

2\. copied to work/working-copy.json (working copy)

3\. work/explore.py reads the working copy and records facts about the data

4\. work/validate.py checks a JSON file against rules R1-R8 in the spec

5\. results are saved as output/report-<name>.json and as logs in evidence/



Summary of changes to the original: none. input/mock-input.json was not modified.

The synthetic test files are modified copies of the working copy, created by

work/make\_test\_files.py.



\## 5. How to reproduce

Run all commands from the project folder.

```

python --version

python work\\explore.py

python work\\make\_test\_files.py

python work\\validate.py input\\mock-input.json

python work\\validate.py evidence\\synthetic-empty-input.json

python work\\validate.py evidence\\synthetic-violation.json

python work\\validate.py evidence\\synthetic-missing-field.json

python work\\validate.py evidence\\synthetic-duplicate-id.json

```

Each validate command prints a summary and saves a report in output/.

It prints RESULT: ACCEPTED when the file is fully valid and RESULT: NOT ACCEPTED otherwise.



\## 6. Validation results

| Test | Case | Result |

|---|---|---|

| T01 | Normal input (mock-input.json) | PASS: 24 valid, 0 rejected |

| T02 | Empty input | PASS: R8 file error, no crash |

| T03 | Constraint violation | PASS: SAMPLE-0003 (R4) and SAMPLE-0005 (R5) rejected |

| T04 | Missing field | PASS: SAMPLE-0007 (R1), value not filled in |

| T05 | Duplicate sample\_id | PASS: SAMPLE-0001 duplicate (R2) rejected |



Expected vs observed results and evidence file names are in

evidence/validation-template.csv. Each PASS is supported by a log in evidence/.



\## 7. Assumptions

\- The task documents mention practice-data.csv; the file provided was

&#x20; mock-input.json (24 records, 6 fields: sample\_id, timestamp, sensor, value,

&#x20; threshold, status), so it was used instead.

\- The data dictionary gives no units. Assumed units: voltage in V, current in A,

&#x20; temperature in degrees Celsius. threshold uses the same unit as value.

\- The valid range 0 to 100 for value and threshold was chosen by me; the

&#x20; reference data (values 6 to 92, thresholds 40 to 60) fits inside it.

\- timestamps are ISO 8601 UTC (YYYY-MM-DDTHH:MM:SSZ).



\## 8. Limitations

\- Data is synthetic; no real sensor behaviour, timing or noise is modelled.

\- Units and the 0 to 100 range are assumptions, not given in the source data.

\- The validator checks format and allowed values only. It does not check that a

&#x20; value is physically realistic for its sensor type (for example 92 as a

&#x20; temperature versus 92 as a current).

\- Tested on Windows only.

\- Five test cases cover each rule category once; not every rule combination is tested.

