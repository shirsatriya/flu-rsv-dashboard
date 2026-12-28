# Flu & RSV Hospital Admissions Tracker: Requirements and User Stories

- **Status:** Written after the build, to document what the product does and how each requirement is checked.
- **Product:** Live Streamlit dashboard of weekly confirmed hospital admissions for influenza and RSV, by state.
- **Data source:** CDC National Healthcare Safety Network (NHSN), retrieved through the Delphi Epidata API at Carnegie Mellon University.

---

## 1. Purpose

Hospital admissions for flu and RSV rise and fall by season and by state. The CDC publishes the data, but it is not easy for a non-technical reader to compare states, compare seasons, or see which states are rising fastest. This tracker puts the weekly data on one page, with plain-language notes on what the data can and cannot say.

## 2. Intended users

| User | What they want to do |
|---|---|
| Public health analyst | See which states are rising fastest this week, and compare this season with earlier ones |
| Hospital operations planner | Check admission trends in a state to prepare for demand |
| General reader or journalist | Understand the current picture without reading raw CDC files |

These are intended users used to shape the requirements. They are not interview participants.

## 3. Scope

**In scope**
- Weekly confirmed admissions for flu and RSV for 50 states, DC and Puerto Rico, from fall 2024 onward
- Headline numbers, a state map, a flu vs RSV comparison, a season-by-season comparison, and per-100k rates
- A table of the fastest-rising states, with a minimum-count rule
- Notes on data sources and limitations on the page
- Automatic refresh from the API, with a fallback when the API is unavailable

**Out of scope**
- Forecasting future admissions
- County-level or hospital-level detail
- User accounts, alerts or data export
- Medical advice

## 4. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-1 | The dashboard shall load weekly confirmed flu and RSV hospital admissions for every state from the Delphi Epidata API, starting with epiweek 2024-40. | Must |
| FR-2 | The dashboard shall let the user choose the disease (Flu or RSV), the measure (per 100k residents or total admissions) and the state for trend charts. | Must |
| FR-3 | The dashboard shall show headline numbers: US admissions for the latest week with the percent change from the prior week, the number of states rising more than 10%, and the season peak so far with its date. | Must |
| FR-4 | The dashboard shall show a US state map for a selectable week, colored by the chosen measure, with admissions and per-100k values on hover. | Must |
| FR-5 | The dashboard shall chart flu against RSV over time for the selected state. | Should |
| FR-6 | The dashboard shall compare seasons for the selected disease and state, aligned by weeks since August 1, with the current season highlighted. | Must |
| FR-7 | The dashboard shall calculate per-100k rates from approximate 2024 US Census Bureau population estimates. | Must |
| FR-8 | The dashboard shall list the 10 fastest-rising states by weekly percent change, counting only states with at least 5 admissions in the prior week. | Should |
| FR-9 | The dashboard shall state the data source, the population source, and the main limitations on the page. | Must |
| FR-10 | The dashboard shall show a warning when it is displaying the saved backup instead of live data. | Should |
| FR-11 | The dashboard shall show an error message and stop if neither the API nor the backup file is available. | Should |
| FR-12 | The dashboard shall show the week ending of the newest data, and a warning with the data's age in days when that week is more than 21 days old. | Should |

## 5. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-1 | Data is cached for one hour, so repeat visits do not call the API each time. |
| NFR-2 | If the API call fails, the dashboard still loads using the saved backup file (`flu_rsv_backup.csv`). |
| NFR-3 | The dashboard is publicly accessible in a web browser with no sign-in. |
| NFR-4 | Source code and documentation are kept in a public GitHub repository. |

## 6. User stories and acceptance criteria

**US-1 (FR-2, FR-4, FR-7).** As a public health analyst, I want to see admissions by state on a map, so that I can spot where the burden is highest.
- Given the dashboard is open, when I choose a week, then the map colors each state by its admissions for that week.
- Given I switch the measure to per 100k residents, then the map recolors so large and small states can be compared fairly.

**US-2 (FR-6).** As an analyst, I want to compare this season with earlier ones for one state, so that I can tell whether this season is unusual.
- Given I select a state and a disease, then I see one line per season, aligned by weeks since August 1, with the current season highlighted.
- Only seasons from 2024-25 onward appear, because the data starts in fall 2024.

**US-3 (FR-3, FR-8).** As a hospital planner, I want to see which states are rising fastest, so that I can check whether my region is next.
- Given the latest data is loaded, then I see the 10 states with the largest weekly percent increase.
- Given a state had fewer than 5 admissions in the prior week, then it is left out, so tiny numbers do not dominate the list.
- Given no state qualifies, then the page says so instead of showing an empty table.

**US-4 (FR-9).** As a general reader, I want to know where the numbers come from and what they miss, so that I do not misread them.
- Given I scroll to the bottom, then I see the data source, the population source, and a note that admissions before November 2024 were reported voluntarily and RSV counts from that period are much less complete.
- Given I look at the headline numbers, then I see a note that the latest week is often revised upward as late reports arrive.

**US-5 (FR-1, FR-10, FR-11, NFR-1, NFR-2).** As any user, I want the dashboard to work even when the live data feed is down, so that the page is not blank.
- Given the API call fails, when the page loads, then the dashboard shows the saved backup data and a warning that it is not live.
- Given the API and the backup file are both unavailable, then the page shows a clear error message.
- Given the API is working, then data is refreshed at most once per hour.

## 7. Data requirements and known limitations

| Item | Detail |
|---|---|
| Granularity | Weekly, by state (50 states, DC and Puerto Rico) |
| History | Starts with epiweek 2024-40, so only seasons from 2024-25 appear |
| Seasons | A season runs from August through July (for example 2025-26) |
| US total | The "US" figure is the sum of the states, DC and Puerto Rico shown |
| Reporting lag | The latest week is often revised upward as late hospital reports arrive |
| Voluntary reporting | Admissions before November 2024 were reported voluntarily, and RSV counts from that period are much less complete |
| Population | Per-100k rates use approximate 2024 Census Bureau estimates stored in the code |

## 8. Assumptions and risks

- The API keeps the same signal names and fields. **Mitigation:** the backup file keeps the page working if it does not.
- Readers may treat the latest week as final. **Mitigation:** the revision note on the page.
- Small states have small counts, so percent changes can swing sharply. **Mitigation:** the 5-admission minimum in the rising-states table.
- The source feed can stop updating. **Mitigation:** the "Data through" line and the stale-data warning (FR-12).
- The backup file goes stale over time. **Mitigation:** the on-page warning tells users when it is in use.

## 9. Traceability

| User story | Requirements covered |
|---|---|
| US-1 | FR-2, FR-4, FR-7 |
| US-2 | FR-6 |
| US-3 | FR-3, FR-8 |
| US-4 | FR-9, FR-12 |
| US-5 | FR-1, FR-10, FR-11, NFR-1, NFR-2 |
