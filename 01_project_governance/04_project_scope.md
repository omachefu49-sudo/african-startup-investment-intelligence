
# Project Scope

## African Startup Funding & Investment Capital Intelligence (2000–2026)

| Project Attribute | Description |
|---|---|
| Project ID | ASICI-001 |
| Document | Project Scope |
| Research Period | 2000–2026 |
| Geographical Coverage | African countries and regions |
| Primary Subject | Startup funding and investment capital |
| Core Tools | Excel, SQL and Power BI |
| Version | 1.0 |
| Status | Initial Scope Definition |

---

## 1. Purpose of the Scope Document

This document establishes the boundaries of the African Startup Funding & Investment Capital Intelligence project.

It defines the geographical coverage, historical period, eligible companies, financing activities, transaction types, analytical dimensions, exclusions and expected outputs.

The purpose is to ensure that data acquisition, preparation, analysis and reporting remain aligned with the project's research objectives.

It also establishes criteria for determining whether a particular company, transaction or dataset qualifies for inclusion.

## 2. Geographical Scope

### 2.1 Primary Coverage

The project covers African countries and their startup investment ecosystems.

The analysis will examine:

- Individual African countries.
- Regional investment patterns.
- Continental investment activity.
- Cross-border investor participation.
- International investors participating in African startup financing.

### 2.2 Company Geography

A startup may have different geographical attributes.

For example, a company may:

- Be incorporated in one African country.
- Have its headquarters in another country.
- Operate in several African markets.
- Receive investment from an international investor.

Where available, the following geographical attributes will be maintained separately:

| Attribute | Definition |
|---|---|
| Country of Incorporation | Country where the company is legally registered |
| Headquarters Country | Country where the company's principal headquarters is located |
| Operating Country | Country where the company conducts business operations |
| Investment Market | Country or market attributed to the investment under the documented methodology |
| Investor Headquarters Country | Country where the participating investor is headquartered |

These attributes must not be treated as interchangeable.

### 2.3 Regional Classification

African countries will be grouped into documented geographical regions.

The proposed regional groupings are:

- Northern Africa.
- Western Africa.
- Eastern Africa.
- Central Africa.
- Southern Africa.

A consistent country-to-region reference table will be maintained.

Regional classifications will follow a documented geographical standard rather than being assigned inconsistently across datasets.

## 3. Historical Scope

### 3.1 Research Period

The intended research period is:

**1 January 2000 – 31 December 2026.**

The actual analytical coverage will depend on the historical availability and reporting cut-off of acquired sources.

### 3.2 Historical Coverage Considerations

The project recognises that historical records may not have equal levels of detail.

The following coverage tiers will guide source evaluation:

| Tier | Period | Expected Evidence Characteristics |
|---|---|---|
| Tier A | 2000–2014 | Historical reports, archival records and reconstructed transactions |
| Tier B | 2015–2018 | Annual funding reports, company announcements and historical databases |
| Tier C | 2019–2026 | More detailed contemporary transaction-level records |

These are provisional research coverage tiers, not guarantees of data completeness.

The actual availability, reliability and granularity of records will be assessed during source evaluation.

### 3.3 Partial-Year Reporting

Where a source does not cover the entire 2026 calendar year, its figures will be identified as partial-year observations.

Partial-year figures must not be compared directly with full-year figures without appropriate qualification.

## 4. Company Inclusion Criteria

### 4.1 Primary Company Population

The primary population consists of startups operating in Africa or with a demonstrable connection to African markets.

The project will prioritise technology-enabled businesses and companies operating in sectors commonly associated with startup investment activity.

Examples include:

- Financial technology.
- Healthcare technology.
- Agricultural technology.
- Educational technology.
- E-commerce.
- Logistics and mobility.
- Energy and cleantech.
- Enterprise software.
- Artificial intelligence.
- Telecommunications.
- Technology-enabled manufacturing.

### 4.2 Company Qualification

A company may qualify when:

1. It has a demonstrable African operational, headquarters or incorporation connection.
2. It meets the project's documented startup or venture-backed business inclusion criteria.
3. Its financing activity is supported by a traceable source.
4. The transaction can be classified sufficiently for the intended analysis.

Company age alone will not automatically determine startup eligibility.

Where company status is ambiguous, the record will be flagged for review rather than automatically included.

### 4.3 Non-Technology Startups

Non-technology startups may be included where reliable and comparable investment records are available.

However, they will be classified separately where necessary to preserve the distinction between technology startup financing and broader startup investment activity.

## 5. Financing Activities Within Scope

### 5.1 Equity Financing

Qualifying equity financing transactions include documented investments in which capital is provided in exchange for an ownership interest or equity-related rights.

Examples:

- Pre-seed equity.
- Seed funding.
- Series A.
- Series B.
- Series C and subsequent rounds.
- Growth equity.
- Other qualifying private equity investments in eligible startups.

### 5.2 Debt Financing

Qualifying startup debt financing may include:

- Venture debt.
- Documented startup loans.
- Other qualifying institutional debt instruments.
- Convertible debt, where sufficiently documented and classified appropriately.

Debt must remain distinguishable from equity financing.

### 5.3 Grants and Non-Dilutive Financing

Grants and other non-dilutive financing may be included as a separate financing category where reliable records exist.

They will not automatically be combined with equity and debt when calculating conventional investment totals.

### 5.4 Angel and Accelerator Investments

Documented investments from angel investors and startup accelerators may be included.

Participation and transaction values must be supported by available evidence.

### 5.5 Capital Formation: Venture Fund Fundraising

Capital raised by venture capital funds and other qualifying investment vehicles is included in the broader research scope.

However, fund fundraising will be maintained as a separate analytical stream from startup funding transactions.

The amount raised by a fund must not be counted as though it were a direct investment received by a startup.

### 5.6 Startup Exits

Startup acquisitions, IPOs and other qualifying exits may be analysed as a separate event category.

Exit values must not be included in startup funding totals.

## 6. Activities Outside Scope

The following activities are excluded from the primary startup funding transaction dataset unless a documented exception is approved.

| Activity | Scope Decision | Reason |
|---|---|---|
| Public stock market purchases | Excluded | Public equity trading is different from startup financing |
| General foreign direct investment | Excluded | Not necessarily investment into qualifying startups |
| Government infrastructure spending | Excluded | Not a startup financing transaction |
| General corporate loans | Excluded unless qualifying | May not represent venture or startup financing |
| Private equity in established corporations | Excluded unless qualifying | Outside the primary startup population |
| Company valuations | Excluded from funding totals | Valuation is not capital raised |
| Merger and acquisition values | Separate analysis | Represents exit or corporate transaction activity |
| Undocumented funding rumours | Excluded | Insufficient verification |
| General donations | Excluded unless qualifying | Not necessarily business financing |
| Undisclosed transaction amounts | Retained as undisclosed | Missing value must not be treated as zero |

## 7. Transaction Inclusion and Classification Rules

Every candidate transaction must be assessed against documented inclusion criteria.

The following fields are proposed for classification:

| Field | Purpose |
|---|---|
| Transaction ID | Unique transaction identifier |
| Company | Startup receiving financing |
| Transaction Date | Date of financing event |
| Funding Stage | Investment stage |
| Funding Type | Equity, debt, grant or other classification |
| Original Amount | Amount reported in source currency |
| Original Currency | Currency of reported amount |
| USD Equivalent | Standardised amount where conversion is possible |
| Country | Documented geographical attribution |
| Sector | Company's principal sector |
| Investor | Participating investor or investors |
| Source | Origin of the reported information |
| Disclosure Status | Disclosed, undisclosed or estimated |
| Verification Status | Verified, partially verified or unverified |

The exact transaction schema will be finalised after source profiling.

### 7.1 Disclosed and Undisclosed Amounts

Transactions with undisclosed amounts may be retained for deal-count analysis.

They will not be assigned zero funding values.

Funding-volume calculations will use eligible disclosed amounts and clearly state their coverage.

### 7.2 Estimated Amounts

Estimated transaction values, where encountered, must be identified separately from officially disclosed amounts.

They will not be silently combined with disclosed figures.

### 7.3 Duplicate Transactions

Potential duplicate records must be identified through transaction attributes such as:

- Company.
- Announcement date.
- Funding stage.
- Investors.
- Transaction amount.
- Source references.

Multiple reports of the same financing event must not automatically be counted as separate transactions.

## 8. Currency and Financial Measurement Scope

### 8.1 Original Currency

Where available, the original reported transaction amount and currency will be preserved.

### 8.2 USD Standardisation

Transactions may be converted into USD using documented exchange-rate conventions.

The conversion method, rate source, applicable date and any assumptions will be recorded.

### 8.3 Inflation Adjustment

Nominal USD values will be retained.

Where suitable historical price-index data exists, inflation-adjusted USD values may also be calculated to improve long-term purchasing-power comparisons.

The base year and adjustment methodology must be documented.

### 8.4 Financial Aggregation

Financial totals must be calculated at the appropriate transaction grain.

Investor participation records must not multiply funding-round amounts during database joins.

## 9. Analytical Dimensions Within Scope

The project will examine the following dimensions:

1. Time and historical periods.
2. Country and geographical region.
3. Startup sector.
4. Funding stage.
5. Financing instrument.
6. Investor identity and type.
7. Company.
8. Transaction size.
9. Currency.
10. Fundraising activity.
11. Startup exits.
12. Selected macroeconomic indicators.

Not every dimension will be available for every source or transaction.

Unknown and unavailable classifications will be retained explicitly rather than invented.

## 10. Data Source Scope

Potential source categories include:

- Startup investment databases.
- Venture capital industry reports.
- Private capital association publications.
- Company funding announcements.
- Investor disclosures.
- Government and institutional publications.
- International economic databases.
- Historical research publications.

Sources will be assessed according to:

- Credibility and traceability.
- Historical coverage.
- Transaction-level detail.
- Reporting methodology.
- Field availability.
- Data accessibility.
- Licensing and publication restrictions.
- Compatibility with the research objectives.

A source will not be included simply because it contains a large number of records.

## 11. Technical Scope

### 11.1 Microsoft Excel

Excel will support:

- Initial data inspection.
- Data profiling.
- Cleaning and standardisation.
- Exploratory analysis.
- PivotTables and summary calculations.
- Documentation of transformation rules.

### 11.2 SQL

SQL will support:

- Relational database design.
- Data loading.
- Data validation.
- Data transformation.
- Multi-table analysis.
- Aggregations and analytical queries.
- Reusable views.

### 11.3 Power BI

Power BI will support:

- Dimensional data modelling.
- DAX measures.
- Interactive investment dashboards.
- Geographical and sectoral analysis.
- Historical trend exploration.
- Concentration and financing structure visualisation.

The exact technical implementation will be determined after data acquisition and profiling.

## 12. Out-of-Scope Technical Activities

The initial project does not require:

- Building a commercial investment database.
- Developing a production-grade financial data platform.
- Predicting startup valuations.
- Forecasting investment returns.
- Making individual investment recommendations.
- Establishing causal relationships without appropriate research designs.
- Collecting private or confidential investor information without authorisation.

Additional capabilities may be considered only where justified by project requirements.

## 13. Scope Limitations

The project recognises the following limitations:

- Uneven historical data coverage.
- Incomplete transaction disclosures.
- Different reporting thresholds across sources.
- Inconsistent sector and stage classifications.
- Limited access to proprietary investment databases.
- Incomplete investor contribution information.
- Currency conversion and inflation methodology differences.
- Potential geographical attribution ambiguity.

These limitations will be documented and reflected in the interpretation of results.

## 14. Scope Change Management

Any significant change to the project's scope must be documented.

A proposed scope change should specify:

1. The requested change.
2. The reason for the change.
3. The objectives affected.
4. The datasets and analytical processes affected.
5. Potential benefits.
6. Potential risks and limitations.
7. Whether the change requires additional tools or resources.

Approved changes must be reflected in the relevant project documentation and changelog.

## 15. Scope Summary

The project will focus on building an evidence-based analytical view of African startup funding and investment capital between 2000 and 2026.

Its primary emphasis will be on qualifying startup financing transactions, supported by a separate analysis of venture capital fund fundraising and other relevant investment ecosystem activities.

The research will cover geographical distribution, sectoral allocation, funding stages, investor participation, financing structures, capital concentration and selected macroeconomic relationships.

The scope is deliberately designed to distinguish economically different capital activities, preserve data provenance and avoid misleading financial aggregation.

---

**Document:** Project Scope

**Project ID:** ASICI-001

**Version:** 1.0

**Status:** Initial Scope Definition
