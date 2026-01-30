# CSCN8245 – Lab 2: # CSCN8245 – Lab 2: Data Collection and Pre-processing


## Project Overview

This project implements an end-to-end data engineering workflow following the concepts introduced in Week 3 and Lab 3.
The notebook demonstrates how raw transactional data can be ingested, profiled, cleaned, transformed, feature-engineered,
aggregated, and serialized for downstream analytics and machine learning use cases.

The goal of this lab is not model building, but to practice building a clear, reproducible, and well-structured
data pipeline that reflects real-world data engineering practices.

---

## Pipeline Steps

The notebook (`8245_lab2.ipynb`) follows a step-by-step pipeline:

1. **Data Ingestion**  
   Load raw transaction data from a CSV source.

2. **Data Profiling**  
   Inspect data types, missing values, and basic statistics to understand data quality before cleaning.

3. **Data Cleaning**  
   Standardize coupon codes, handle missing or invalid values, and ensure consistent formats.

4. **Data Transformation**  
   Apply business rules to map coupon codes to numeric discount rates and compute final prices.

5. **Feature Engineering**  
   Create derived features such as transaction-level revenue and time-based features
   (e.g., days since purchase).

6. **Mini-Aggregation**  
   Aggregate transaction-level data to compute total revenue by shipping city.

7. **Serialization**  
   Persist processed outputs to disk for reuse:
   - Aggregated JSON summary
   - (Optional) Enriched transaction-level CSV

---

## Repository Structure

