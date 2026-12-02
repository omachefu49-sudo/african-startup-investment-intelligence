
# Analytical Questions Framework

## African Startup Funding & Investment Capital Intelligence (2000–2026)

| Document Detail | Description |
|---|---|
| Project ID | ASICI-001 |
| Document | Analytical Questions Framework |
| Version | 1.0 |
| Status | Proposed – To Be Validated |
| Project Period | 2000–2026 |
| Repository | `african-startup-investment-intelligence` |

---

## 1. Purpose

This document translates the stakeholder requirements into specific analytical questions that will guide data acquisition, data preparation, exploration, statistical analysis, database querying and dashboard development.

It establishes what the project intends to investigate, why each investigation matters, the information required and the analytical methods that may be applied.

The questions are grouped into eight analytical domains:

1. Historical capital flows.
2. Geographical investment distribution.
3. Sectoral investment allocation.
4. Funding stages and transaction sizes.
5. Investor participation and investment networks.
6. Financing structures.
7. Capital concentration and market resilience.
8. Capital formation versus capital deployment.

Macroeconomic context and data quality will support these domains.

---

## 2. Analytical Approach

The project will follow a question-driven analytical approach.

Each investigation should progress through the following sequence:

1. Define the business or research question.
2. Identify the information required to answer it.
3. Identify potential data sources.
4. Determine the required data granularity.
5. Acquire and profile the data.
6. Clean, standardise and integrate relevant records.
7. Apply appropriate analytical methods.
8. Validate the results.
9. Communicate findings through visualisations and research documentation.

### Important analytical distinctions

The following distinctions must be maintained throughout the project:

- Funding amount is not the same as deal count.
- Average transaction size is not the same as median transaction size.
- Investor participation is not the same as investor contribution.
- Fund fundraising is not the same as startup investment deployment.
- A lack of recorded investment is not proof that no investment occurred.
- Correlation between macroeconomic conditions and funding activity does not establish causation.
- Nominal USD and inflation-adjusted USD are different measures.
- A company's headquarters, country of incorporation and operating markets may differ.

---

# 3. Analytical Domain One: Historical Capital Flows

## Business Context

Historical funding activity provides an overview of how the African startup financing ecosystem has developed.

The objective is to examine the volume, value, frequency and distribution of startup financing transactions over time.

### Primary Analytical Question

**How has capital invested in African startups evolved between 2000 and 2026?**

### Supporting Questions

| ID | Analytical Question | Required Information | Proposed Measures |
|---|---|---|---|
| AQ-001 | How much disclosed capital has been invested in African startups annually? | Transaction date, amount, currency | Annual funding, cumulative funding |
| AQ-002 | How many startup funding transactions occurred each year? | Transaction identifier, date | Annual deal count |
| AQ-003 | Which years recorded the highest and lowest disclosed funding activity? | Annual funding and deal count | Annual ranking |
| AQ-004 | How has average and median transaction size changed over time? | Transaction amount, date | Mean and median ticket size |
| AQ-005 | How quickly has startup funding grown or contracted annually? | Annual funding totals | Year-on-year growth |
| AQ-006 | How has the number of funding transactions changed relative to total funding? | Annual funding and deal count | Deal-count growth, funding growth |
| AQ-007 | How did major global economic periods coincide with changes in African startup investment? | Funding history, macroeconomic indicators | Period comparison and trend analysis |
| AQ-008 | How has cumulative disclosed startup funding evolved across the study period? | Transaction amount and date | Cumulative funding |

### Proposed Analytical Techniques

- Time-series analysis.
- Year-on-year growth calculations.
- Cumulative aggregation.
- Descriptive statistics.
- Mean and median comparison.
- Period-over-period comparison.
- Trend and volatility analysis.

### Proposed Outputs

- Annual funding trend.
- Annual deal activity.
- Average versus median transaction size.
- Funding growth and contraction periods.
- Cumulative disclosed funding.

### Interpretation Considerations

Historical transaction coverage is unlikely to be uniform across 2000–2026.

Earlier periods may rely on archival reports and aggregate figures, while more recent periods may contain transaction-level records.

Consequently, historical comparisons must distinguish between:

- Transaction-level observations.
- Source-reported annual aggregates.
- Reconstructed historical estimates, if independently justified.

These evidence types must not be combined as though they were identical.

---

# 4. Analytical Domain Two: Geographical Investment Distribution

## Business Context

Startup investment may be concentrated in a relatively small number of African markets.

Understanding geographical allocation can reveal the distribution of recorded investment activity and potential financing gaps.

### Primary Analytical Question

**How is startup investment distributed across African countries and regions?**

### Supporting Questions

| ID | Analytical Question | Required Information | Proposed Measures |
|---|---|---|---|
| AQ-009 | Which African countries attract the highest disclosed startup funding? | Country, amount | Country funding ranking |
| AQ-010 | Which countries record the highest number of funding transactions? | Country, transaction ID | Country deal count |
| AQ-011 | What proportion of continental funding is concentrated in the leading investment markets? | Country funding totals | Country funding share |
| AQ-012 | How has geographical investment distribution changed over time? | Country, date, amount | Annual country share |
| AQ-013 | How does investment activity differ across African regions? | Country-to-region mapping, funding data | Regional funding and deal count |
| AQ-014 | Which countries have relatively low recorded startup funding activity? | Country, funding and deal count | Funding ranking and activity measures |
| AQ-015 | How does recorded startup funding compare with population and GDP? | Funding, population, GDP | Funding per capita, funding relative to GDP |
| AQ-016 | How has investment concentration among leading African markets changed over time? | Annual country-level funding | Top-country share and HHI |

### Proposed Analytical Techniques

- Geographic aggregation.
- Ranking and percentage contribution.
- Regional segmentation.
- Per-capita normalisation.
- Funding-to-GDP comparison.
- Concentration analysis.
- Historical comparison.

### Proposed Outputs

- African startup investment map.
- Country funding rankings.
- Regional funding distribution.
- Historical country comparisons.
- Country-level concentration analysis.

### Interpretation Considerations

Geographical classification must be carefully defined.

The project should distinguish between:

- Country of incorporation.
- Headquarters country.
- Primary operating country.
- Countries where a company operates.

A company operating across multiple African countries should not automatically be counted as a separate funded company in every country.

Where the source only identifies headquarters, this must be labelled as a headquarters-based analysis rather than a complete representation of operating-market distribution.

Low recorded funding may reflect weak reporting coverage rather than an absence of investment.

---

# 5. Analytical Domain Three: Sectoral Investment Allocation

## Business Context

Capital allocation across sectors can reveal investor preferences, changes in market interest and the relative financing activity of different industries.

### Primary Analytical Question

**Which sectors attract the most startup investment in Africa, and how has sectoral allocation changed over time?**

### Supporting Questions

| ID | Analytical Question | Required Information | Proposed Measures |
|---|---|---|---|
| AQ-017 | Which sectors receive the highest disclosed startup funding? | Company sector, funding amount | Sector funding ranking |
| AQ-018 | Which sectors record the highest number of funding transactions? | Sector, transaction ID | Sector deal count |
| AQ-019 | What proportion of startup funding is allocated to fintech? | Sector and funding amount | Fintech funding share |
| AQ-020 | How has the share of capital allocated to different sectors changed over time? | Sector, date, amount | Annual sector share |
| AQ-021 | Which sectors have experienced the strongest growth in funding activity? | Historical sector funding | Sector growth rate |
| AQ-022 | How do transaction sizes differ across sectors? | Sector and transaction amount | Mean and median ticket size |
| AQ-023 | How does sectoral funding distribution vary across African countries? | Sector, country, amount | Country-sector funding matrix |
| AQ-024 | How does the financing structure differ across sectors? | Sector, financing instrument, amount | Equity and debt shares by sector |

### Proposed Sector Classification

The initial classification will include:

- Fintech.
- Healthtech.
- Agritech.
- E-commerce.
- Logistics and mobility.
- Edtech.
- Energy and cleantech.
- Enterprise software and SaaS.
- Telecommunications.
- Manufacturing and industrial technology.
- Artificial intelligence and emerging technologies.
- Other / Unclassified.

This classification is provisional and will be refined after examining the actual source taxonomies.

### Proposed Analytical Techniques

- Sector classification and mapping.
- Comparative aggregation.
- Trend analysis.
- Percentage contribution.
- Cross-tabulation.
- Sector-country matrix.
- Transaction-size distribution.

### Proposed Outputs

- Sectoral funding rankings.
- Sector funding trends.
- Sector-country comparisons.
- Sectoral financing structure.
- Sector investment concentration.

### Interpretation Considerations

A company may operate across multiple sectors.

The project must establish whether to assign:

- One primary sector.
- Multiple sector classifications.
- A primary and secondary sector.

Funding totals must not be duplicated simply because a company has multiple sector tags.

---

# 6. Analytical Domain Four: Funding Stages and Transaction Sizes

## Business Context

Startup financing changes as businesses progress from idea validation to growth and expansion.

Analysing financing stages can reveal where recorded capital is concentrated along the startup lifecycle.

### Primary Analytical Question

**How is startup financing distributed across funding stages, and how do transaction sizes vary across those stages?**

### Supporting Questions

| ID | Analytical Question | Required Information | Proposed Measures |
|---|---|---|---|
| AQ-025 | Which funding stages attract the highest disclosed capital? | Funding stage, amount | Funding by stage |
| AQ-026 | Which funding stages record the highest transaction counts? | Funding stage, transaction ID | Deal count by stage |
| AQ-027 | What is the median disclosed transaction size at each stage? | Stage and amount | Median ticket size |
| AQ-028 | How does stage distribution vary across African countries? | Stage, country, amount | Country-stage matrix |
| AQ-029 | How does funding-stage distribution vary across sectors? | Stage, sector, amount | Sector-stage matrix |
| AQ-030 | Has early-stage financing grown or contracted over time? | Stage, date, amount | Annual early-stage funding |
| AQ-031 | What proportion of disclosed funding is allocated to early-stage versus later-stage financing? | Stage and amount | Stage funding share |

### Proposed Funding Stage Categories

- Pre-seed.
- Seed.
- Series A.
- Series B.
- Series C.
- Series D and later.
- Growth equity.
- Other disclosed stage.
- Unknown / Undisclosed.

### Proposed Analytical Techniques

- Stage classification.
- Descriptive statistics.
- Median and mean comparison.
- Distribution analysis.
- Time-series analysis.
- Cross-tabulation.

### Proposed Outputs

- Funding-stage distribution.
- Stage-specific transaction sizes.
- Country-stage comparison.
- Sector-stage comparison.
- Historical early-stage funding trend.

### Interpretation Considerations

Funding stages are not always consistently reported.

Some sources may use labels such as:

- Angel.
- Venture round.
- Pre-Series A.
- Bridge round.
- Extension.
- Growth round.

These labels require a documented classification framework.

Financing stage must also remain separate from financing instrument. For example, venture debt describes a financing instrument, not necessarily a funding stage.

---

# 7. Analytical Domain Five: Investor Participation and Investment Networks

## Business Context

Investors play different roles in startup financing.

Understanding investor participation can reveal investment activity, sector interests, geographical preferences and the relationships connecting companies to capital providers.

### Primary Analytical Question

**Who participates in financing African startups, and how does investor participation vary across sectors, countries and funding stages?**

### Supporting Questions

| ID | Analytical Question | Required Information | Proposed Measures |
|---|---|---|---|
| AQ-032 | Which investors participate in the highest number of startup funding rounds? | Investor, transaction ID | Participation count |
| AQ-033 | Which investor types are most active in African startup financing? | Investor type, transaction ID | Participation by investor type |
| AQ-034 | Which sectors attract the participation of different investor types? | Investor, investor type, sector | Sector participation |
| AQ-035 | How does investor participation vary across African countries? | Investor, country, transaction ID | Country participation |
| AQ-036 | Which investors participate most frequently in early-stage financing? | Investor, funding stage, transaction ID | Early-stage participation |
| AQ-037 | How has investor participation changed over time? | Investor, transaction date | Annual participation |
| AQ-038 | Which investors repeatedly co-invest in the same funding rounds? | Investor, transaction ID | Co-investment relationships |

### Proposed Investor Classification

- Venture capital firms.
- Angel investors.
- Corporate venture capital.
- Development finance institutions.
- Private equity firms.
- Accelerators and incubators.
- Family offices.
- Institutional investors.
- Sovereign wealth funds.
- Other / Unknown.

### Proposed Analytical Techniques

- Investor activity ranking.
- Entity resolution.
- Network analysis.
- Investor segmentation.
- Cross-tabulation.
- Co-investment relationship analysis.

### Proposed Outputs

- Investor participation rankings.
- Investor-type distribution.
- Investor-sector matrix.
- Investor-country matrix.
- Co-investment network visualisation.

### Interpretation Considerations

An investor's participation in a funding round does not establish how much capital that investor personally contributed.

Where contribution amounts are unavailable, the analysis must measure participation frequency and relationships, not individual investor capital deployment.

Investor headquarters must not automatically be treated as the geographical origin of all capital they invest.

---

# 8. Analytical Domain Six: Financing Structures

## Business Context

Startup financing may involve equity, debt, grants and other financing arrangements.

Understanding the structure of financing is important because different instruments create different financial obligations and implications for businesses.

### Primary Analytical Question

**How has the structure of African startup financing evolved, particularly the relationship between equity and debt?**

### Supporting Questions

| ID | Analytical Question | Required Information | Proposed Measures |
|---|---|---|---|
| AQ-039 | How much disclosed startup funding is attributable to equity financing? | Financing instrument, amount | Equity funding |
| AQ-040 | How much disclosed startup funding is attributable to debt financing? | Financing instrument, amount | Debt funding |
| AQ-041 | How has the equity-to-debt funding mix changed over time? | Instrument, amount, date | Annual equity and debt shares |
| AQ-042 | Which countries record the highest levels of venture debt activity? | Country, instrument, amount | Debt by country |
| AQ-043 | Which sectors attract the greatest share of debt financing? | Sector, instrument, amount | Debt by sector |
| AQ-044 | How does financing structure differ across funding stages? | Stage, instrument, amount | Stage-instrument distribution |
| AQ-045 | What proportion of disclosed financing is non-dilutive? | Financing type, amount | Grant and other non-dilutive share |

### Proposed Financing Classification

- Equity.
- Venture debt.
- Other debt.
- Grants.
- Convertible instruments.
- Revenue-based financing.
- Other disclosed financing.
- Unknown / Undisclosed.

### Proposed Analytical Techniques

- Financing instrument classification.
- Percentage contribution.
- Time-series comparison.
- Cross-tabulation.
- Distribution analysis.

### Proposed Outputs

- Equity versus debt trend.
- Financing structure by country.
- Financing structure by sector.
- Financing structure by funding stage.

### Interpretation Considerations

The classification must reflect the economic nature of the financing instrument.

For example:

- A convertible note is not automatically equivalent to conventional equity at the point of issuance.
- A grant is not a debt obligation.
- Venture debt must not be counted as equity.
- Mixed financing rounds must be represented accurately.

The project must also distinguish between funding round announcements that disclose only a combined amount and those that provide an instrument-level breakdown.

---

# 9. Analytical Domain Seven: Capital Concentration and Market Resilience

## Business Context

Aggregate funding figures can conceal the distribution of capital among companies, countries and investors.

A market may record substantial total funding while a relatively small number of transactions account for most of that amount.

### Primary Analytical Question

**How concentrated is African startup investment, and how has the concentration of capital changed over time?**

### Supporting Questions

| ID | Analytical Question | Required Information | Proposed Measures |
|---|---|---|---|
| AQ-046 | What proportion of disclosed funding is captured by the five largest transactions? | Transaction amount | Top 5 funding share |
| AQ-047 | What proportion of funding is captured by the ten largest transactions? | Transaction amount | Top 10 funding share |
| AQ-048 | How concentrated is startup funding across African countries? | Country funding totals | Country HHI |
| AQ-049 | How concentrated is disclosed funding among companies? | Company funding totals | Company concentration |
| AQ-050 | How has investment concentration changed across historical periods? | Annual company and country funding | Historical concentration trend |
| AQ-051 | How do funding activity and deal count change during major market downturns? | Annual funding, deal count, macroeconomic indicators | Period comparisons |
| AQ-052 | Does a fall in total funding coincide with changes in median transaction size and deal count? | Annual funding, transaction count and amounts | Funding, deal-count and median trends |

### Proposed Analytical Techniques

- Concentration ratios.
- Herfinda
