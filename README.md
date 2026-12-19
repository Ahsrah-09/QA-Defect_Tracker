# QA-Defect_Tracker
# Auto & Home QA Defect Tracker Dashboard

A Power BI dashboard that tracks test execution and defects for the **Auto** and **Home** insurance application testing. It combines test-case results and defect data into one view so the QA team can see progress, risk and defect trends at a glance.

## Dashboard pages

| Page | Content |
|---|---|
| Auto | Test results and defects for the Auto line |
| Home | Test results and defects for the Home line |
| Auto & Home | Combined view (this README documents it) |

## Transactions covered

Billing · Cancel & Post Cancellation · Endorsement · Quote · Renewal · Search · Validations

A **Transaction** slicer filters every visual on the page by one or more of these.

## What the dashboard shows

### Test execution (KPI cards)

| Metric | Value |
|---|---|
| Total test cases | 384 |
| Total executed | 359 |
| Pass | 349 |
| Fail | 10 |
| Blocked | 25 |
| Not applicable | 125 |
| Completion % | 93.5% (executed / total) |
| Total defects | 96 |

### Visuals

- **Pass / Fail / Blocked share:** pie chart of result percentages for Auto & Home.
- **Test results by status date:** line chart of total, pass, fail, not-applicable and blocked counts over time (DD/MM/YY).
- **Defects as per transaction:** table with test case ID, transaction, test result and defect ID.
- **Bug severity:** bar chart of defect counts by severity (Critical, High, Medium, Low).
- **Defect trend:** count of defect IDs by status date, showing how quickly defects were raised and then reduced.

## Definitions

- **Executed** = Pass + Fail
- **Completion %** = Executed / Total test cases
- **Severity:** Critical = blocks a core flow · High = major function broken · Medium = workaround exists · Low = cosmetic or minor
- **Test result:** Pass, Fail, Blocked, Not Applicable

## Defect log fields

Each defect record carries: defect ID, transaction, linked test case, test result, bug severity, status and status date.

## How to use

1. Open the `.pbix` file in Power BI Desktop.
2. Refresh the data source (the test-case and defect sheets).
3. Use the Transaction slicer to focus on one area.
4. Switch between the Auto, Home and Auto & Home tabs.

## Known issues to verify

- The pie chart's Fail percentage (9.09%) does not match 10 failures out of 384 test cases (about 2.6%). Check the measure's denominator.
- The severity bars add up to 497, but the Total Defect count shows 96. Check whether the severity count is counting duplicate rows from joined tables.

## Tech stack

Power BI (DAX measures, slicers, line, bar and pie visuals) · Excel / CSV test data

## Author

Harsha Lakkireddy
