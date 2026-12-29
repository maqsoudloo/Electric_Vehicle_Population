# Electric Vehicle Population: Exploratory Analysis

Exploratory data analysis of the Electric Vehicle Population dataset for Washington State, USA. The dataset lists the battery electric (BEV) and plug-in hybrid (PHEV) vehicles registered with the state's Department of Licensing.

## What the notebook does

1. **Cleaning.** Drops missing values and duplicates (482 rows removed, leaving 112,152 vehicles). Removes zero ranges and zero prices, then filters electric-range outliers with the IQR rule, which keeps 73,055 vehicles for the range analysis.
2. **Exploration.** Top 10 makes, registrations by model year from 2011, BEV vs PHEV share, and the distributions of electric range and base MSRP, with a boxplot for price outliers.
3. **Correlation.** Pearson correlation between model year, electric range and base MSRP.
4. **Clustering.** K-Means on standardised model year and electric range. The elbow method gives k = 3, and the clusters are labelled by their mean range:

| Cluster | Vehicles |
|---|---|
| Long range | 31,719 |
| Short range | 21,411 |
| Medium range | 19,925 |

## Tools

Python, pandas, NumPy, Matplotlib, seaborn, scikit-learn (StandardScaler, KMeans) and Jupyter.

## How to run

The CSV is not included in this repository. Download `Electric_Vehicle_Population_Data.csv` from the Washington State open data portal (data.wa.gov), put it next to the notebook and run all cells.
