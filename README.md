Sales Data Analysis Report
Project Overview and Objectives
This project is a Python-based data analysis tool designed to process sales records. The objective was to automate the calculation of key performance indicators (KPIs) such as total revenue and product popularity using the pandas library. This project simulates a real-world scenario where raw data must be cleaned before analysis.
Setup and Installation Instructions
Install Python: Ensure Python 3.x is installed.

Install Pandas: You must install the pandas library via terminal:pip install pandas
Run the Analysis: Ensure sales_data.csv is in the same folder as the script, then run:python sales_analysis.py
Code Structure Explanation
The analysis follows a standard data science pipeline:

Loading: The script reads raw data from sales_data.csv into a pandas DataFrame.

Cleaning: It checks for NaN (null) values. In our dataset, one row had missing unit counts, so it was dropped to prevent calculation errors.

Analysis:

Aggregation: Used .sum() for total revenue.

Grouping: Used .groupby('Product') to isolate sales performance by item type.

Averages: Used .mean() to find the average value of a sale.
Analysis Steps and Findings
Upon running the script on the attached dataset, the following insights were generated:

Total Sales Revenue: $10,110.00

Significance: Indicates the gross monetary value generated during the period.

Best-Selling Product: Mouse (25 units sold)

Significance: While Laptops generate more revenue per unit, the Mouse is the highest volume item.

Average Transaction Value: $1,123.33

Significance: The average customer spends over $1,000, largely driven by high-ticket Laptop sales.
screenshot: <img width="1424" height="255" alt="Screenshot 2025-12-09 215258" src="https://github.com/user-attachments/assets/74b552b0-f2f6-4380-b7ab-c6543a3e186f" />
How Technical Requirements Were Met
Use pandas to load and analyze data: Imported pandas and used read_csv and DataFrames.

Handle missing values: Implemented df.dropna() to remove corrupted records before calculation.

Calculate at least 3 different metrics: calculated Total Revenue, Best Selling Item (by volume), and Average Transaction Value.

