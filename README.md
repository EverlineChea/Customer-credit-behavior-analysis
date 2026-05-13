# Customer-credit-behavior-analysis
End-to-end data analytics project analyzing customer purchasing behavior, credit performance, demographics, and customer experience within a mobile device financing business. Integrated Sales, Credit, Income, Demographic, and Survey datasets to generate insights on financing trends, risk exposure, product performance, and customer satisfaction.

# Project Overview

This project involved cleaning, transforming, validating, and merging multiple datasets using Loan ID as the primary key to create a unified analytical dataset for business intelligence and reporting.

The analysis focuses on:

Customer financing behavior
Sales and product performance
Credit portfolio trends
Income and demographic segmentation
Customer satisfaction and NPS insights
Operational and support experience analysis
# Data Cleaning & Transformation
# Sales and Customer Data
Standardized and cleaned datasets using Loan ID as the unique identifier
Removed invalid values, duplicates, and blank records
Trimmed and standardized column names
Processed mixed date formats using flexible datetime parsing
Calculated customer age from DOB and account creation date
Created:
Age
Age Bands
Income Bands
Aggregated income-related fields into average monthly income
Maintained Sales dataset as the base table using left joins
# Credit Data
Merged datasets using Loan ID
Converted all date columns to datetime format
Created year_month field for trend analysis
Removed duplicates and empty columns
Validated joins and handled missing values
# Survey Data

Customer experience and NPS survey data was cleaned and standardized, including:

NPS score analysis
Customer satisfaction metrics
Payment delay experiences
Support accessibility challenges
Device performance feedback
App usage behavior
Preferred communication channels
Phone lock/payment issue tracking
# Key Analysis Areas
Credit portfolio performance analysis
Customer repayment and financing behavior
Product family sales analysis
Demographic segmentation by age and income
Customer satisfaction and NPS analysis
Support and operational issue identification
Trend analysis using monthly reporting metrics
# Tools & Technologies
Python (Pandas, NumPy, Matplotlib)
Excel
Jupyter Notebook
# Key Insights Generated
Financing drives the majority of device purchases
Samsung products dominate sales volume
Credit exposure is concentrated within high-volume financed products
Customer behavior varies significantly across income and age bands
Survey feedback highlighted support responsiveness and payment reflection delays as key customer pain points
NPS and satisfaction metrics provided insights into customer loyalty and service quality
# Business Value

The project demonstrates how integrated customer, sales, credit, and survey data can be transformed into actionable insights that support:

Risk management
Customer experience improvement
Portfolio monitoring
Product strategy
Data-driven operational decision-making
