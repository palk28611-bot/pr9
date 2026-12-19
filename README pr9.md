# 📊 Pandas Analyzer & Data Visualization

**Author:** Krish  
**Guided by:** Girish Sir

A simple Python project that analyses and visualizes sales data using **Pandas, NumPy, Matplotlib and Seaborn**. All the work is done by one class, `SalesDataAnalyzer`, and the program has a menu so the user can choose what to do.

## Files

| File | What it does |
|------|--------------|
| `sales_analyzer.py` | The `SalesDataAnalyzer` class (all the code) |
| `main.py` | Starts the menu program |
| `Sales_Data_Analyzer.ipynb` | Jupyter Notebook with every step and its output |
| `data/sales_data.csv` | Sample sales data (60 orders) |

## How to run

```bash
pip install pandas numpy matplotlib seaborn
python main.py                              # menu program
jupyter notebook Sales_Data_Analyzer.ipynb  # notebook
```

## Menu

```
========== Data Analysis & Visualization Program ==========
1. Load Dataset
2. Explore Data
3. Perform DataFrame Operations
4. Handle Missing Data
5. Generate Descriptive Statistics
6. Data Visualization
7. Save Visualization
8. Exit
```
Start with option 1 and type `data/sales_data.csv`.

## Methods of `SalesDataAnalyzer`

| Method | Purpose |
|--------|---------|
| `__init__`, `__del__` | create the object / close plots |
| `load_data(file_path)` | read a CSV file (with error handling) |
| `explore_data()` | head, info, describe, missing values |
| `clean_data()` | remove duplicates, fix data types, fill missing values |
| `mathematical_operations()` | profit margin, price per unit, tax (NumPy) |
| `combine_data(other)` | concat / merge / join |
| `split_data(column)` | split by region or product |
| `search_sort_filter(...)` | search a product, filter, sort |
| `aggregate_functions(...)` | sum, mean, count, min, max |
| `statistical_analysis(column)` | std, variance, percentiles, describe |
| `create_pivot_table()` | pivot table |
| `visualize_data(kind, x, y)` | bar, line, scatter, pie, histogram, stack plot, subplots, Seaborn heatmap and box plot |
| `save_visualization(name)` | save the last plot (png / jpg) |

## Dataset

`data/sales_data.csv` is a **synthetic** dataset with the columns `Date, Product, Region, Quantity, Sales, Profit`. It has a few missing values and one duplicate row on purpose, so the cleaning step has something to do.

## Assumptions

1. The CSV file has the six columns listed above.
2. Missing numbers are filled with the **mean**, missing text with the **most common value**.
3. Tax is assumed to be 18 % in `Sales_With_Tax`.
4. Menu option 7 saves the **last plot** as an image in the project folder.
5. Inheritance and operator overloading are optional in the task, so they are not used.

## Upload to GitHub

```bash
git init
git add .
git commit -m "Pandas Analyzer & Data Visualization project"
git branch -M main
git remote add origin https://github.com/<your-username>/sales-data-analyzer.git
git push -u origin main
```
