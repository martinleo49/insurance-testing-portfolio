# Vehicle Insurance Quote Testing — Tricentis Sample App

Manual and functional testing of a multi-step vehicle insurance quote, with focus on form validation and business rules (equivalence partitioning and boundary values). The goal is to show a complete QA workflow: planning, test design, execution, bug reporting and metrics.

- **Application:** https://sampleapp.tricentis.com/101/app.php
- **Environment:** Google Chrome (desktop, 1920x1080)
- **Flow tested:** Automobile quote, 5 tabs

## What was tested
- Navigation between tabs and the required-field counter
- Enter Vehicle Data: Engine Performance, Date of Manufacture, List Price limits
- Enter Insurant Data: name characters, age range (18 to 70), zip code
- Enter Product Data: start date rules and coverage options
- Select Price Option: the four plans (Silver, Gold, Platinum, Ultimate)
- Send Quote: e-mail, password and confirmation

## Results summary
| Item | Value |
|---|---|
| Test cases | 22 (3 boundary, 8 positive, 11 negative) |
| Executed: pass / fail | 20 / 2 (all 22 executed) |
| Confirmed defects | 2 (both Medium) |
| Other findings | BUG-03 (observation: a date of manufacture of 01/01/1900 is accepted, no lower limit) |

![Dashboard](docs/dashboard.png)

The two defects: an insurant aged exactly 70 is rejected even though the message says "between 18 and 70" (BUG-02), and Next » advances through the tabs with required fields empty (BUG-01). The price table, which is the heart of the flow, loads normally with valid data, and the quote is sent successfully (TC-11, TC-12 and TC-19).

**Why BUG-01 is Medium:** the form advances without validating required fields, so the price table never loads and the quote cannot be sent from that path. The user can work around it by going back and filling the fields.

## Repository structure
```
01-test-plan/      Test plan: scope, techniques, environment, criteria
02-test-cases/     test-cases.csv (TC-01 to TC-22)
03-bug-reports/    bug-tracker.csv
04-evidences/      Screenshots named after the test case or bug ID
docs/              Insurance_Test_Summary.xlsx
```

## Spreadsheet
`docs/Insurance_Test_Summary.xlsx` has four tabs:
- **Dashboard:** indicators and charts by severity and by test status
- **Bug Tracker:** filterable table of all findings with severity, priority and status
- **Test Cases:** preconditions, steps, expected and actual result, status and linked bug
- **Bug reports:** one vertical block per bug (Category / Label / Value)

## Skills shown
Test planning, equivalence partitioning, boundary value analysis, negative testing, bug reporting, severity and priority analysis, evidence handling and test metrics.

## Next steps
- Test automation of the quote flow
