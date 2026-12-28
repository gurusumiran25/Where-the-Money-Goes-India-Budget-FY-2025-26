# Where the Money Goes: India Budget FY 2025–26

An interactive Tableau story exploring the Union Government's FY 2025–26 budget across receipts, expenditure, ministry and scheme allocations, outcome-budget indicators, and state-wise transfers.

[**Explore the interactive Tableau dashboard**](https://public.tableau.com/views/WheretheMoneyGoesIndiasBudgetFY202526InteractiveDashboard/Page1WheretheMoneyGoesReceiptBudgetFY202526) · [View repository](https://github.com/gurusumiran25/Where-the-Money-Goes-India-Budget-FY-2025-26)

## Executive overview

This project turns selected Union Budget tables into interactive views intended to help readers explore where government receipts come from and how expenditure and allocations are distributed. It is an exploratory visualization, not an official Government of India publication or an independent fiscal analysis.

## Questions explored

- What are the major components of Union Government receipts?
- How is expenditure presented across major budget categories?
- How do ministry and scheme allocations compare?
- What output and outcome indicators are associated with selected schemes?
- How are selected allocations or transfers distributed across states?

## Dashboard pages

1. Receipt budget overview
2. Expenditure budget overview
3. Ministry allocations
4. Outcome-budget indicators
5. Top government schemes by outlay
6. State-wise allocation
7. Top 5 States by Allocation

## Official source material

The primary reference is the Ministry of Finance's official **Union Budget 2025–26** portal:

- [India Union Budget 2025–26 — Ministry of Finance](https://www.indiabudget.gov.in/budget2025-26/)
- [Key to Budget Documents 2025](https://www.indiabudget.gov.in/budget2025-26/doc/Key_to_Budget_Document_2025.pdf) — explains the purpose and coverage of the official budget documents.
- [Budget at a Glance 2025–26](https://indiabudget.gov.in/budget2025-26/doc/Budget_at_Glance/bag1.pdf) — summary tables for receipts, expenditure, and related fiscal indicators.

The official portal also hosts the Receipt Budget, Expenditure Budget, Expenditure Profile, and Output Outcome Framework for Schemes. Use the relevant underlying document for each dashboard view rather than treating one summary table as the source for every metric.

## Dashboard screenshots

### 1. Receipt budget overview
![Receipt budget overview](https://github.com/user-attachments/assets/869edcd1-c777-44e6-8783-7cf7a3934bf7)

### 2. Expenditure budget overview
![Expenditure budget overview](https://github.com/user-attachments/assets/91d16ece-2561-49c7-bc97-73f3ea767125)

### 3. Ministry allocations
![Ministry allocations](https://github.com/user-attachments/assets/92f15b0d-4c2e-4ba4-a126-49661d9b4b46)

### 4. Outcome-budget indicators
![Outcome-budget indicators](https://github.com/user-attachments/assets/8d778085-bd12-4ca5-a412-96800fc4068b)

### 5. Scheme outlays
![Scheme outlays](https://github.com/user-attachments/assets/3c96bc38-4d8b-4346-95ae-fe2dbfba1a4a)

### 6. State-wise allocation
![State-wise allocation](https://github.com/user-attachments/assets/fc517eb3-6283-43e5-ab78-e7ebdf35d0ab)

### 7. Top 5 States by Allocation
Open the interactive Tableau story and select **Page 7** to explore the ranking.

## Tools and workflow

- **Tableau Public** — interactive dashboards, filters, and story navigation
- **Excel** — source-table extraction and preparation
- **Union Budget documents** — official source material

The described workflow includes preparing budget tables, creating calculated fields such as percentage of total, and assembling the views into a Tableau story.

## Interpretation and data-quality notes

- Keep **Actuals**, **Budget Estimates (BE)**, and **Revised Estimates (RE)** distinct. They represent different reporting bases and should not be compared as though they were the same type of figure.
- Check the unit (for example, ₹ crore or ₹ lakh crore), fiscal year, and reporting scope for every chart.
- State-wise transfers, ministry allocations, scheme outlays, and outcome indicators are different concepts. Avoid combining them without clearly explaining the definition and source table.
- The source extracts, cleaned workbook, and transformation steps are not currently included in this repository. Therefore, the published dashboard is not yet independently reproducible from this repo alone.
- Validate each displayed figure against its corresponding official source table before using it in a policy, academic, or professional analysis.

## Recommended next improvements

1. Add the source extracts or a small reproducible sample, with provenance and licensing notes.
2. Include the cleaned workbook and a data dictionary describing each field, unit, year, and budget estimate type.
3. Document the Excel preparation steps and Tableau calculated fields.
4. Add a figure-level source map linking each dashboard page to its exact official document and table/page.
5. Add reconciliation checks for totals and state/ministry rankings.

## Agile delivery and user stories

See the [Jira-style Agile delivery plan](docs/AGILE_DELIVERY_PLAN.md) for the product goal, personas, prioritized epics, user stories, acceptance criteria, proposed sprint sequence and Definition of Done. This is portfolio planning documentation, not a claim of historical Jira usage or completed Scrum ceremonies.

## Data, licensing, and third-party assets

This repository does not claim ownership of third-party datasets, source documents, trademarks, images, fonts, or other external materials. Any such material remains subject to its original owner's license and usage terms. The dashboard and documentation are portfolio work; their publication does not grant permission to redistribute underlying source data or third-party assets. Where source-data provenance or permissions are not documented in this repository, treat them as unverified and do not assume unrestricted reuse.
