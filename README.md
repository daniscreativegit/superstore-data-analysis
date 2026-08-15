Superstore Sales Analysis

-Project Overview-

This project analyzes the Sample Superstore dataset using Python and pandas to understand sales performance, profitability, customers, products, regions, discounts, and shipping performance.

The goal is to turn raw sales data into meaningful business insights and recommendations.

Tools & Technologies

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook

Project Structure

superstore-data-analysis/
│
├── superstore.csv
├── superstore_cleaned.csv
├── requirements.txt
├── README.md
│
└── Notebooks/
    └── superstore_analysis.ipynb

!! Analysis Performed

The notebook covers:

Loading and inspecting the dataset

Checking dataset dimensions and columns

Understanding data types

Converting order and shipping dates to datetime

Checking missing values

Checking duplicate rows

Descriptive statistics

Creating Profit Margin

Calculating Shipping Days

Total sales and total profit

Average order value

Sales and profit by category

Sales and profit by region

Sales and profit by customer segment

Top and lowest-performing products

Customer performance analysis

Discount and profitability analysis

Yearly and monthly sales trends

Correlation analysis

Business insights and recommendations

!! Key Business Questions

This analysis aims to answer questions such as:

Which categories generate the most sales?

Which categories are the most profitable?

Which products generate the most revenue?

Which products generate losses?

Which regions perform best?

Which customer segments contribute the most sales and profit?

Does a higher discount appear to be associated with lower profit?

How do sales and profit change over time?

How long does it take to ship orders?

Which customers generate the most revenue?

!! Key Insights

The detailed findings are presented in the superstore_analysis.ipynb notebook.

The analysis focuses on comparing revenue with profitability rather than looking at sales alone. This helps identify areas where strong sales performance may not necessarily translate into strong profit.

 How to Run the Project

1. Clone the repository

git clone <YOUR-GITHUB-REPOSITORY-URL>
cd superstore-data-analysis

2. Create and activate a virtual environment

Windows:

python -m venv .venv
.venv\Scripts\activate

3. Install dependencies

pip install -r requirements.txt

4. Open the notebook

Open:

Notebooks/superstore_analysis.ipynb

in VS Code or Jupyter Notebook.

5. Run the notebook

Run the cells from top to bottom.

Notes

The dataset is used for educational and portfolio purposes. The notebook demonstrates a practical exploratory data analysis workflow using Python.

By:Danjela Qyrsaqi