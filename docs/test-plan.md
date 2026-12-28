# Flu & RSV Hospital Admissions Tracker: Test Plan

- **Product:** Streamlit dashboard of weekly CDC hospital admissions for flu and RSV, by state
- **Based on:** [Requirements and user stories](requirements.md)
- **Test type:** Manual functional and data-accuracy testing
- **Environment:** Chrome on macOS, app run locally with `python -m streamlit run app.py` and also checked on the live deployment

## 1. Scope

**In scope:** every functional requirement (FR-1 to FR-11) and the non-functional requirements for caching and backup (NFR-1, NFR-2).

**Out of scope:** load and performance testing, accessibility testing, mobile browsers, and testing of the Delphi API itself.

## 2. Approach

1. Run each test case below and record Pass or Fail with a short note.
2. Log every failure in section 5 with steps to reproduce.
3. Re-run failed tests after a fix.

**Exit criteria:** all "Must" requirements pass, and no open defect blocks the main screens (map, trends, rising states).

## 3. Test data

- Live data from the Delphi Epidata API (flu and RSV, all states, epiweek 2024-40 onward)
- The saved backup file `flu_rsv_backup.csv` for fallback tests
- Spot-check states: California (large), Vermont (small), Texas (large), Wyoming (small)

## 4. Test cases

| ID | Requirement / story | Steps | Expected result | Result | Notes |
|---|---|---|---|---|---|
| TC-01 | FR-1, US-5 | Open the app with an internet connection. | Data loads. Headline numbers, map and charts appear. No backup warning is shown. | Not run | |
| TC-02 | FR-2 | In the sidebar, switch Disease from Flu to RSV. | Headline numbers, map, season chart and rising-states table update for RSV. | Not run | |
| TC-03 | FR-2, US-1 | Switch Measure between "Per 100k residents" and "Total admissions". | Map colors and color-bar title change. Chart axis labels change to match. | Not run | |
| TC-04 | FR-4, US-1 | Pick an earlier week in the "Week ending" box. | The map updates to that week. Hover on a state shows admissions and per-100k. | Not run | |
| TC-05 | FR-5 | Choose a different state in the sidebar. | The "Flu vs RSV" chart and the season chart retitle and redraw for that state. | Not run | |
| TC-06 | FR-6, US-2 | Look at the season-by-season chart. | One line per season, x axis "Weeks since August 1", current season thicker and red. | Not run | |
| TC-07 | FR-8, US-3 | Read the "Fastest-rising states this week" table. | At most 10 rows, sorted by Change (%) from highest to lowest. | Not run | |
| TC-08 | FR-8, US-3 | For each row in that table, check "Last week". | Every state has at least 5 admissions in "Last week". | Not run | |
| TC-09 | FR-3 | Compare the headline "States rising more than 10%" with the table. | The count is at least the number of table rows with Change above 10%. | Not run | |
| TC-10 | FR-3 | Add up this week's and last week's admissions for one disease across states, using the backup file. Compare the % change in the headline. | The result matches the headline % change to one decimal place. | Not run | |
| TC-11 | FR-7 | Hover over California on the map. Divide its admissions by 39,431,263 and multiply by 100,000. | The per-100k value matches the hover value to one decimal place. | Not run | |
| TC-12 | FR-9, US-4 | Scroll to the bottom of the page. | The footer names the CDC NHSN source, Delphi API, Census 2024 population estimates and the voluntary-reporting note. A caption about late revisions sits under the headline numbers. | Not run | |
| TC-13 | NFR-1 | Reload the page within an hour of the first load. | The page loads without the "Fetching the latest CDC data" spinner. | Not run | |
| TC-14 | FR-10, NFR-2, US-5 | Turn off Wi-Fi, restart the app locally, and open it. | The dashboard loads from the backup file and shows the "Live data is unavailable" warning. | Not run | |
| TC-15 | FR-11, US-5 | Turn off Wi-Fi, temporarily rename `flu_rsv_backup.csv`, restart, and open the app. Rename the file back afterward. | The page shows the "Couldn't reach the Delphi Epidata API" error and stops. | Not run | |

## 5. Defect log

| ID | Test case | Description | Steps to reproduce | Severity | Status |
|---|---|---|---|---|---|
| | | | | | |

## 6. Traceability

| Requirement | Test cases |
|---|---|
| FR-1 | TC-01 |
| FR-2 | TC-02, TC-03 |
| FR-3 | TC-09, TC-10 |
| FR-4 | TC-04 |
| FR-5 | TC-05 |
| FR-6 | TC-06 |
| FR-7 | TC-11 |
| FR-8 | TC-07, TC-08 |
| FR-9 | TC-12 |
| FR-10 | TC-14 |
| FR-11 | TC-15 |
| NFR-1 | TC-13 |
| NFR-2 | TC-14 |
