# Unemployment Analysis with Python

## Project Overview

This project explores unemployment trends across different regions in India using Python. The analysis focuses on regional unemployment rates, monthly changes, relationships between unemployment indicators, and unemployment levels before and during the COVID-19 period.

## Dataset

The dataset was obtained from Kaggle:

[Unemployment in India Dataset](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)

The project includes two CSV files:

- `Unemployment in India.csv`
- `Unemployment_Rate_upto_11_2020.csv`

The main analysis was performed using `Unemployment in India.csv`, which contains unemployment information for different Indian regions and distinguishes between Rural and Urban areas.

## Analysis Performed

The project covers the following:

- Loading and inspecting the datasets.
- Cleaning the data by removing completely empty rows.
- Checking missing values and duplicate records.
- Converting date columns into datetime format.
- Calculating average unemployment rates by region.
- Identifying the 10 regions with the highest average unemployment rates.
- Analysing monthly unemployment trends in Tripura, Haryana and Jharkhand.
- Examining correlations between unemployment, employment and labour participation.
- Comparing average unemployment before and during the COVID-19 period.

## Key Findings

- Tripura recorded the highest average unemployment rate at 28.35%.
- Haryana followed with an average unemployment rate of 26.28%.
- Unemployment trends varied across the selected regions.
- Unemployment and estimated employment had a weak negative correlation of -0.22.
- The average unemployment rate increased from 9.51% before COVID-19 to 17.77% during the period analysed.
- This represents an increase of 8.26 percentage points.

## Visualisations

The project includes the following visualisations:

1. Top 10 regions with the highest average unemployment rates.
2. Monthly unemployment trends in the top three regions.
3. Correlation heatmap of unemployment indicators.
4. Comparison of average unemployment before and during COVID-19.

The charts are saved in the `outputs/figures/` directory.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Structure

```text
DataScience-Task2-UnemploymentAnalysis/
│
├── data/
│   └── raw/
│       ├── Unemployment in India.csv
│       └── Unemployment_Rate_upto_11_2020.csv
│
├── notebooks/
│   └── unemployment_analysis.ipynb
│
├── outputs/
│   └── figures/
│       ├── top_10_unemployment_regions.png
│       ├── monthly_unemployment_trends.png
│       ├── unemployment_correlation_heatmap.png
│       └── covid19_unemployment_comparison.png
│
└── README.md
```

## Conclusion

The analysis highlights differences in unemployment rates across Indian regions and shows a substantial increase in average unemployment during the COVID-19 period examined.

This project provided practical experience in data cleaning, exploratory data analysis, statistical analysis and data visualisation using Python.