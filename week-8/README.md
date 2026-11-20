# Week 8: Python ETL Pipeline – Data Processing (Role B)

## What I Did

My role was **Data Processing (Role B)**, focusing on preparing and transforming sales data using Python and Pandas.

- Created `transform.py` with four reusable functions:
  - `clean_data()` – removes duplicates, converts dates and handles missing values.
  - `calculate_weekly_aggregates()` – calculates weekly revenue, sales record counts and average values.
  - `calculate_kpis()` – calculates total revenue, unique customers and average order value.
  - `merge_datasets()` – combines sales and customer data using a left join.
- Added error handling to all four functions.
- Tested the functions using sample data, CSV files and Supabase data retrieved through Role A's API functions.

## Key Findings

- Successfully processed 10,118 sales records.
- Generated 183 weekly summaries.
- Total revenue: €2,909,177.98.
- Unique customers: 2,551.
- Average sales record value: €287.53.
- Verified that all sales records were preserved after merging.

## Technical Decisions

- **Data cleaning:** Preserved sales records with missing customer IDs while removing duplicates and records missing essential sales information.
- **Weekly aggregation:** Used Pandas `resample()` and `agg()`.
- **Left join:** Preserved sales records when matching customer information was unavailable.
- **Modular structure:** Kept data processing functions separate from testing scripts to support reuse.

## Files

- `transform.py` – Four reusable functions for data cleaning, weekly aggregation, KPI calculation, and dataset merging.
- `data_processing_tests.ipynb` – Jupyter Notebook for testing data processing functions with sample and real data.
- `test_CSV_transform.py` – Tests of data processing functions using CSV files provided by Role A.
- `test_supabase_transform.py` – Integration test of Roles A and B using data retrieved directly from Supabase.

## Team Results

Our team worked on building an automated ETL pipeline with four roles:

- **Role A – Data Extraction:** Retrieving data from Supabase.
- **Role B – Data Processing:** Cleaning, transforming and aggregating data.
- **Role C – Visualization & Export:** Creating charts and exporting results.
- **Role D – Pipeline Automation:** Connecting the individual components into one automated workflow.

The individual components were developed, and the integration between Roles A, B and C was successfully tested. However, the final automated pipeline was **not fully completed**, as the integration and automation in Role D remained incomplete.

**Team project:** [Supabase API + Python Integration](https://github.com/mariannesisask-afk/urbanstyle-turundus/tree/main/portfolio/week-8)

## Key Learnings

- Improved my skills in writing reusable Python functions and processing data with Pandas.
- Learned to test functions using different data sources and test cases.
- Gained a better understanding of how Python modules work together.
- Learned the importance of clearly defining interfaces between team members' code and testing the complete pipeline.

## AI Usage

I used ChatGPT for guidance on Python and Pandas syntax, function structure, testing and troubleshooting. I reviewed and validated the code using sample data, CSV files and Supabase data.
