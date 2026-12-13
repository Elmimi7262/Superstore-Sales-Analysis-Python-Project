# Superstore Sales Analysis | Python Project

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-visualization-11557c)

A Python data cleaning and analysis project on the Superstore dataset, built with pandas, NumPy and Matplotlib in Google Colab. I wanted to practice writing reusable Python functions for cleaning instead of one-off code for every step, and then use the clean data to answer a few business questions about sales and profit.

## The data

The Superstore dataset has **9,994 orders** across **21 columns**, covering 2014 to 2017 in the US. Each row is one product in an order, with sales, quantity, discount, profit, customer segment, region and product category.

## What I did

**1. Loading the data safely**
The file wouldn't load with the default `utf-8` encoding, so I wrote a `load_dataset()` function that tries `utf-8` first and falls back to `latin1` if it fails. It also catches a missing file path or any other error and prints a clear message instead of crashing.

**2. Checking data quality**
- Built a missing values report showing the count and percentage of missing values per column
- Checked for duplicate rows

The dataset turned out to be clean: no missing values and no duplicates. I still kept the cleaning steps as functions so I can reuse them on messier data later.

**3. Cleaning functions**
- `remove_duplicates()`: drops duplicate rows and prints how many were removed
- `handle_missing_values()`: fills numeric columns with the median (or mean) and text columns with the most frequent value. You choose the strategy with a parameter.

**4. New columns**
- **Profit Margin** = Profit / Sales
- **Sales Category**: Low (under 100), Medium (100 to 500), High (over 500)
- **Sales with Tax**: sales plus 10%
- **Year, Month, Day and Month Name**, pulled from the order date

**5. Analysis**
Grouped the data by category and sub-category to compare sales, profit, average discount and number of orders, then plotted the results with matplotlib.

## What I found

- Total sales came to about **$2.3M**, with **$286K** in profit (around 12.5% margin).
- **Technology** brings in the most sales ($836K) and the most profit ($145K).
- **Furniture** sells almost as much as Office Supplies (~$742K) but makes very little profit, only about **2.5% margin**. It also has the highest average discount (17%), which is probably part of the reason.
- Three sub-categories actually **lose money**: Tables (-$17.7K), Bookcases (-$3.5K) and Supplies (-$1.2K). Tables alone wipe out a big part of what Furniture earns.
- Copiers, Phones and Accessories are the most profitable sub-categories.
- Profit grew every year, from roughly **$50K in 2014 to $93K in 2017**.

![Profit by Sub-Category](images/profit_by_subcategory.png)

![Profit Over Years](images/profit_over_years.png)

## Python skills used

- Reading files with error handling (`try / except`, encoding fallback)
- Writing reusable functions with parameters and type hints
- Data cleaning with pandas: missing values, duplicates, data types
- Feature engineering: `np.where`, `.apply()`, date parts with `.dt`
- Aggregation with `groupby().agg()`
- Visualization with Matplotlib

## Tools

- Python
- pandas, NumPy
- Matplotlib
- Google Colab

## How to run it

1. Open `mini_python_project_1.ipynb` in Google Colab
2. Run the cells in order. When the upload cell runs, choose the `Sample - Superstore.csv` file
3. The rest of the notebook will load, clean and analyze the data

The dataset is the public Sample Superstore dataset, available on Kaggle.
