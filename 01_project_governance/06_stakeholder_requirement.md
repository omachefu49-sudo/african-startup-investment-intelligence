
# Stakeholder Requirements

## African Startup Funding & Investment Capital Intelligence (2000–2026)

| Document Detail | Description |
|---|---|
| Project ID | ASICI-001 |
| Document | Stakeholder Requirements |
| Version | 1.0 |
| Status | Proposed – To Be Validated |
| Project Period | 2000–2026 |
| Repository | `african-startup-investment-intelligence` |

---

## 1. Purpose

This document translates the interests of identified stakeholders into structured business and analytical requirements.

It establishes what the project should investigate, the information required to address each need, the measures to be produced and the conditions under which a requirement can be considered satisfied.

The requirements will guide:

- Data acquisition and source selection.
- Data modelling and database design.
- Data cleaning and transformation.
- Excel exploratory analysis.
- SQL analytical queries.
- Power BI dashboard development.
- Research findings and recommendations.

These requirements are proposed for an analytical research project. They have not been validated through actual stakeholder interviews.

---

## 2. Requirement Capture Principles

The following principles will guide requirement interpretation and implementation.

1. Every requirement must address an identifiable information need or decision-making problem.
2. Every requirement must be traceable to at least one project objective.
3. Every analytical output must be supported by relevant data.
4. Missing or undisclosed funding amounts must not be treated as zero.
5. Fund fundraising and startup investment transactions must remain separate analytical activities.
6. Investor participation must not be interpreted as an individual capital contribution unless the contribution amount is explicitly disclosed.
7. Historical comparisons must account for differences in source coverage, reporting thresholds and methodology.
8. Requirements that cannot be fully supported by available data must be marked as partially satisfied or infeasible, with an explanation.

---

## 3. Priority Classification

| Priority | Meaning |
|---|---|
| High | Essential to the project's central research objectives and core deliverables. |
| Medium | Important to the quality and depth of the analysis but not essential to the minimum viable deliverable. |
| Low | Useful supplementary analysis that may be implemented if data availability and project capacity permit. |

### Requirement Status

| Status | Meaning |
|---|---|
| Proposed | Identified but not yet validated. |
| Validated | Confirmed against stakeholder or project-owner needs. |
| In Progress | Data acquisition or implementation has commenced. |
| Satisfied | Acceptance criteria have been met. |
| Partially Satisfied | Some criteria are met, but data or methodological limitations remain. |
| Not Feasible | Available evidence cannot support the requirement reliably. |

---

## 4. Stakeholder Requirements Matrix

### 4.1 Venture Capital Firms

**Business interest:** Identify attractive investment markets, sectors and opportunities across Africa.

#### SR-001: Country-Level Investment Intelligence

| Attribute | Description |
|---|---|
| Requirement ID | SR-001 |
| Stakeholder | Venture Capital Firms |
| Requirement | Identify African countries attracting the highest levels of startup investment and transaction activity. |
| Business Need | Support geographical market assessment and investment opportunity identification. |
| Priority | High |
| Linked Objective | Geographic Distribution |
| Analytical Question | Which African countries attract the greatest volume and value of startup investment? |
| Required Data | Country, transaction date, funding amount, currency, company, transaction identifier. |
| Measures | Total disclosed funding, deal count, country funding share, median deal size. |
| Expected Output | Country rankings, geographical comparisons and investment distribution dashboard. |
| Acceptance Criteria | Country attribution is consistently defined; unknown locations are identified; funding totals are calculated without duplicating transactions. |
| Feasibility | Dependent on country-level source coverage. |
| Status | Proposed |

#### SR-002: Sectoral Investment Intelligence

| Attribute | Description |
|---|---|
| Requirement ID | SR-002 |
| Stakeholder | Venture Capital Firms |
| Requirement | Identify sectors attracting the greatest investment and examine how sectoral allocation changes over time. |
| Business Need | Help investors identify active sectors and changing investment interests. |
| Priority | High |
| Linked Objective | Sectoral Allocation |
| Analytical Question | Which sectors attract the most capital, and how have their investment patterns changed over time? |
| Required Data | Company, sector, funding amount, transaction date, funding stage. |
| Measures | Funding by sector, deal count, sector funding share, median ticket size and annual growth. |
| Expected Output | Sector rankings, historical trends and sectoral allocation dashboard. |
| Acceptance Criteria | Sector classifications are standardised; unclassified companies remain identifiable; sector comparisons disclose relevant coverage limitations. |
| Feasibility | Dependent on company classification quality. |
| Status | Proposed |

#### SR-003: Funding Stage and Ticket-Size Intelligence

| Attribute | Description |
|---|---|
| Requirement ID | SR-003 |
| Stakeholder | Venture Capital Firms |
| Requirement | Examine investment activity and transaction sizes across startup funding stages. |
| Business Need | Understand where capital is being deployed along the startup financing lifecycle. |
| Priority | High |
| Linked Objective | Funding Stage Analysis |
| Analytical Question | How is capital distributed across pre-seed, seed, Series A, Series B and later-stage financing? |
| Required Data | Funding stage, transaction amount, company, country, sector, transaction date. |
| Measures | Funding by stage, deal count, median ticket size, stage share and country-stage distribution. |
| Expected Output | Funding-stage comparison and ticket-size analysis. |
| Acceptance Criteria | Different source labels are mapped consistently; unknown stages are retained as unknown; stage and financing instrument are not confused. |
| Feasibility | Dependent on funding-stage disclosure. |
| Status | Proposed |

---

### 4.2 Fund Managers

**Business interest:** Understand capital formation, deployment patterns and historical allocation.

#### SR-004: Capital Formation and Deployment Analysis

| Attribute | Description |
|---|---|
| Requirement ID | SR-004 |
| Stakeholder | Fund Managers |
| Requirement | Examine historical venture capital fundraising separately from capital deployed into startups. |
| Business Need | Distinguish the availability of investment capital from actual startup financing activity. |
| Priority | High |
| Linked Objective | Capital Formation and Deployment |
| Analytical Question | How has capital raised by investment funds evolved compared with capital deployed into African startups? |
| Required Data | Fund name, fund manager, fundraising amount, fundraising date, startup transaction amount, transaction date. |
| Measures | Total fund capital raised, total disclosed startup funding, annual fundraising and deployment trends. |
| Expected Output | Separate capital formation and startup deployment analyses, with a carefully labelled comparison. |
| Acceptance Criteria | Fundraising events and startup financing transactions are stored separately; their totals are not combined or double-counted; reporting periods and currencies are documented. |
| Feasibility | Dependent on historical fund-level fundraising information. |
| Status | Proposed |

#### SR-005: Historical Capital Allocation Analysis

| Attribute | Description |
|---|---|
| Requirement ID | SR-005 |
| Stakeholder | Fund Managers |
| Requirement | Examine the historical allocation of startup investment across African countries and sectors. |
| Business Need | Understand how investment preferences and geographical allocation have evolved. |
| Priority | High |
| Linked Objective | Historical, Geographic and Sectoral Analysis |
| Analytical Question | How has startup investment allocation changed across African countries and sectors over time? |
| Required Data | Country, sector, transaction date, amount, company and funding stage. |
| Measures | Annual funding by country and sector, allocation shares and changes over time. |
| Expected Output | Historical capital allocation analysis. |
| Acceptance Criteria | Comparisons use consistent classification rules; source-specific thresholds and coverage are disclosed; missing observations are not interpreted as zero activity. |
| Feasibility | Dependent on historical transaction coverage. |
| Status | Proposed |

---

### 4.3 Development Finance Institutions

**Business interest:** Understand geographical financing gaps, early-stage capital availability and underserved sectors.

#### SR-006: Geographical Investment Gaps

| Attribute | Description |
|---|---|
| Requirement ID | SR-006 |
| Stakeholder | Development Finance Institutions |
| Requirement | Identify African countries with comparatively low recorded startup investment activity. |
| Business Need | Inform discussions about geographical financing disparities and potential areas for ecosystem support. |
| Priority | High |
| Linked Objective | Geographic Distribution and Capital Concentration |
| Analytical Question | Which countries have relatively low recorded startup investment activity, and how does this vary over time? |
| Required Data | Country, transaction date, deal count, funding amount, population and GDP where available. |
| Measures | Funding by country, deal count, funding per capita and share of continental funding. |
| Expected Output | Geographical investment gap analysis. |
| Acceptance Criteria | Low recorded activity is distinguished from missing data; country coverage is documented; comparisons use appropriate denominators where available. |
| Feasibility | Dependent on country-level data completeness and macroeconomic indicators. |
| Status | Proposed |

#### SR-007: Early-Stage and Sector Financing Patterns

| Attribute | Description |
|---|---|
| Requirement ID | SR-007 |
| Stakeholder | Development Finance Institutions |
| Requirement | Examine the distribution of early-stage startup financing across countries and sectors. |
| Business Need | Understand where early-stage financing is concentrated and where financing information indicates possible gaps. |
| Priority | High |
| Linked Objective | Funding Stage and Sectoral Analysis |
| Analytical Question | How is early-stage capital distributed across African countries and startup sectors? |
| Required Data | Funding stage, country, sector, transaction date and disclosed amount. |
| Measures | Early-stage deal count, disclosed funding, country share and sector share. |
| Expected Output | Early-stage investment distribution analysis. |
| Acceptance Criteria | Early-stage classifications are documented; unknown stages are excluded from stage-specific calculations but reported separately; data gaps are disclosed. |
| Feasibility | Dependent on stage-level reporting. |
| Status | Proposed |

---

### 4.4 Startup Founders

**Business interest:** Understand investor activity, financing preferences and funding patterns.

#### SR-008: Investor Participation Intelligence

| Attribute | Description |
|---|---|
| Requirement ID | SR-008 |
| Stakeholder | Startup Founders |
| Requirement | Identify investors participating in startup financing across different sectors, countries and funding stages. |
| Business Need | Provide an overview of investor participation and investment focus. |
| Priority | Medium |
| Linked Objective | Investor Participation Analysis |
| Analytical Question | Which investors participate most frequently in financing startups across different sectors, countries and stages? |
| Required Data | Investor, company, transaction identifier, sector, country, funding stage and transaction date. |
| Measures | Investor participation count, sector participation, country participation and stage participation. |
| Expected Output | Investor landscape and participation analysis. |
| Acceptance Criteria | Investor identities are standardised; multiple investors in a round are represented without duplicating the round amount; undisclosed contributions are not estimated. |
| Feasibility | Dependent on investor disclosure. |
| Status | Proposed |

#### SR-009: Funding Stage and Ticket-Size Patterns

| Attribute | Description |
|---|---|
| Requirement ID | SR-009 |
| Stakeholder | Startup Founders |
| Requirement | Examine the distribution of disclosed startup financing amounts across funding stages and sectors. |
| Business Need | Provide evidence on observed financing patterns and transaction sizes. |
| Priority | Medium |
| Linked Objective | Funding Stage Analysis |
| Analytical Question | What are the typical disclosed transaction sizes across different funding stages and sectors? |
| Required Data | Funding amount, stage, sector, country and transaction date. |
| Measures | Median transaction size, mean transaction size, deal count and disclosed funding distribution. |
| Expected Output | Funding-stage ticket-size comparison. |
| Acceptance Criteria | Median and average are distinguished; undisclosed amounts are excluded from amount calculations; sample sizes are displayed alongside comparisons. |
| Feasibility | Dependent on disclosed transaction amounts. |
| Status | Proposed |

---

### 4.5 Policymakers and Government Agencies

**Business interest:** Understand the geographical development and distribution of African startup investment.

#### SR-010: Geographical and Regional Disparities

| Attribute | Description |
|---|---|
| Requirement ID | SR-010 |
| Stakeholder | Policymakers |
| Requirement | Compare startup investment activity across African countries and regions. |
| Business Need | Support evidence-based discussions about the geographical distribution of startup capital. |
| Priority | High |
| Linked Objective | Geographic Distribution |
| Analytical Question | How is startup investment distributed across African regions, and which countries account for the largest shares? |
| Required Data | Country, region, funding amount, transaction count, date and population where available. |
| Measures | Regional funding, country share, deal count, funding per capita and concentration ratios. |
| Expected Output | Regional investment comparison and geographical dashboard. |
| Acceptance Criteria | Regional definitions are consistent; country assignments are documented; funding concentration is distinguished from broader economic development. |
| Feasibility | Dependent on country attribution and historical coverage. |
| Status | Proposed |

---

### 4.6 Institutional Investors

**Business interest:** Understand market concentration, investment cycles and the distribution of capital.

#### SR-011: Investment Concentration and Market Cycles

| Attribute | Description |
|---|---|
| Requirement ID | SR-011 |
| Stakeholder | Institutional Investors |
| Requirement | Measure the concentration of startup investment across companies, countries and investors, and examine changes across market periods. |
| Business Need | Understand concentration patterns and the historical distribution of investment activity. |
| Priority | High |
| Linked Objective | Capital Concentration and Historical Analysis |
| Analytical Question | How concentrated is African startup investment, and how have concentration patterns changed over time? |
| Required Data | Company, investor, country, funding amount, transaction date and transaction identifier. |
| Measures | Top 5 and Top 10 funding shares, country concentration, company concentration and Herfindahl-Hirschman Index where suitable. |
| Expected Output | Investment concentration analysis and historical comparisons. |
| Acceptance Criteria | Concentration metrics use clearly defined populations and periods; missing values are handled transparently; investor participation is not mistaken for investor contribution. |
| Feasibility | Dependent on transaction and entity-level coverage. |
| Status | Proposed |

---

### 4.7 Investment Research Analysts

**Business interest:** Produce credible historical analysis, comparable investment indicators and reproducible research.

#### SR-012: Historical Funding Growth and Financing Structure

| Attribute | Description |
|---|---|
| Requirement ID | SR-012 |
| Stakeholder | Investment Research Analysts |
| Requirement | Analyse historical startup funding activity and the distribution of financing instruments. |
| Business Need | Understand how the volume, value and structure of startup financing have evolved. |
| Priority | High |
| Linked Objective | Historical Analysis and Financing Structure |
| Analytical Question | How has startup financing evolved over time, and what proportion of disclosed funding is associated with equity, debt and other financing instruments? |
| Required Data | Transaction date, amount, currency, financing instrument, company, country and sector. |
| Measures | Annual funding, deal count, equity share, debt share, median deal size and year-on-year growth. |
| Expected Output | Historical funding and financing structure report. |
| Acceptance Criteria | Financing instruments are classified consistently; unknown instruments remain identifiable; equity and debt are not combined without clear labelling. |
| Feasibility | Dependent on financing instrument disclosure. |
| Status | Proposed |

#### SR-013: Source Provenance and Methodology Transparency

| Attribute | Description |
|---|---|
| Requirement ID | SR-013 |
| Stakeholder | Investment Research Analysts |
| Requirement | Maintain traceable documentation of data sources, extraction dates, coverage, definitions, transformations and limitations. |
| Business Need | Ensure analytical results are transparent, reproducible and open to review. |
| Priority | High |
| Linked Objective | Data Integration, Quality Assurance and Research Reporting |
| Analytical Question | Can each analytical result be traced to its underlying source records and documented transformation rules? |
| Required Data | Source name, source URL, extraction date, source record identifier, original value, standardised value and transformation history. |
| Measures | Source coverage, missingness, duplicate rate, reconciliation differences and validation results. |
| Expected Output | Source register, data dictionary, quality report and methodology documentation. |
| Acceptance Criteria | Each acquired dataset has provenance documentation; transformations are reproducible; material limitations are disclosed; source restrictions are respected. |
| Feasibility | High where source documentation and records are retained. |
| Status | Proposed |

---

### 4.8 Startup Ecosystem Organisations

**Business interest:** Understand ecosystem development, sectoral opportunities and financing accessibility.

#### SR-014: Underserved Markets and Sectors

| Attribute | Description |
|---|---|
| Requirement ID | SR-014 |
| Stakeholder | Startup Ecosystem Organisations |
| Requirement | Identify sectors and geographical markets with relatively low recorded startup investment activity. |
| Business Need | Support ecosystem research, programme design and investment-readiness initiatives. |
| Priority | Medium |
| Linked Objective | Geographic Distribution, Sectoral Allocation and Capital Concentration |
| Analytical Question | Which sectors and geographical markets receive comparatively low recorded investment, and how has this changed over time? |
| Required Data | Country, region, sector, funding stage, transaction date and funding amount. |
| Measures | Funding share, deal count, sector-country distribution and historic
