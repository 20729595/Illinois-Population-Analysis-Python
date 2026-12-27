# Illinois Population Analysis (2020–2025)

## Project Overview
This project analyzes population trends across all 102 Illinois counties using official U.S. Census Bureau population estimates from 2020 to 2025. The objective is to identify statewide population changes, county-level growth, and population decline using Python.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- GitHub

## Data Source
U.S. Census Bureau – Population Estimates Program, Vintage 2025.

https://www.census.gov/data/datasets/time-series/demo/popest/2020s-counties-total.html

## Data Cleaning and Preparation
- Loaded the original dataset containing 3,195 rows and 99 columns.
- Filtered the dataset to include all 102 Illinois counties.
- Excluded statewide summary records to prevent double-counting.
- Selected relevant population columns from 2020 to 2025.
- Checked missing values, duplicate records, and data types.
- Renamed columns and reset the index.
- Calculated county-level population changes and growth percentages.

## Key Findings
| Metric | Result |
|---|---:|
| Total counties | 102 |
| Population in 2020 | 12,795,348 |
| Population in 2025 | 12,719,141 |
| Population change | -76,207 |
| Population growth rate | -0.60% |
| Growing counties | 19 (18.6%) |
| Declining counties | 83 (81.4%) |
| Unchanged counties | 0 |

- Cook County was the most populated county in 2025, with 5,194,625 residents.
- Kendall County recorded the highest percentage growth, approximately 9.9%.
- Alexander County recorded the largest percentage decline, at 11.64%.

## Data Visualizations

### Illinois Population Trend
![Population Trend](Population_Trend.png)

### Top 10 Most Populated Counties
![Top 10 Counties](Top_10_Counties.png)

### County Population Growth and Decline
![County Growth Comparison](County_Growth_Comparison.png)

### Population Change Distribution
![Population Distribution](County_Population_Distribution.png)

## How to Run
Download the notebook and original CSV file into the same folder. Install pandas, numpy, and matplotlib if needed, then open the notebook in Jupyter and run all cells in order.

## Skills Demonstrated
- Data cleaning and validation
- Exploratory data analysis (EDA)
- Data filtering and aggregation
- Percentage change calculations
- Data visualization
- Analytical reporting
- GitHub documentation

## Conclusion
Illinois experienced an overall population decline between 2020 and 2025. Although some counties experienced growth, the majority recorded population losses. These findings can support further research into regional development, public services, and resource planning.

## Author
Rutumbhara Jadav

Aspiring Data Analyst
