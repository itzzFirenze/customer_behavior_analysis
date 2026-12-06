# Customer Shopping Behavior Analysis

An end-to-end data analytics project exploring customer shopping behavior, purchasing patterns, product preferences, and discount usage using Python, PostgreSQL, SQL, and Power BI.

## Overview

This project analyzes customer shopping data to identify purchasing trends, understand customer segments, and generate insights that can support data-driven business decisions.

The project follows a complete data analytics workflow, starting with raw dataset exploration and cleaning in Python, followed by SQL-based analysis in PostgreSQL and interactive dashboard development in Power BI. A final analytical report and presentation were also prepared to communicate the findings.

## Dataset

- **Dataset:** Customer Shopping Behavior
- **Format:** CSV
- **Source:** (https://github.com/itzzFirenze/customer_behavior_analysis/blob/main/data/customer_shopping_behavior.csv)
- **Description:** Contains customer and transaction-related information, including age, gender, product categories, purchase amounts, discounts, shipping preferences, payment methods, and previous purchases.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and exploratory data analysis |
| Pandas, NumPy | Data manipulation and analysis |
| Matplotlib, Seaborn | Data visualization |
| PostgreSQL | Database storage and management |
| SQL | Data querying and business analysis |
| Power BI | Interactive dashboard development |
| Gamma | Presentation creation |
| Jupyter Notebook | Python development and analysis |

## Project Workflow

### 1. Data Loading & Exploration
- Imported the CSV dataset into Python using Pandas.
- Examined dataset structure, column names, data types, and dimensions.
- Identified missing values, duplicate records, and inconsistencies.

### 2. Data Cleaning & Preparation
- Handled missing values using appropriate imputation techniques.
- Standardized column names and data formats.
- Created additional features such as customer age groups.
- Prepared the cleaned dataset for further analysis.

### 3. Exploratory Data Analysis (EDA)
- Analyzed customer demographics and purchasing behavior.
- Explored product category and item-level purchasing patterns.
- Examined discount usage and customer spending trends.
- Used visualizations to identify patterns and trends.

### 4. SQL Analysis with PostgreSQL
- Loaded the cleaned dataset into a PostgreSQL database.
- Used SQL queries to answer business-related questions.
- Applied aggregations, filtering, subqueries, CTEs, and window functions.
- Analyzed product popularity, customer segments, and purchasing patterns.

### 5. Power BI Dashboard
- Connected Power BI to the PostgreSQL database.
- Created an interactive dashboard to present key metrics and findings.
- Used charts, filters, and visual elements to explore customer behavior.

### 6. Reporting & Presentation
- Prepared a report summarizing the analysis and key findings.
- Created a presentation using Gamma to communicate the project's insights and conclusions.

## Dashboard

The Power BI dashboard provides an interactive overview of customer shopping behavior, including:

- Customer demographics and age-group distribution
- Purchase patterns across product categories
- Popular products and purchasing trends
- Discount usage and customer spending
- Customer segmentation and shopping preferences

**Dashboard Preview:**

![Customer Behavior Dashboard](powerbi/customer_analysis_dashboard.png)


## Key Results & Insights

The analysis explores:

- Customer purchasing patterns across different product categories.
- The most frequently purchased products within each category.
- Differences in spending behavior across customer age groups.
- The relationship between discounts and purchasing behavior.
- Customer segmentation based on previous purchase history.

*Refer to the report and presentation for the detailed findings.*

## Project Structure

```text
customer_behavior_analysis/
│
├── data/
│   └── customer_shopping_behaviour.csv
│
├── notebooks/
│   └── customer_analysis.ipynb
│
├── sql/
│   └── customer_analysis.sql
│
├── powerbi/
│   ├── customer_behavior.pbix
│   └── customer_analysis_dashboard.png
│
├── report/
│   └── Customer Shopping Behavior Analysis.pdf
│   └── Customer-Shopping-Behavior-Analysis.pptx
│
├── .gitignore
└── README.md
```

## How to Run

### Prerequisites

- Python 3.10 or later
- PostgreSQL
- Power BI Desktop
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/itzzFirenze/customer_behavior_analysis.git
cd customer_behavior_analysis
```

### 2. Create and Activate a Virtual Environment

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary jupyter
```

### 4. Run the Python Notebook

Open the project in VS Code or Jupyter Notebook and run:

```text
notebooks/customer_analysis.ipynb
```

Make sure the dataset is placed in the `data/` directory.

### 5. Set Up PostgreSQL

- Install and open PostgreSQL.
- Create a database named `customer_behavior`.
- Update the database connection credentials in your Python notebook.
- Run the notebook's database loading section to import the cleaned dataset.
- Execute the SQL queries from the `sql/` directory.

### 6. Open the Power BI Dashboard

- Open the `.pbix` file using Power BI Desktop.
- Configure the PostgreSQL connection using your local database credentials.
- Refresh the data if required.

## Author

**Joel Antony**
