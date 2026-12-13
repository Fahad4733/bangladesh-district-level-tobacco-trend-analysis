# District-Level Trends in Tobacco Cultivation, Production, and Yield in Bangladesh (2015–16 to 2024–25)

This project describes where tobacco was cultivated in Bangladesh and how recorded cultivated area, production and yield changed over ten agricultural years. The processed dataset covers **all 64 districts**, with **640 district-year records** compiled from Bangladesh Bureau of Statistics (BBS) agricultural publications.

## Data and workbook

Open [10 Years Tobacco Production Data.xlsx](10%20Years%20Tobacco%20Production%20Data.xlsx) in Microsoft Excel or Google Sheets. The workbook contains the compiled district inputs, calculated metrics, summary tables, rankings and ten embedded charts.

| Sheet | Contents |
| --- | --- |
| Initial Data | Agricultural year, district, cultivated area in acres and production in metric tonnes |
| Analyzed Initial Data | District-year inputs, cultivated area in hectares and yield in tonnes per hectare |
| National Analysis | Annual district aggregates, year-on-year production change, compound annual growth and coefficients of variation |
| District Analysis | Ten-year district totals, area-weighted yields, rankings and production concentration |
| District Comparison | Area, production and area-weighted yield for all 64 districts |
| Ranking Comparison | Production, area and yield ranks and their top-ten overlap |
| Charts And Graphs | Annual trends and district comparisons |

## How the metrics were calculated

- **Cultivated area (ha)** = recorded acres ÷ 2.471.
- **Yield (tonnes/ha)** = recorded production ÷ cultivated area. Yield is undefined where recorded area is zero. District-year yield cells are blank for those cases, and the district summaries use N/A where the ten-year area is zero.
- **Annual aggregate yield** = total production across districts ÷ total cultivated area across districts for that year.
- **Ten-year district yield** = the district’s total production ÷ its total cultivated area across the ten years. Years with more cultivated area receive greater weight.
- **Production CAGR** uses the first and last annual totals over nine year-to-year intervals. Each **CV** uses the sample standard deviation divided by the mean of the ten annual values.
- **Production shares** divide the output of the highest-producing districts by total recorded output across all districts and years.

Cultivated area summed across years represents annual area accumulated over the study period. Zero records indicate zero in the compiled source data.

## Main findings

| Indicator | 2015–16 | 2024–25 | Change |
| --- | ---: | ---: | ---: |
| Cultivated area (ha) | 46,266.29 | 43,297.27 | −6.42% |
| Production (tonnes) | 87,606.00 | 103,717.25 | +18.39% |
| Area-weighted yield (tonnes/ha) | 1.894 | 2.395 | +26.51% |

Production CAGR was **1.89%**. The coefficients of variation for production, cultivated area and yield were **6.06%**, **6.66%** and **7.83%**, respectively.

- **27 districts** recorded production at least once, and **37 districts** recorded zero area and production throughout the study period.
- The top **five districts** accounted for **81.01%** of recorded production, and the top **ten** accounted for **97.70%**.
- **Kushtia** was the largest producer with **368,657 tonnes**, or **40.29%** of ten-year production. The other four leading producers were Lalmonirhat, Meherpur, Nilphamari and Rangpur.
- **Cox’s Bazar** had the highest ten-year area-weighted yield at **2.711 tonnes/ha**. Yield rankings should be read alongside each district’s cultivated area and number of years with recorded production.

## Source differences and interpretation

The annual series is a sum of district records. Two years differ from separately published BBS national estimates.

| Agricultural year | Workbook district sum | Separately published BBS national estimate |
| --- | --- | --- |
| 2018–19 | 111,661 acres and 91,728 tonnes | 93,998 acres and 82,399 tonnes |
| 2022–23 | 92,997.90 acres and 86,124.49 tonnes | 93,107 acres and 86,583 tonnes |

The workbook uses a provisional reconciliation for Kushtia in 2018–19 and includes corrections to the published combined acreage for Bandarban and Tangail based on the variety tables. The district series retains the remaining differences from the BBS national estimates. Interpret trends involving those two years with this source uncertainty in mind. The analysis describes recorded patterns and does not estimate their causes.

## Charts

### National trends

![Annual tobacco production](figures/Annual%20Tobacco%20Production%20in%20Bangladesh%20%282015%E2%80%9316%20to%202024%E2%80%9325%29.png)

*Figure 1. Annual production summed across Bangladesh’s 64 districts, in tonnes.*

![Annual cultivated area](figures/Annual%20Tobacco%20Cultivated%20Area.png)

*Figure 2. Annual cultivated area summed across districts, in hectares.*

![Annual area-weighted yield](figures/Annual%20National%20Yield.png)

*Figure 3. Annual production divided by total cultivated area, in tonnes per hectare.*

![Year-on-year production change](figures/Year-on-Year%20Production%20Change.png)

*Figure 4. Percentage change in production from the preceding agricultural year.*

### District comparisons

![Top ten districts by production](figures/Top%2010%20Tobacco-Producing%20Districts%20in%20Bangladesh.png)

*Figure 5. Leading districts by total production over the ten-year period.*

![Top ten districts by cultivated area](figures/Top%2010%20Districts%20by%20Total%20Cultivated%20Area.png)

*Figure 6. Leading districts by the sum of annual cultivated area over the ten-year period.*

![Top ten districts by area-weighted yield](figures/Top%2010%20Districts%20by%20Area-Weighted%20Yield.png)

*Figure 7. Leading districts by ten-year production divided by ten-year cultivated area.*

![Production across districts](figures/District-wise%20Tobacco%20Production%20in%20Bangladesh%20%282015%E2%80%9316%20to%202024%E2%80%9325%29.png)

*Figure 8. Ten-year production totals for all 64 districts.*

![Cultivated area across districts](figures/District-wise%20Tobacco%20Cultivated%20Area%20in%20Bangladesh%20%282015%E2%80%9316%20to%202024%E2%80%9325%29.png)

*Figure 9. Ten-year cultivated area totals for all 64 districts.*

![Area-weighted yield across districts](figures/District-wise%20Area-Weighted%20Tobacco%20Yield%20%282015%E2%80%9316%20to%202024%E2%80%9325%29%20%282015%E2%80%9316%20to%202024%E2%80%9325%29.png)

*Figure 10. Ten-year area-weighted yield for the 27 districts with recorded cultivated area.*

## Source and citation

The **Bangladesh Bureau of Statistics (BBS)** is the source of the agricultural estimates. This workbook is a processed compilation.

- [Bangladesh Bureau of Statistics (BBS) — Yearbook of Agricultural Statistics](https://bbs.gov.bd/pages/static-pages/6922e0d6933eb65569e28cbf)

When citing the processed data, cite **District-Level Trends in Tobacco Cultivation, Production, and Yield in Bangladesh (2015–16 to 2024–25)**, the workbook filename, and the release tag or commit used. Cite the relevant BBS publication when referring to its official estimates.

**Archived release (v1.0.0):** [https://doi.org/10.5281/zenodo.25162609](https://doi.org/10.5281/zenodo.25162609)

## License

The original analysis, charts, and documentation in this repository are
licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
The underlying agricultural statistics are attributed to the Bangladesh
Bureau of Statistics (BBS) and remain subject to applicable source terms.
