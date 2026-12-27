# Superstore Retail Sales Exploratory Data Analysis (EDA)

## Project Overview

This project explores retail sales data to identify business performance patterns, customer purchasing behaviour, sales seasonality, and factors associated with profitability.

Using Python and its data analysis libraries, the analysis examines sales transactions from 2015 to 2018 and translates the findings into actionable business insights.

## Business Objectives

The analysis focuses on:

- Understanding customer purchasing behaviour and order patterns.
- Identifying monthly sales trends and seasonal patterns.
- Evaluating revenue and profitability across product categories and sub-categories.
- Investigating the relationship between discounts and profitability.
- Comparing business performance across regions and customer segments.
- Developing evidence-based business recommendations.

## Dataset Overview

The dataset contains retail transaction records alongside supplementary information about regional managers and returned orders.

| Metric | Value |
|---|---:|
| Sales records | 9,994 |
| Unique customers | 793 |
| Unique orders | 5,009 |
| Product categories | 3 |
| Regions | 4 |
| Date range | January 2015 – December 2018 |
| Missing values | 11 |
| Duplicate transaction rows | 0 |

The 11 missing values occur in the `Postal Code` column. These records were retained rather than removed or assigned fabricated postal codes.

## Tools and Technologies

- **Python 3**
- **Pandas** — data manipulation and analysis
- **NumPy** — numerical operations
- **Matplotlib** — data visualisation
- **Seaborn** — statistical visualisation
- **Jupyter Notebook** — interactive analysis

## Analytical Process

1. **Data loading and extraction:** Loaded the original dataset and separated the sales transactions, regional manager information, and returns data.
2. **Data cleaning:** Checked missing values, duplicate records, data types, and date consistency.
3. **Exploratory data analysis:** Examined sales, profit, customer behaviour, product performance, and regional trends.
4. **Discount and profitability analysis:** Investigated how different discount levels relate to profit and loss.
5. **Visualisation:** Created charts to communicate important business patterns.
6. **Business interpretation:** Developed executive insights and recommendations from the findings.

## Key Business Findings

### 1. Monthly Sales Seasonality
- November recorded the highest average monthly sales of approximately 88,115 monetary units.
- December followed with approximately 81,323.
- February recorded the lowest average monthly sales at approximately 14,938.

### 2. Product Category Performance
- Technology generated the highest sales, approximately 836,154, with a profit margin of 17.40%.
- Office Supplies recorded a profit margin of 17.04%.
- Furniture had a substantially lower profit margin of 2.49%.

### 3. Discount and Profitability
- Discount levels of 30% and above were generally associated with negative aggregate profits.
- At a 30% discount, approximately 91.63% of transaction line items were loss-making.
- This suggests a need for stronger discount controls and product-level profitability monitoring.

*These are observational findings; they do not establish that discounts alone caused the losses.*

### 4. Customer Purchasing Behaviour
- 781 of 793 customers made more than one purchase during the four-year period.
- This represents a cumulative repeat-customer rate of approximately 98.49%.
- This measure does not represent time-based customer retention.

### 5. Regional Performance
- The West region generated the highest sales, approximately 725,458, and the highest total profit, approximately 108,418.
- Central recorded the lowest regional profit margin at 7.92%.
- Central's performance requires further investigation, particularly across its Furniture and Office Supplies categories.

### 6. Central Region Product Profitability
- Seven sub-categories recorded negative total profits in the Central region.
- Their combined loss was approximately 15,294.
- Furnishings recorded the largest loss at approximately 3,906, followed by Tables at approximately 3,560.

### 7. Customer Segment Performance
- The Consumer segment generated the highest sales at approximately 1,161,401.
- Home Office recorded the highest profit margin at 14.03%.
- This highlights the importance of evaluating profitability alongside revenue.

## Project Structure

```text
superstore-sales-eda/
│
├── data/
│   └── raw/
│       └── superstore_sales.csv
│
├── notebooks/
│   └── superstore_eda.ipynb
│
├── visuals/
├── reports/
├── src/
├── .venv/
└── README.md
```

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd superstore-sales-eda
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the virtual environment

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter ipykernel
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `notebooks/superstore_eda.ipynb` to explore the analysis.

## Conclusion

This project demonstrates how exploratory data analysis can support retail business decisions by identifying sales patterns, evaluating product and regional profitability, understanding customer behaviour, and highlighting potential risks associated with discounting.

The findings are based on historical transaction data from 2015 to 2018 and should be interpreted within that context. They describe observed patterns rather than guarantee future business performance.