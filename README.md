# Egypt's Cost of Living, 2005-2025

An analysis of twenty years of Egyptian prices, using six annual series from the World Bank. One question, asked three ways: **how much more expensive did Egypt get, what does one pound buy now, and did the pound's value abroad move with prices at home?**

**The short answer.** Prices in Egypt are **7.1 times** what they were in 2010. One pound buys **14 piastres** of what it bought in 2010. The pound fell further against the dollar (**8.8 times**) than prices rose at home (**7.1 times**), and income per person in dollars is **27% below** its 2022 peak. The expensive years were not spread out: average inflation went from 9.4% a year (2011-2015) to 14.4% (2016-2020) to **19.1% (2021-2025)**, with 2023 alone at 33.9%.

## The question

Everyone in Egypt knows prices rose. This project puts numbers on it, and separates three things that get mixed together in conversation: the price level, the pound's value, and income.

## The data

- **Source:** [World Bank Open Data](https://data.worldbank.org/country/egypt-arab-republic), World Development Indicators, pulled from the World Bank API for Egypt, 2005-2025.
- **Licence:** CC BY 4.0. The World Bank allows reuse with attribution, which this README gives.
- **What is in it:** six annual series, joined into one row per year.

| Series | Indicator code |
| --- | --- |
| Consumer price index (2010 = 100) | `FP.CPI.TOTL` |
| Inflation, consumer prices (%) | `FP.CPI.TOTL.ZG` |
| Official exchange rate (EGP per USD) | `PA.NUS.FCRF` |
| GDP per capita (current USD) | `NY.GDP.PCAP.CD` |
| Population | `SP.POP.TOTL` |
| Unemployment (% of labour force) | `SL.UEM.TOTL.ZS` |

- **Size:** 21 rows (2005-2025), 7 columns after the join. No missing values in the six series for this period.

## Cleaning

The World Bank returns each series separately, as JSON, with a metadata row first and a value row per year. The work is small but it has to be done in order:

1. **Fetch each series on its own** and keep only the year and the value, dropping the metadata.
2. **Join the six series on the year.** An outer join is used, so a year missing from one series shows as a gap instead of disappearing.
3. **Sort by year and check the gaps.** There are none in this period, and the notebook prints the missing-value count so the claim is visible rather than assumed.
4. **Drop nothing and fill nothing.** Unemployment used to have gaps in earlier decades; it does not here, and no series is filled with an estimate.
5. **Say what is provisional.** The most recent year is a World Bank estimate that gets revised, so 2025 is read as "latest estimate".

Two derived columns carry the analysis: `pound_power` (the 2010 index divided by the current index) and `cpi_index` / `fx_index` (prices and exchange rate rescaled to 2010 = 100 so they can share one axis).

## Findings

### 1. Prices multiplied by 7.1

The consumer price index went from 100 in 2010 to **711.6 in 2025**. A basket of goods that cost 1,000 EGP in 2010 would cost about **7,116 EGP** in 2025: 2,886 EGP by 2019, 4,863 EGP by 2023, 6,238 EGP by 2024.

![Price index](https://github.com/roaaashraf77/Egypt-Cost-of-Living-Analysis/releases/download/v1.0/24-01_price_index.png)

### 2. Three different periods, not one long crisis

Average yearly inflation by period: **10.5%** (2005-2010), **9.4%** (2011-2015), **14.4%** (2016-2020), **19.1%** (2021-2025). The three worst years are 2023 (**33.9%**), 2017 (**29.5%**) and 2024 (**28.3%**) - two separate shocks, one after each large devaluation.

![Yearly inflation](https://github.com/roaaashraf77/Egypt-Cost-of-Living-Analysis/releases/download/v1.0/25-02_yearly_inflation.png)

### 3. One pound buys 14 piastres

Measured against 2010, one pound buys **0.14** of what it did: 64 piastres by 2015, 35 by 2019, 21 by 2023, **14 by 2025**. Put differently, the same salary in 2025 buys about a seventh of the goods it bought in 2010.

![Purchasing power](https://github.com/roaaashraf77/Egypt-Cost-of-Living-Analysis/releases/download/v1.0/26-03_pound_power.png)

### 4. The pound fell faster abroad than prices rose at home

The official exchange rate went from **5.62 EGP per dollar in 2010 to 49.23 in 2025**, which is 8.8 times, against 7.1 times for prices. That gap is why imported goods, and anything made with imported parts, became more expensive in pounds than the general index suggests.

![Prices against the exchange rate](https://github.com/roaaashraf77/Egypt-Cost-of-Living-Analysis/releases/download/v1.0/27-04_prices_vs_exchange_rate.png)

### 5. Income per person, in dollars, is 27% below its peak

GDP per person peaked at **4,233 USD in 2022** and was **3,086 USD in 2025**, a fall of **27%**. Part of that is the pound: the same production in pounds is worth fewer dollars after a devaluation. Unemployment, for context, was **6.8% in 2025**.

![Income per person](https://github.com/roaaashraf77/Egypt-Cost-of-Living-Analysis/releases/download/v1.0/28-05_income_per_person.png)

## What this data cannot tell you

- **A national average is not one household.** The index averages the whole country. A family that spends most of its income on food did not experience the same inflation as a family with a car and a mortgage.
- **Annual figures hide the months.** The 2023 wave was not spread evenly across the year; monthly CPI from CAPMAS would show the jumps.
- **The last year is provisional** and gets revised.
- **Dollar income is not living standards.** It falls when the pound falls, even if the economy produces the same in pounds.
- **The index basket changes over time**, so the 2025 basket is not identical to the 2010 one.

Next: pull CAPMAS monthly CPI for a month-by-month view, look at the food component on its own (it is the largest weight for lower-income households), and compare the official index with a basket priced from a real market.

## Files

| File | What it is |
| --- | --- |
| [`egypt_cost_of_living_analysis.ipynb`](egypt_cost_of_living_analysis.ipynb) | The analysis, cell by cell, with comments and printed results |
| [`worldbank_egypt_raw.csv`](https://github.com/roaaashraf77/Egypt-Cost-of-Living-Analysis/releases/download/v1.0/29-worldbank_egypt_raw.csv) | The six series as downloaded from the World Bank |
| [`egypt_cost_of_living.csv`](https://github.com/roaaashraf77/Egypt-Cost-of-Living-Analysis/releases/download/v1.0/30-egypt_cost_of_living.csv) | The joined table with the derived columns |
| [`charts/`](https://github.com/roaaashraf77/Egypt-Cost-of-Living-Analysis/releases/tag/v1.0) | The five charts as PNG files |

GitHub added a number in front of each file name when the files were attached to the release, so a download link reads `24-01_price_index.png`; the links above point at the right file. The notebook downloads the data from the World Bank API if the cached CSV is missing, so it runs from a clean checkout.

## Tools

Python: pandas for the join and the derived columns, urllib for the API calls, matplotlib for the charts.
