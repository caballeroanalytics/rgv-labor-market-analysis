# Rio Grande Valley Labor Market Analysis

Where the private-sector jobs are in Cameron and Hidalgo Counties, Texas, what they pay, and which industries grew from 2020 to 2023.

## Key finding

**75% of the RGV's private-sector jobs are in industries that pay under $45,000 a year on average.** The largest employers are health care, retail, and food service. The highest-paying sectors (utilities, mining, professional and technical services) hold about 4% of private jobs.

Professional and technical services is the clearest opportunity. It grew 49% from 2020 to 2023 and pays about $73,000 on average.

![Average annual pay by industry](images/wage_comparison.png)

![Top 10 industries by employment](images/top10_employment.png)

![Growth vs. wages](images/growth_vs_wages.png)

## Data

- **Source:** U.S. Bureau of Labor Statistics, [Quarterly Census of Employment and Wages (QCEW)](https://www.bls.gov/cew/), annual county files
- **Geography:** Cameron County (FIPS 48061) and Hidalgo County (FIPS 48215)
- **Years:** 2020 to 2023
- **Scope:** Private ownership, NAICS sectors

## Method

1. Filtered each county file to private ownership (`own_code = 5`) at the NAICS sector level (`agglvl_code = 74`).
2. Grouped by NAICS code, since BLS renamed a few sectors between years.
3. Summed employment and total wages across both counties.
4. Calculated average pay as total wages divided by total employment, so each county counts in proportion to its workforce.
5. Calculated employment growth from 2020 to 2023.

## Limitations

QCEW covers jobs reported for unemployment insurance. It leaves out self-employment and most informal work. Sector averages also hide wide pay ranges within each industry.

## Run it

```bash
pip install pandas matplotlib jupyter
jupyter notebook rgv_labor_market_analysis.ipynb
```

## Tools

Python, pandas, matplotlib, Jupyter

---

Built by [Tina Caballero](https://caballeroanalytics.github.io) · [LinkedIn](https://linkedin.com/in/tcaballero-83)
