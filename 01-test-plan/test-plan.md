# Test Plan — Tricentis Vehicle Insurance (Automobile quote)

## 1. Objective
Check that a user can complete the multi-step vehicle insurance quote in the Tricentis sample application, and that the form validations and business rules behave as expected. Document the results in a reproducible way.

## 2. Application under test
- URL: https://sampleapp.tricentis.com/101/app.php
- Public demo application by Tricentis, built to be tested.
- Flow: Automobile quote, 5 tabs: Enter Vehicle Data, Enter Insurant Data, Enter Product Data, Select Price Option and Send Quote.

## 3. Scope
**In scope**
- Navigation between tabs and the required-field counter
- Field validation and limits in each tab (numeric ranges, dates, names, age, zip code, start date)
- Price option selection and quote submission (e-mail, username, password, confirmation)

**Out of scope**
- Other insurance types (Truck, Motorcycle, Camper)
- Performance, security and accessibility testing
- Browsers other than Chrome and mobile devices
- Test automation (planned as a separate portfolio project)

## 4. Test design techniques
- Equivalence partitioning (valid and invalid values per field)
- Boundary value analysis (Engine Performance 1 and 2000, List Price 500 and 100000, age 18 and 70)
- Positive and negative scenarios
- Exploratory testing across the whole flow

## 5. Test environment
| Item | Value |
|---|---|
| Browser | Google Chrome (latest, desktop) |
| Resolution | 1920x1080 |
| Test data | Created for each run; no real personal data |

## 6. Approach
1. Write test cases (`02-test-cases/`) with preconditions, steps and expected result.
2. Execute them manually and record the actual result and the status (Pass, Fail, Blocked, Not Executed).
3. Report each confirmed failure as a bug (`03-bug-reports/`) with steps, expected vs. actual result, severity, priority and a screenshot.
4. Keep screenshots in `04-evidences/`, named after the test case or bug ID.
5. Reproduce anything doubtful before confirming it. Behavior that looks intentional is logged as an observation or enhancement, not as a defect.

## 7. Severity and priority
| Severity | Meaning |
|---|---|
| Critical | Blocks the main flow (the quote cannot be completed) |
| High | A major feature fails or the user cannot move to the next step |
| Medium | A validation or rule is wrong, with a workaround |
| Low | Cosmetic issue or minor inconvenience |

Priority (High, Medium, Low) says how soon it should be fixed and may differ from severity.

## 8. Entry and exit criteria
- Entry: application reachable, test cases written.
- Exit: all test cases executed, every failure reported with evidence, summary dashboard updated.

## 9. Deliverables
Test plan, test cases, bug reports, evidence, summary spreadsheet (`docs/Insurance_Test_Summary.xlsx`) and README.

## 10. Risks and assumptions
- The sample application is a public demo and may change without notice, so results are valid for the date of execution.
- The expected messages in the test cases are based on the validation rules shown by the application; the exact text is recorded during execution.
