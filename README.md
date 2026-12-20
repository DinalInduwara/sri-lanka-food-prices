# Sri Lanka Food Prices: Impact of the 2022 Crisis

How much did food prices in Sri Lanka rise during the 2022 economic crisis, and have they come back down?

## Key findings

All figures use 2021 as the baseline (2021 average = 100) and cover 43 markets in 9 provinces.

* **Prices more than doubled at the peak.** The overall food price index peaked at about 225 in June 2022, meaning prices were about 125% above their 2021 level. Wheat flour peaked at about 274 (July 2022) and rice at about 204 (June 2022). Year-on-year food inflation peaked at about 128% in September 2022.
* **Recovery has been partial.** In November 2026 the food price index was about 187, rice about 177 and wheat flour about 193. That is roughly 17%, 13% and 29% below their peaks, but still 77-93% above 2021. Yearly averages have stayed between about 177 and 182 since 2023, so prices settled at a new, higher level rather than returning to pre-crisis levels.
* **Every province followed the same pattern.** Provincial peaks ranged from about 220 to 233, and current levels from about 178 to 196. Western (196) and Northern (193) are highest now, and North Western (178) is lowest. The gaps between provinces are small compared with the national shock.
* **Long-run view for rice (WFP data).** The average retail price of white rice rose from about Rs 77/kg in 2015-2018 to about Rs 247/kg in 2023-2025 (+219%, nominal prices), using the same 24 markets in both periods.

!\[Food price indices](food\_index\_chart.png)
!\[Year-on-year food price inflation](inflation\_chart.png)
!\[Food price index by province](province\_chart.png)

!\[Dashboard overview](dashboard/dashboard\_overview.jpg)
!\[Dashboard regions](dashboard/dashboard\_regions.jpg)

## Data

* **World Bank Real Time Food Prices, Sri Lanka**: monthly estimates, 2007-2026, 43 markets. https://microdata.worldbank.org/catalog/6169
* **WFP Sri Lanka Food Prices** (2004-2025), via the Humanitarian Data Exchange: https://data.humdata.org/dataset/wfp-food-prices-for-sri-lanka

The raw data files are not included in this repository. Download them from the links above and place them in a `data/` folder.

## Method

1. Loaded and cleaned the WFP data (retail prices only; fixed date and price types).
2. Checked WFP coverage and found almost no records for 2019-2022, so it cannot show the crisis years. It is used for the long-run rice comparison and as a cross-check.
3. Used the World Bank data for the crisis analysis. Removed its "Market Average" summary row so it was not counted as a market. This changed the headline numbers by less than one index point.
4. Built price indices with the 2021 average = 100 for rice, wheat flour and the overall food price index, averaged across markets.
5. Compared the nine provinces and looked at the data's trust scores.
6. Cross-checked the World Bank rice series against WFP white rice prices (correlation 0.98 over 214 overlapping months). The World Bank estimates use WFP prices as one input, so this is a consistency check, not independent validation.
7. Ran a small forecast test: on a 6-month holdout, a simple linear trend had an average error of 3.5 index points against 8.7 for a naive "same as last month" baseline. This is one test on a stable period and is not a reliable forecast.
8. Built a two-page Power BI dashboard (Overview and Regions) from the cleaned data. The dashboard indexes each market against its own 2021 average before averaging, while the notebook averages markets first, so dashboard values can differ from the notebook by a few index points.

## Limitations

* Some World Bank values are machine-learning estimates rather than directly observed prices. Each estimate comes with a trust score (9.1 to 10.0 in this data); see the World Bank data dictionary for its definition.
* Prices are nominal. They include general inflation and are not adjusted for it.
* Only rice, wheat flour and an overall food price index are available as separate series, so findings do not cover other foods.
* The size of the changes depends on using 2021 as the baseline.
* The World Bank data lists "Mulaitivu" and "Mullativu" as separate markets (different coordinates, both covering 2007-2026), so both were kept.

## Repository contents

* `notebooks/`: analysis notebook (Python, pandas, matplotlib)
* `dashboard/`: Power BI file and screenshots
* Chart images: `food\\\_index\\\_chart.png`, `inflation\\\_chart.png`, `province\\\_chart.png`

## Tools

Python (pandas, numpy, matplotlib), Jupyter Notebook, Power BI

## Author

Dinal Induwara Kuruppuarachchi, SLIIT, BSc Data Science. [LinkedIn](https://www.linkedin.com/in/dinal-kuruppuarachchi-362416421)

