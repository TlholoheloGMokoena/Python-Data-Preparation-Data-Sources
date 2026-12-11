# Practical Project 1: Python Data Preparation and Data Sources

## Project Overview

This project focuses on collecting, exploring, cleaning and preparing retail sales data using Python and Pandas.

A retail company operating across several branches in South Africa experiences data-quality challenges, including missing values, duplicate transactions, inconsistent data formats and inaccurate sales records.

The purpose of this project is to transform raw retail datasets into a clean, consistent and reliable dataset that can be used for business analysis and decision-making.

## Project Objectives

- Understand and identify different data sources.
- Import and explore datasets using Python and Pandas.
- Identify missing values and duplicate records.
- Clean and standardise inconsistent data.
- Handle invalid records and incorrect data types.
- Combine datasets from different sources.
- Calculate total sales.
- Develop business Key Performance Indicators (KPIs).
- Export and document the cleaned dataset.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data processing and preparation |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Basic data visualisation, if required |
| Jupyter Notebook | Python development and execution |
| Excel | Dataset inspection |
| GitHub | Project documentation and version control |

## Project Structure

```text
Practical-Project-1/
│
├── Practical_Project_1.ipynb
│
├── datasets/
│   ├── retail_store_sales.csv
│   └── OnlineRetail.csv
│
├── output/
│   └── cleaned_retail_sales.csv
│
├── documentation/
│   ├── Business_Problem_Statement.pdf
│   ├── Business_KPI_Dictionary.pdf
│   └── Methodology_Note.pdf
│
└── README.md
```

## Data Sources

The project uses two retail datasets representing retail transaction information from different sources:

1. **Retail Store Sales Dataset:** Contains information about store transactions, customers, products, quantities, prices, payment methods and transaction dates.
2. **Online Retail Dataset:** Contains online retail transaction information, including invoice details, product descriptions, quantities, prices and customer information.

The datasets are inspected and standardised before being combined.

## Project Methodology

The project follows these stages:

### 1. Data Collection

Obtain the original retail datasets in supported file formats.

### 2. Data Exploration

- Display the first and last five records.
- Examine the number of rows and columns.
- Inspect column names and data types.
- Generate descriptive statistics.
- Identify missing values and duplicates.

### 3. Data Cleaning

- Handle missing values.
- Remove duplicate records.
- Standardise column names and formats.
- Correct data types.
- Investigate invalid quantities and prices.

### 4. Data Transformation

- Align the structures of the datasets.
- Combine data from different sources.
- Create a calculated column called `Total_Sales`.

The calculation is:

`Total_Sales = Quantity × Price Per Unit`

### 5. Data Validation

Check the cleaned dataset for:

- Remaining missing values.
- Duplicate records.
- Incorrect data types.
- Invalid quantities and prices.
- Calculation consistency.

### 6. Data Export

Export the final prepared dataset into CSV format for future analysis.

## Business KPIs

The project defines the following business performance indicators:

| KPI | Description | Calculation |
|---|---|---|
| Total Revenue | Total sales generated | Sum of Total_Sales |
| Total Transactions | Number of transactions | Count of unique Transaction IDs |
| Total Customers | Number of customers | Count of unique Customer IDs |
| Average Transaction Value | Average revenue per transaction | Revenue / Transactions |
| Units Sold | Total products sold | Sum of Quantity |

## How to Run the Project

1. Clone or download this repository.
2. Ensure Python is installed.
3. Install the required libraries:

```bash
pip install pandas numpy matplotlib openpyxl
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Practical_Project_1.ipynb`.
6. Ensure the original datasets are stored in the correct folders.
7. Run the notebook cells sequentially.

## Expected Outcome

The expected outcome is a clean, validated and structured retail dataset suitable for further data analysis, business intelligence reporting and future data engineering activities.

The project also demonstrates fundamental Python programming, data preparation, data-quality management and documentation skills.

## Author

**Tlholohelo Geneva Mokoena**

Data Engineering | Python | Data Preparation | Data Analytics

---

*Practical Project 1 – Data Engineering Stream*
