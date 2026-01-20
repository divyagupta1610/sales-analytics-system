# Sales Analytics System

## Overview
This project is a Python-based Sales Analytics System developed as part of Module 3.
It processes raw sales transaction data, cleans and validates it, performs analytics,
integrates external product data using an API, and generates a comprehensive report.

## Folder Structure
sales-analytics-system/
├── main.py
├── README.md
├── requirements.txt
├── data/
│   ├── sales_data.txt
│   └── enriched_sales_data.txt
├── output/
│   └── sales_report.txt
└── utils/
    ├── file_handler.py
    ├── data_processor.py
    └── api_handler.py

## Features
- Reads non-UTF-8 encoded sales data files
- Cleans and validates sales transactions
- Performs sales analytics (revenue, region-wise, customers, products, trends)
- Fetches product data from DummyJSON API
- Enriches sales data with API information
- Generates a formatted sales analytics report

## Requirements
- Python 3.x
- requests library

Install dependencies using:
pip install -r requirements.txt

## How to Run
1. Ensure `sales_data.txt` is present in the `data` folder
2. Open `main.py`
3. Run the file using Spyder or terminal:
   python main.py
4. Output files will be generated in:
   - data/enriched_sales_data.txt
   - output/sales_report.txt

## Notes
- Some transactions may not be enriched if product IDs do not match API data
- This is expected behavior and handled gracefully by the system
