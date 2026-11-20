# Week 8: Python ETL Pipeline – Data Processing (Role B)

## What I Did

- Created `transform.py` with four reusable data processing functions using Python and Pandas.
- Implemented `clean_data()` to remove duplicate rows, convert dates and handle missing values.
- Developed `calculate_weekly_aggregates()` to calculate weekly revenue, sales record counts and average values.
- Created `calculate_kpis()` to calculate total revenue, unique customers and average order value.
- Used `merge_datasets()` to combine sales and customer data using `customer_id` and a left join.
- Added error handling to all four functions.
- Tested the functions with sample data, CSV files and data retrieved from Supabase using Role A's API functions.

## Key Findings

- Successfully processed 10,118 sales records.
- Generated 183 weekly summaries.
- Total revenue: €2,909,177.98.
- Unique customers: 2,551.
- Average sales record value: €287.53.
- Confirmed that all sales records were preserved after merging the datasets.

## Technical Decisions

- **Data cleaning:** Removed duplicates and rows missing essential sales information while preserving records with missing customer IDs.
- **Weekly aggregation:** Used Pandas `resample()` and `agg()` to calculate weekly metrics.
- **KPI calculation:** Returned the three main indicators as a Python dictionary.
- **Left join:** Preserved sales records even when customer information was missing.
- **Error handling:** Used `try/except` blocks to identify and report errors.
- **Modular structure:** Kept the processing functions separate from the testing scripts for reuse in the automated pipeline.

## Key Learnings

- Improved my understanding of creating reusable Python functions.
- Practiced data cleaning, aggregation and merging with Pandas.
- Learned to test functions with both sample and real-world data.
- Gained a better understanding of how separate Python modules work together in an ETL pipeline.
- Learned the importance of testing the integration between different team members' code.

## AI Usage

I used ChatGPT for guidance on Python and Pandas syntax, function structure, error handling, testing and troubleshooting. I reviewed and tested the resulting code using sample data, CSV files and Supabase data.


## Teamwork

- [Supabase API + Python Integration](https://github.com/mariannesisask-afk/urbanstyle-turundus/tree/main/portfolio/week-8)
