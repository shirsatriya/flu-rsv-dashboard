# Flu & RSV Hospital Admissions Tracker: Requirements and User Stories

**Status:** Written after the build, to document what the product must do and how each requirement is checked.


**Product:** Live Streamlit dashboard of CDC weekly hospital admissions for influenza and RSV, by state.


**Data source:** CDC hospital admissions data, retrieved through the Delphi Epidata API.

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
- Weekly hospital admissions for flu and RSV, by state
- State map, season-over-season comparison, and per-100k rates
- A flag for the fastest-rising states
- A plain-language explanation of data sources, methods and limitations
- Automatic refresh from the API, with a fallback when the API is unavailable

**Out of scope**
- Forecasting future admissions
- County-level or hospital-level detail
- User accounts, alerts or data export
- Medical advice

## 4. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-1 | The dashboard shall load weekly CDC hospital admissions for flu and RSV through the Delphi Epidata API. | Must |
| FR-2 | The dashboard shall show a state map of admissions for the selected week. | Must |
| FR-3 | The dashboard shall compare the current season with earlier seasons for a selected state. | Must |
| FR-4 | The dashboard shall show admissions per 100,000 residents so that states of different sizes can be compared. | Must |
| FR-5 | The dashboard shall flag the states with the fastest-rising admissions. | Should |
| FR-6 | The dashboard shall explain data sources, methods and limitations in language a non-technical reader can follow. | Must |
| FR-7 | The dashboard shall tell the user when the data shown comes from the saved backup file instead of the live API. | Should |

## 5. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-1 | Data is cached and refreshed hourly, so repeat visits do not call the API each time. |
| NFR-2 | If the API is unavailable, the dashboard still loads using a saved backup file. |
| NFR-3 | The dashboard is publicly accessible in a web browser with no sign-in. |
| NFR-4 | Source code and documentation are kept in a public GitHub repository. |

## 6. User stories and acceptance criteria

**US-1 (FR-2, FR-4).** As a public health analyst, I want to see admissions by state on a map, so that I can spot where the burden is highest.
- Given the dashboard is open, when I choose a week, then the map colors each state by its admissions for that week.
- Given I switch to per-100k rates, then the map recolors so large and small states can be compared fairly.

**US-2 (FR-3).** As an analyst, I want to compare this season with earlier ones for one state, so that I can tell whether this season is unusual.
- Given I select a state, when the comparison loads, then I see this season's weekly line alongside earlier seasons.

**US-3 (FR-5).** As a hospital planner, I want to see which states are rising fastest, so that I can check whether my region is next.
- Given the latest data is loaded, then the fastest-rising states are listed or highlighted.
- Given a state has very low counts, then the interface does not present a small change as a large trend without context.

**US-4 (FR-6).** As a general reader, I want a plain-language explanation of the data, so that I do not misread it.
- Given I open the "About this data" section, then I see the data source, how rates are calculated, and the main limitations.
- The limitations section covers reporting lag, late revisions to earlier weeks, and gaps from voluntary reporting.

**US-5 (FR-1, FR-7, NFR-1, NFR-2).** As any user, I want the dashboard to work even when the live data feed is down, so that the page is not blank.
- Given the API call fails, when the page loads, then the dashboard shows the saved backup data and states that it is not live.
- Given the API is working, then data is refreshed at most once per hour.

## 7. Data requirements and known limitations

| Item | Detail |
|---|---|
| Granularity | Weekly, by state |
| Reporting lag | The latest week is often incomplete and may change |
| Revisions | Earlier weeks can be revised after first publication |
| Coverage | Reporting is voluntary in some periods and places, so counts can be understated |
| Rates | Per-100k rates depend on the population figures used |

## 8. Assumptions and risks

- The API continues to provide the same fields. **Mitigation:** the backup file keeps the page working if it does not.
- Readers may treat the latest week as final. **Mitigation:** the limitations section and clear labeling.
- Small states have small counts, so rates can swing sharply. **Mitigation:** context notes next to the rising-states flag.

## 9. Traceability

| User story | Requirements covered |
|---|---|
| US-1 | FR-2, FR-4 |
| US-2 | FR-3 |
| US-3 | FR-5 |
| US-4 | FR-6 |
| US-5 | FR-1, FR-7, NFR-1, NFR-2 |
