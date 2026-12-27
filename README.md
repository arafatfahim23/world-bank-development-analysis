# Economic Development Analysis : Bangladesh and Selected Asian Countries
## Project Overview
Economic development analysis of six Asian countries using python and World Bank data from 2000 to 2024.
The selected countries are Bangladesh, India, Pakistan, Sri Lanka, Vietnam, and Malaysia.
The objective is to compare their economic performance through different indicators.

## Indicators used
- GDP Growth                           (Annual percentage growth of GDP)
- GDP per Capita                       (GDP per person)
- Inflation                            (Annual consumer price inflation)
- Unemployment                         (Unemployment as a percentage of the labour force)
- Foreign Direct Investment (FDI)      (as % of GDP)
- Population Growth                    (Annual population growth rate)
## Tools 
- Google Colab
- Python
- wbgapi
- pandas
- numpy
- matplotlib
- seaborn
## Methodology
- Data collection using the World Bank API
- Data Cleaning and preprocessing.
- Descriptive Statistical.
- Exploratory Data Analysis (EDA).
- Economic comparisons.
- Data visualization.
- Correlation analysis.
## Project Structure
- data/ - Original and cleaned datasets
- visualizations/ - Economic charts and correlation heatmap
- world_bank_analysis.ipynb - Full Python code
## Data Source
World Bank Open Data    https://data.worldbank.org/
## Study Period
Year : 2000 to 2024
## Limitations
- This analysis is limited to six countries.
- Some indicators may contain missing or, estimated values.
- Correlation does not imply causation.
- GDP per capita in current US dollars is affected by exchange rate and inflation.


## Visualizations

### GDP Growth Comparison
![GDP Growth](visualizations/gdp_Growth_comparison.png)

### GDP per Capita Comparison
![GDP per Capita](visualizations/gdp_per_capita_comparison.png)

### Inflation Comparison
![Inflation](visualizations/inflation_comparison.png)

### Unemployment Comparison
![Unemployment](visualizations/unemployment_comparison.png)

### FDI Comparison
![FDI](visualizations/fdi_comparison.png)

### Population Growth Comparison
![Population Growth](visualizations/population_growth_comparison.png)

### Correlation Heatmap
![Correlation Heatmap](visualizations/correlation_heatmap.png)
