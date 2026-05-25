# 📘 README.md

# Food Delivery Data Integration Project

## 📌 Overview

The **Food Delivery Data Integration Project** is an end-to-end ETL and analytics pipeline built using Python and Pandas. The project integrates multiple heterogeneous data sources into a single unified dataset for business analytics and reporting.

The project demonstrates:

* Multi-format data extraction
* Data cleaning and transformation
* Relational joins using Pandas
* Feature engineering
* Analytical reporting

---

# 🚀 Objectives

* Extract data from PDF, JSON, and DOCX files
* Clean and standardize datasets
* Merge multiple datasets using LEFT JOIN
* Generate analytical insights
* Export a final analytics-ready dataset

---

# 🗂️ Data Sources

| File         | Format | Description                      |
| ------------ | ------ | -------------------------------- |
| `orders.pdf` | PDF    | Transactional order data         |
| `users.json` | JSON   | User master dataset              |
| `resto.docx` | DOCX   | Restaurant SQL INSERT statements |

---

# 🏗️ Technology Stack

## Programming Language

* Python 3

## Libraries Used

* pandas
* numpy
* pdfplumber
* python-docx
* json
* regex (`re`)

---

# 📊 Project Workflow Flowchart

```text
                ┌──────────────────────┐
                │   orders.pdf         │
                │ (Order Transactions) │
                └──────────┬───────────┘
                           │
                           ▼
                 Extract PDF Tables
                           │
                           ▼
                    Orders DataFrame
                           │
────────────────────────────────────────────────────────

                ┌──────────────────────┐
                │    users.json        │
                │   (User Details)     │
                └──────────┬───────────┘
                           │
                           ▼
                    Load JSON Data
                           │
                           ▼
                     Users DataFrame
                           │
────────────────────────────────────────────────────────

                ┌──────────────────────┐
                │     resto.docx       │
                │ SQL INSERT Statements│
                └──────────┬───────────┘
                           │
                           ▼
                    Parse SQL Data
                           │
                           ▼
                 Restaurants DataFrame
                           │
────────────────────────────────────────────────────────

                           ▼
                 Data Cleaning & Conversion
                           │
                           ▼
                    LEFT JOIN Operations
                           │
                           ▼
                 Unified Final Dataset
                           │
                           ▼
                  Business Analytics
                           │
                           ▼
                 Export CSV Dataset
```

---

# 🔗 Dataset Merge Flow

```text
        Orders Dataset
              │
              │ LEFT JOIN ON user_id
              ▼
        Orders + Users
              │
              │ LEFT JOIN ON restaurant_id
              ▼
  Orders + Users + Restaurants
              │
              ▼
       Final Integrated Dataset
```

---

# ⚙️ ETL Pipeline Flowchart

```text
        ┌─────────────┐
        │   EXTRACT   │
        └──────┬──────┘
               │
   ┌───────────┼───────────┐
   ▼           ▼           ▼
 PDF Data   JSON Data   DOCX SQL Data

               │
               ▼

        ┌─────────────┐
        │ TRANSFORM   │
        └──────┬──────┘
               │
   ┌───────────┼───────────┐
   ▼           ▼           ▼
Clean Data  Convert Types  Handle Nulls

               │
               ▼

        ┌─────────────┐
        │    LOAD     │
        └──────┬──────┘
               │
               ▼
      Final CSV Dataset
```

---

# 🔄 Detailed Workflow

## Step 1 — Extract Orders Data from PDF

* Extract tabular data using `pdfplumber`
* Convert tables into DataFrame
* Handle inconsistent rows

### Extracted Columns

* order_id
* user_id
* restaurant_id
* order_date
* total_amount

---

## Step 2 — Load Users Data from JSON

* Read JSON file
* Convert JSON records into DataFrame

### Extracted Columns

* user_id
* name
* city
* membership

---

## Step 3 — Parse Restaurant Data from DOCX

* Read SQL INSERT statements
* Parse using Regex
* Create restaurant DataFrame

### Extracted Columns

* restaurant_id
* restaurant_name
* cuisine
* rating

---

## Step 4 — Data Cleaning & Transformation

### Operations Performed

* Data type conversion
* Date formatting
* Null handling
* Numeric conversion
* Text cleaning

---

## Step 5 — Merge Datasets

### Orders LEFT JOIN Users

```python
orders_df.merge(users_df, on='user_id', how='left')
```

### Result LEFT JOIN Restaurants

```python
merged_df.merge(resto_df, on='restaurant_id', how='left')
```

---

# 📈 Derived Columns Created

| Column       | Description         |
| ------------ | ------------------- |
| year         | Order year          |
| month        | Order month         |
| month_name   | Month name          |
| day_of_week  | Weekday             |
| quarter      | Quarter             |
| week_of_year | Week number         |
| is_weekend   | Weekend flag        |
| season       | Season category     |
| order_size   | Order value segment |

---

# 📊 Business Questions Solved

The project answers:

* Total orders by Gold members
* Revenue by city
* Average order value
* Distinct users count
* Orders from highly rated restaurants
* Top revenue city analysis

---

# 🔍 Data Quality Checks

Performed checks:

* Missing value analysis
* Schema validation
* Type checking
* Dataset consistency checks

---

# 💾 Final Output

```bash
final_food_delivery_dataset.csv
```

The final dataset is ready for:

* Data Analytics
* Dashboarding
* Machine Learning
* Business Intelligence
* Reporting

---

# 📂 Final Dataset Columns

```text
order_id
order_date
user_id
name
city
membership
restaurant_id
restaurant_name
cuisine
rating
total_amount
year
month
month_name
day_of_week
quarter
week_of_year
is_weekend
season
order_size
```

---

# ▶️ How to Run

## Install Dependencies

```bash
pip install pdfplumber python-docx pandas numpy
```

---

## Place Input Files

Keep the following files in the project directory:

```text
orders.pdf
users.json
resto.docx
```

---

## Run the Notebook

Use:

* Jupyter Notebook
* Google Colab
* VS Code

Run all notebook cells sequentially.

---

# 🧠 Key Learning Outcomes

This project helps in learning:

* ETL pipeline development
* Multi-source data integration
* PDF extraction
* SQL parsing with Regex
* Data cleaning using Pandas
* Relational joins
* Feature engineering
* Business analytics

---

# 📌 Use Cases

* Data Engineering Projects
* Portfolio Projects
* Hackathons
* Academic Projects
* Python Analytics Practice

---

# 🚀 Future Enhancements

Possible improvements:

* Power BI dashboard integration
* SQL database storage
* Streamlit dashboard deployment
* Real-time API integration
* Automated ETL scheduling

---

# ✅ Conclusion

This project successfully demonstrates an end-to-end data integration pipeline that combines data from multiple file formats into a unified analytical dataset.

The project showcases practical skills in:

* Data Extraction
* Data Transformation
* Data Merging
* Analytics
* Feature Engineering
* Business Intelligence

---

# 👨‍💻 Author

**THALAMANCHI LAVANYA**

Food Delivery Data Integration Project using Python & Pandas.
