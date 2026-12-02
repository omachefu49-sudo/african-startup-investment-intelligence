
# Assumptions and Limitations Register

## African Startup Funding & Investment Capital Intelligence (2000–2026)

| Document Detail | Description |
|---|---|
| Project ID | ASICI-001 |
| Document | Assumptions and Limitations Register |
| Version | 1.0 |
| Status | Proposed – To Be Validated |
| Project Period | 2000–2026 |
| Repository | `african-startup-investment-intelligence` |

---

## 1. Purpose

This document establishes the assumptions, constraints, methodological limitations and analytical risks that may affect the accuracy, completeness and interpretation of the African Startup Funding & Investment Capital Intelligence project.

The project combines historical and contemporary investment information from multiple sources. These sources may differ in their reporting methodologies, transaction definitions, geographical coverage, funding thresholds and levels of detail.

Without clearly documented assumptions and limitations, combining these datasets could produce misleading funding totals, inaccurate historical comparisons and unsupported conclusions.

This register will therefore guide:

- Data source selection.
- Data acquisition.
- Data cleaning and standardisation.
- Entity resolution.
- Data integration.
- Financial calculations.
- Statistical analysis.
- Dashboard interpretation.
- Research reporting.

The register will be updated as actual datasets are examined.

---

# 2. General Project Assumptions

The following assumptions establish the initial analytical framework.

| ID | Assumption | Explanation | Validation Approach | Status |
|---|---|---|---|---|
| ASM-001 | Available records can provide a meaningful view of African startup financing activity. | The project assumes that a combination of transaction records, historical reports and company announcements can support a useful historical analysis. | Assess source coverage, completeness and overlap. | To Validate |
| ASM-002 | Startup financing transactions can be distinguished from other forms of private capital investment. | Not every private equity, corporate investment or business acquisition qualifies as startup financing. | Define inclusion rules and examine transaction descriptions. | To Validate |
| ASM-003 | Country-level analysis is possible for a meaningful proportion of records. | Country attribution may be based on headquarters, incorporation or operating location. | Profile geographical fields and document the selected classification. | To Validate |
| ASM-004 | Startup sectors can be standardised into a manageable classification framework. | Different sources may classify the same company differently. | Develop a sector mapping and review ambiguous cases. | To Validate |
| ASM-005 | Funding stages can be standardised across source taxonomies. | Sources may use different names for similar funding stages. | Develop a stage mapping and retain original labels. | To Validate |
| ASM-006 | Funding amounts can be converted into a common analytical currency. | Original currencies may differ across transactions. | Establish exchange-rate sources and conversion conventions. | To Validate |
| ASM-007 | Funding activity can be examined across historical periods. | Historical data may be less detailed than modern transaction records. | Classify evidence by source type and historical coverage. | To Validate |
| ASM-008 | Fundraising and startup deployment can be analysed as separate activities. | Fundraising records and startup investment records represent different economic events. | Maintain separate datasets and fact tables. | Accepted as a project rule |
| ASM-009 | Source records can be linked to their original references. | Traceability is necessary for research reproducibility. | Retain source URLs, identifiers and extraction dates. | To Validate |
| ASM-010 | The 2026 reporting period will be partial unless complete year-end data is available. | The project is being developed during 2026. | Record the actual data cut-off date and label the period accordingly. | Accepted as a project rule |

---

# 3. Data-Related Limitations

## 3.1 Historical Data Availability

**ID:** LIM-001

### Limitation

Detailed startup financing records may not be consistently available for the entire 2000–2026 period.

Modern startup funding databases may provide transaction-level information for recent years, while earlier periods may be represented through annual reports, historical studies and aggregate investment figures.

### Potential Impact

- Incomplete historical transaction records.
- Underrepresentation of early ecosystem activity.
- Inconsistent annual funding totals.
- Reduced comparability between historical periods.
- Potential overemphasis on recent investment activity.

### Mitigation

1. Search for historical reports and archived investment studies.
2. Identify the exact coverage period of every source.
3. Separate transaction-level data from aggregate historical figures.
4. Create a source coverage matrix.
5. Avoid presenting incomplete records as a complete historical census.
6. Clearly label reconstructed or aggregate observations.

### Reporting Rule

The project must distinguish between recorded activity and actual total market activity.

---

## 3.2 Undisclosed Funding Amounts

**ID:** LIM-002

### Limitation

Some startup funding transactions are publicly announced without disclosing their financial value.

### Potential Impact

- Understatement of total recorded funding.
- Distorted average transaction sizes.
- Incomplete sector and country comparisons.
- Differences between deal-count trends and funding-value trends.

### Mitigation

- Retain transactions with undisclosed amounts.
- Store the transaction amount as NULL when unknown.
- Separate disclosed and undisclosed transaction counts.
- Calculate funding totals using disclosed amounts only.
- Report the proportion of transactions with disclosed values.

### Reporting Rule

An undisclosed funding amount must never be treated as zero.

---

## 3.3 Different Source Reporting Thresholds

**ID:** LIM-003

### Limitation

Investment databases and annual reports may include transactions only above specified minimum funding thresholds.

For example, one source may include transactions above $100,000, while another may apply a $200,000 threshold.

These figures are illustrative of possible methodological differences; actual source thresholds must be verified.

### Potential Impact

- Smaller transactions may be systematically excluded.
- Deal counts may differ substantially between sources.
- Early-stage investment activity may be underrepresented.
- Source totals may appear inconsistent despite each source following its own methodology.

### Mitigation

- Document the threshold used by every source.
- Retain source-specific inclusion rules.
- Compare sources only after examining their methodologies.
- Avoid combining incompatible totals without reconciliation.
- Identify periods where threshold changes affect comparability.

### Reporting Rule

A funding total must always be interpreted within the reporting threshold and coverage of its source.

---

## 3.4 Duplicate Transactions Across Sources

**ID:** LIM-004

### Limitation

The same funding round may appear in multiple databases, reports and company announcements.

The same transaction may also be recorded under different company names, currencies or announcement dates.

### Potential Impact

- Double counting of funding.
- Inflated deal counts.
- Incorrect company rankings.
- Distorted sector and country totals.

### Mitigation

Develop a transaction-matching framework using:

- Company name.
- Transaction date.
- Funding amount.
- Currency.
- Funding stage.
- Investor names.
- Source references.
- Transaction descriptions.

Potential duplicates should be flagged for review rather than automatically deleted.

### Reporting Rule

One economic funding event should be represented once in the consolidated transaction dataset, with multiple source references retained where applicable.

---

## 3.5 Inconsistent Company and Investor Names

**ID:** LIM-005

### Limitation

Company and investor names may vary across sources because of abbreviations, spelling differences, mergers, rebranding or alternative legal names.

### Potential Impact

- Duplicate company records.
- Incorrect investor participation counts.
- Fragmented company funding histories.
- Incorrect rankings and network relationships.

### Mitigation

- Create standardised entity names.
- Retain original source names.
- Develop unique internal company and investor identifiers.
- Use controlled matching rules.
- Manually review uncertain matches.

### Reporting Rule

Name similarity alone is insufficient to establish that two entities are identical.

---

## 3.6 Missing or Inconsistent Geographical Information

**ID:** LIM-006

### Limitation

A startup may be incorporated in one country, headquartered in another and operate across several African markets.

Sources may record different geographical attributes.

### Potential Impact

- Misclassification of investment destinations.
- Distorted country rankings.
- Inaccurate regional comparisons.
- Incorrect conclusions about geographical capital concentration.

### Mitigation

Maintain separate geographical attributes where available:

- Country of incorporation.
- Headquarters country.
- Primary operating country.
- Other operating markets.
- Source-reported country.
- Selected analytical country.

Document which attribute is used for each analysis.

### Reporting Rule

Headquarters-based analysis must not be described as a complete measurement of operating-market investment distribution.

---

## 3.7 Inconsistent Sector Classifications

**ID:** LIM-007

### Limitation

Different sources may assign different sectors to the same company.

A company may also operate across several industries.

### Potential Impact

- Incorrect sector totals.
- Inconsistent comparisons across sources.
- Double counting where multiple sector labels are used.
- Misleading sector growth trends.

### Mitigation

- Preserve the original source sector.
- Develop a standardised sector taxonomy.
- Assign a primary analytical sector.
- Retain secondary sectors where useful.
- Document ambiguous classifications.

### Reporting Rule

Every sector-level funding calculation must use a consistent classification method.

---

## 3.8 Inconsistent Funding Stage Labels

**ID:** LIM-008

### Limitation

Funding stages may be reported using different terminology across sources.

Examples include:

- Angel.
- Pre-seed.
- Seed.
- Venture round.
- Bridge round.
- Pre-Series A.
- Series A.
- Growth round.

### Potential Impact

- Incorrect stage comparisons.
- Misclassification of transactions.
- Distorted early-stage funding estimates.

### Mitigation

Develop a standardised stage mapping table while retaining the original source label.

### Reporting Rule

Unknown or ambiguous stages must remain distinguishable from known stages.

---

## 3.9 Incomplete Investor Disclosure

**ID:** LIM-009

### Limitation

Some funding announcements identify only selected investors or omit investor names entirely.

Individual investment contributions are rarely disclosed for every participant.

### Potential Impact

- Underrepresentation of investor activity.
- Incomplete co-investment networks.
- Incorrect investor rankings.
- Inability to determine individual investor capital contributions.

### Mitigation

- Maintain a separate investor participation dataset.
- Distinguish disclosed investors from unknown participants.
- Record investor participation without assuming contribution amounts.
- Document investor classification rules.

### Reporting Rule

Investor participation counts must not be presented as individual investor capital deployment.

---

# 4. Financial and Currency Assumptions

## 4.1 Currency Standardisation

**ID:** ASM-011

### Assumption

USD will serve as the primary comparison currency for consolidated investment analysis.

### Explanation

Transactions may be announced in different currencies. A common currency is required for meaningful aggregation.

### Required Treatment

Each transaction should retain:

- Original amount.
- Original currency.
- Standardised USD amount.
- Exchange-rate value.
- Exchange-rate source.
- Conversion date or convention.

### Proposed Conversion Convention

Where the transaction date and original currency are known, use an appropriate exchange rate for that date or a documented consistent period convention.

If the exact transaction date is unavailable, use a documented alternative such as an annual average rate where appropriate.

The choice must be applied consistently and recorded.

---

## 4.2 Inflation Adjustment

**ID:** ASM-012

### Assumption

Nominal USD and inflation-adjusted USD may both be useful for historical analysis.

### Explanation

A funding amount of $10 million in 2005 does not have the same purchasing power as $10 million in 2025.

### Proposed Treatment

Maintain:

1. Nominal USD.
2. Inflation-adjusted USD, where reliable historical data and a defensible adjustment method are available.

### Reporting Rule

Every chart and metric must clearly identify whether it uses nominal or inflation-adjusted amounts.

The selected inflation index, base year and calculation method must be documented.

---

## 4.3 Missing Transaction Amounts

**ID:** ASM-013

### Assumption

Only disclosed and sufficiently verified amounts will be included in funding-value calculations.

### Explanation

Estimated values may be tempting when building complete-looking dashboards, but unsupported estimates can distort results.

### Reporting Rule

Undisclosed amounts remain NULL.

Any independently sourced estimate must be stored separately, clearly identified as estimated and supported by a documented methodology.

---

# 5. Analytical and Methodological Limitations

## 5.1 Mean and Median Distortion

**ID:** LIM-010

### Limitation

Startup funding distributions may be highly skewed because a small number of large transactions can account for a substantial proportion of total capital.

### Potential Impact

Average transaction sizes may not represent the typical funding round.

### Mitigation

Report both:

- Mean transaction size.
- Median transaction size.

Where appropriate, include percentiles and distribution visualisations.

---

## 5.2 Survivorship and Reporting Bias

**ID:** LIM-011

### Limitation

Publicly available funding information may disproportionately represent successful, prominent or highly publicised startups.

Companies that fail, remain small or raise capital privately may be less visible.

### Potential Impact

- Overrepresentation of successful startups.
- Underrepresentation of smaller businesses.
- Distorted interpretation of ecosystem financing accessibility.

### Mitigation

- Compare multiple sources.
- Document source inclusion criteria.
- Identify reporting thresholds.
- Avoid claiming complete coverage of the startup ecosystem.

---

## 5.3 Selection Bias in Historical Comparisons

**ID:** LIM-012

### Limitation

Recent periods may contain more detailed transaction-level data than earlier periods.

### Potential Impact

Apparent growth may partly reflect improvements in data collection and disclosure rather than actual changes in investment activity.

### Mitigation

- Document historical source coverage.
- Use comparable source series where possible.
- Separate aggregate and transaction-level evidence.
- Conduct sensitivity analysis using consistent source subsets.

---

## 5.4 Correlation Versus Causation

**ID:** LIM-013

### Limitation

Relationships between startup funding and macroeconomic indicators do not automatically establish causal effects.

### Potential Impact

The project could make unsupported claims about the effect of inflation, GDP growth, interest rates or exchange rates on venture capital activity.

### Mitigation

Use careful language such as:

- Associated with.
- Coincides with.
- Observed alongside.
- Correlated with.

Causal claims require an appropriate research design and additional evidence.

---

## 5.5 Investor Headquarters Versus Capital Origin

**ID:** LIM-014

### Limitation

An investor's headquarters country does not necessarily represent the original source of the capital invested.

For example, a fund headquartered in Europe may invest capital raised from investors across several regions.

### Potential Impact

Misleading conclusions about the geographical origin of capital entering African startup markets.

### Mitigation

Distinguish:

- Investor headquarters.
- Fund domicile.
- Fund manager location.
- Limited partner geography.
- Ultimate capital origin, where reliably disclosed.

### Reporting Rule

Investor headquarters may be used as a proxy for investor location, but not as definitive evidence of capital origin.

---

## 5.6 Incomplete Capital Deployment Information

**ID:** LIM-015

### Limitation

Public transaction records may not reveal how much of a fund's committed capital has actually been deployed.

### Potential Impact

The project may be unable to establish fund-level deployment rates or investment performance.

### Mitigation

Keep fundraising and startup transaction records separate.

Attempt fund-level reconciliation only where reliable evidence links specific funds to documented investments.

### Reporting Rule

Market-level fundraising and startup investment totals must not be presented as a direct fund deployment ratio.

---

## 5.7 Incomplete Exit Information

**ID:** LIM-016

### Limitation

Startup acquisitions, IPOs and other exit events may not be comprehensively disclosed.

### Potential Impact

The project may be unable to measure the full realised performance of African venture capital investments.

### Mitigation

Treat exits as a separate analytical dataset.

Distinguish disclosed exit events from verified exit values.

Do not infer investor returns from acquisition announcements without ownership and transaction-value information.

---

# 6. Scope and Access Constraints

| ID | Constraint | Potential Impact | Management Approach |
|---|---|---|---|
| CON-001 | Some investment databases may require paid subscriptions. | Limited access to transaction-level data. | Prioritise accessible sources and document unavailable datasets. |
| CON-002 | Some reports may be available only as PDFs. | Manual extraction and additional processing. | Use structured extraction and manual verification. |
| CON-003 | Some source websites may restrict automated extraction. | Limits on scraping and repeatable acquisition. | Respect terms of use and use permitted access methods. |
| CON-004 | Historical source archives may be incomplete. | Reduced historical coverage. | Search alternative archival and institutional sources. |
| CON-005 | Some source datasets may be too large for spreadsheet processing. | Performance and usability issues. | Use Excel for profiling and preparation where suitable, and SQL for larger-scale storage and analysis. |
| CON-006 | Some source records may be commercially licensed. | Restrictions on redistribution. | Publish metadata and source references instead of restricted raw data. |
| CON-007 | The project has a defined learning and delivery timeline. | Limits on the depth of manual historical reconstruction. | Prioritise high-value questions and document deferred work. |

---

# 7. Data Quality Risks and Controls

| Risk ID | Risk | Potential Consequence | Proposed Control |
|---|---|---|---|
| RSK-001 | Duplicate transactions | Inflated funding totals | Duplicate detection and transaction matching |
| RSK-002 | Incorrect currency conversion | Distorted financial comparisons | Exchange-rate validation |
| RSK-003 | Incorrect company matching | Fragmented company histories | Entity resolution |
| RSK-004 | Inconsistent country assignment | Misleading geographic analysis | Geography classification rules |
| RSK-005 | Missing funding amou
