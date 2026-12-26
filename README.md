# World Layoffs — Data Cleaning & EDA in MySQL

## Project Overview
An end-to-end SQL data cleaning and exploratory analysis project on global layoffs data. The objective is to transform raw, inconsistent records into a clean, analysis-ready dataset using MySQL.

## Tools Used
- **MySQL** (Data Cleaning & Exploratory Data Analysis)
- **Git & GitHub** (Version Control & Portfolio Documentation)

## Data Cleaning Summary

| Stage | Data Issue | SQL Solution |
| :--- | :--- | :--- |
| **1. Staging** | Risk of modifying raw source data | Created `layoffs_staging` backup table to preserve the original dataset. |
| **2. Deduplication** | Duplicate layoff records | Created `layoffs_staging2` using `ROW_NUMBER()` with `PARTITION BY` across all columns and deleted rows where `row_num > 1`. |
| **3. Standardization** | Leading/trailing spaces, inconsistent labels (`CryptoCurrency`), trailing dot in `United States.`, text dates | Applied `TRIM()`, unified industry names under `Crypto`, stripped punctuation via `TRIM(TRAILING '.')`, and converted `date` to `DATE` using `STR_TO_DATE()` and `ALTER TABLE`. |
| **4. Missing Values** | Blank strings (`''`) and missing `industry` values for known companies | Standardized blanks to `NULL` and populated missing industries using a `SELF JOIN` on matching `company` names (e.g., Airbnb). |
| **5. Data Pruning** | Rows missing both `total_laid_off` and `percentage_laid_off`, plus helper column | Removed unanalyzable null rows to ensure EDA accuracy and dropped the temporary `row_num` column via `ALTER TABLE ... DROP COLUMN`. |

## SQL Techniques Used
- **Data Transformation & DDL:** `CREATE TABLE`, `ALTER TABLE` (`MODIFY` / `DROP COLUMN`), `UPDATE`, `DELETE`
- **Advanced Querying:** Window Functions (`ROW_NUMBER`), `PARTITION BY`, `SELF JOIN`
- **Data Formatting:** `TRIM()`, `STR_TO_DATE()`, `NULL` handling

## Project Roadmap
- [x] **Phase 1:** Data Cleaning & Standardization (`01_data_cleaning.sql`)
- [ ] **Phase 2:** Exploratory Data Analysis & Key Insights (`02_exploratory_data_analysis.sql`)
