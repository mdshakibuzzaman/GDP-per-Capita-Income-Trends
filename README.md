# GDP per Capita and Income Trends Across Countries

A Python-based exploratory data analysis project examining GDP per capita (current US$) across five South Asian countries:

- Bangladesh
- India
- Pakistan
- Nepal
- Sri Lanka

## Project overview

The notebook retrieves annual GDP-per-capita observations from the World Bank's World Development Indicators using the public Indicators API. It then inspects and cleans the data, summarizes country-level patterns, and creates visualizations to compare trends over time.

## Research questions

1. How has GDP per capita changed over time in the selected countries?
2. How do the countries compare in the latest year for which all five have data?
3. How much has GDP per capita changed between the first and last available observations for each country?
4. Are there missing observations, unusual values, or periods of rapid change?

## Methods

The analysis includes:

- Data retrieval through the World Bank Indicators API
- Data preparation and missing/duplicate observation checks
- Descriptive statistics
- Time-series line charts
- Latest-common-year comparison
- Total percentage change over each country's observed period
- Boxplot and heatmap visualizations
- Year-to-year percentage changes, calculated only for consecutive calendar years

## Data source

- [World Bank: GDP per capita (current US$), NY.GDP.PCAP.CD](https://data.worldbank.org/indicator/NY.GDP.PCAP.CD)
- [World Bank Indicators API documentation](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392-about-the-indicators-api-documentation)

The API is public and does not require an API key.

## Requirements

Install the Python libraries used in the notebook:

```bash
pip install requests pandas numpy matplotlib seaborn
```

## Run the project

1. Clone or download this repository.
2. Open the notebook in Jupyter Notebook, JupyterLab, or Google Colab.
3. Run the cells from top to bottom.
4. The notebook fetches the latest data available from the World Bank API when executed.

## Important interpretation note

GDP per capita in current US dollars is a nominal indicator. It is affected by inflation and exchange-rate movements and is not adjusted for purchasing-power differences. It is an average and does not show how output or income is distributed among people. It should not be treated as a direct measure of every person's income or living standard.

## Project information

**Course:** CSE7104 – Programming for Economics  
**Project:** 1 – GDP per Capita and Income Trends Across Countries

