# Agile Delivery Plan — Where the Money Goes: India Budget FY 2025–26

> **Portfolio simulation:** This is a proposed Jira-style backlog and iterative delivery plan for a data-storytelling project. It does not claim that an actual Jira board or Scrum team was used.

## Product goal
Create a source-grounded Tableau story that helps readers explore Union Government receipts, expenditure, ministry and scheme allocations, outcome indicators and selected state-wise transfers.

## Personas
- **Public-data reader:** understand budget categories without needing to navigate many source documents.
- **Policy/research analyst:** trace visualized values to the relevant official source table.
- **Data visualization reviewer:** inspect definitions, units, fiscal-year basis and chart interpretation.

## Jira-style epics and prioritized backlog

| Epic | Story | Priority |
|---|---|---|
| WMG-EPIC-1 Scope and sources | WMG-101 — As a reader, I want the analysis scope and fiscal-year basis stated so that I understand what the story covers. | High |
| WMG-EPIC-1 Scope and sources | WMG-102 — As a researcher, I want each dashboard page mapped to official source documents so that I can verify figures. | High |
| WMG-EPIC-2 Data preparation | WMG-201 — As an analyst, I want values, units and estimate types standardized so that unlike figures are not compared incorrectly. | High |
| WMG-EPIC-2 Data preparation | WMG-202 — As a reviewer, I want totals reconciled to source tables so that inconsistencies are identified. | High |
| WMG-EPIC-3 Budget exploration | WMG-301 — As a reader, I want receipts and expenditure summarized so that I can understand the broad budget structure. | High |
| WMG-EPIC-3 Budget exploration | WMG-302 — As a reader, I want ministry and scheme allocations compared so that I can explore distribution. | High |
| WMG-EPIC-4 Outcomes and states | WMG-401 — As a policy reader, I want selected outcome indicators shown with context so that I do not confuse outlays with outcomes. | Medium |
| WMG-EPIC-4 Outcomes and states | WMG-402 — As a reader, I want state-wise transfers presented with definitions so that the geographic comparison is meaningful. | Medium |
| WMG-EPIC-5 Story and release | WMG-501 — As a dashboard user, I want clear navigation and explanatory labels so that I can follow the story. | Medium |
| WMG-EPIC-5 Story and release | WMG-502 — As a reviewer, I want screenshots and source notes so that I can inspect the analysis. | Medium |

## Example user story and acceptance criteria

### WMG-102 — Traceable budget figures
**Story:** As a researcher, I want each dashboard page linked to its relevant official source document and table so that I can verify the figures being presented.

**Acceptance criteria**
1. Each page has a source reference identifying the official document and relevant table/page where available.
2. Fiscal year and estimate basis (Actuals, BE or RE) are explicit.
3. Currency units are stated and consistent within each visual.
4. Any derived percentage identifies its numerator and denominator.
5. Unavailable or ambiguous source details are flagged instead of guessed.

### WMG-202 — Reconcile prepared figures
**Story:** As a data reviewer, I want key totals checked against source tables so that preparation or transcription errors are detected.

**Acceptance criteria**
1. Key totals are compared with the corresponding official source totals.
2. Rounding and unit conversions are documented.
3. Differences beyond an agreed tolerance are investigated and recorded.
4. State transfers, scheme outlays and ministry allocations remain distinct categories.
5. The project labels the dashboard as an exploratory visualization, not an official publication.

## Proposed sprint sequence

| Sprint | Goal | Candidate scope |
|---|---|---|
| 1 — Scope and provenance | Define questions and map source documents | WMG-101, WMG-102 |
| 2 — Data quality | Standardize and reconcile source values | WMG-201, WMG-202 |
| 3 — Core budget story | Build receipts, expenditure and allocation views | WMG-301, WMG-302 |
| 4 — Context and handoff | Add outcomes, state views, navigation and evidence | WMG-401, WMG-402, WMG-501, WMG-502 |

## Definition of Done
Every displayed metric has a source and unit; estimate basis is explicit; key totals are reconciled; chart labels and navigation are reviewed; and interpretation limitations are visible.

## Current project caveat
The repository links the Tableau story and official source material, but source extracts and the cleaned workbook are not included. Treat the proposed backlog as planning documentation, not evidence of independently reproduced data preparation.