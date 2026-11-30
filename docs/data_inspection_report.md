# CivicPulse-AI: Exploratory Data Inspection & Profiling Report

## 1. Executive Summary
This report documents the initial inspection, schema validation, and data quality profiling of the four civic governance datasets collected for Bengaluru city under the **CivicPulse-AI** project. 

The goal of this profiling phase is to establish a clear baseline of the raw data assets, identify anomalies and formatting artifacts, and outline the necessary cleaning transformations before feature engineering and predictive modeling.

---

## 2. Dataset Inventory & Summary Metrics

| Dataset | File Name | Rows | Columns | Missing Values | Duplicate Rows | Primary Entity / Granularity |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **BBMP Grievances** | `bbmp_grievances.csv` | 126,974 | 8 | 162 | 0 | Individual Citizen Grievance |
| **Fix My Street** | `fix_my_street.csv` | 198 | 6 | 340 | 0 | Ward & Constituency Aggregates |
| **Road Crashes (2007–2025)** | `road_crashes_2007_2025.csv` | 19 | 5 | 0 | 0 | Yearly City-Wide Crash Totals |
| **Ward Master Information** | `ward_information.csv` | 198 | 7 | 0 | 0 | Official BBMP Ward Master Directory |

---

## 3. Schema & Column Profiles

### 3.1 BBMP Grievances (`bbmp_grievances.csv`)
* **Records:** 126,974 rows
* **Columns:**
  - `Complaint ID` (`int64`): Unique numerical identifier for the grievance ticket.
  - `Category` (`object`): High-level civic domain (e.g., Electrical, Solid Waste / Garbage, Road Maintenance, Veterinary, Forest).
  - `Sub Category` (`object`): Specific issue description (e.g., "Street Light Not Working", "Garbage dump", "footpath encroachment").
  - `Grievance Date` (`object`): Timestamp string of grievance registration.
  - `Ward Name` (`object`): Name of the administrative ward where the issue was reported.
  - `Grievance Status` (`object`): Lifecycle status (e.g., "Registered", "Resolved").
  - `Staff Remarks` (`object`): Internal administrative notes (e.g., "1st Assignment Based on Ward Mapping").
  - `Staff Name` (`object`): Assigned officer name and designation (e.g., "syed zameer/JE", "Marshal Ward No 27/Marshal").

### 3.2 Fix My Street (`fix_my_street.csv`)
* **Records:** 198 rows
* **Columns:**
  - `Ward #` (`int64`): Numerical identifier of the ward (1 to 198).
  - `Ward Name` (`object`): Name of the ward.
  - `Constituency` (`object`): Assembly constituency the ward belongs to.
  - `Complaints` (`int64`): Number of complaints logged in that ward.
  - `Constituency Level` (`object`): Assembly constituency name (only populated for 28 rows).
  - `Complaint Count` (`float64`): Total complaints across the entire constituency (only populated for 28 rows).

### 3.3 Road Crashes (`road_crashes_2007_2025.csv`)
* **Records:** 19 rows (Annual data from 2007 to 2025)
* **Columns:**
  - `Year` (`int64`): Calendar year.
  - `Fatal Road Accidents` (`int64`): Number of fatal accidents reported.
  - `Killed` (`int64`): Total fatalities resulting from crashes.
  - `Non-Fatal Road Accidents` (`int64`): Number of non-fatal accidents reported.
  - `Total` (`int64`): Total reported road accidents (`Fatal + Non-Fatal`).

### 3.4 Ward Master Information (`ward_information.csv`)
* **Records:** 198 rows (Ground-truth master reference for Bengaluru wards)
* **Columns:**
  - `Ward No` (`int64`): Official BBMP ward number (1 to 198).
  - `Ward Name` (`object`): Official ward name.
  - `BBMP Zone Name` (`object`): Administrative zone (e.g., Yelahanka, Bommanahalli, South, West, East, Mahadevapura).
  - `BBMP Division` (`object`): Division name.
  - `BBMP Sub Division` (`object`): Sub-division name.
  - `Assembly constituency` (`object`): State legislative constituency.
  - `MP Constituency` (`object`): Parliamentary constituency (Bangalore North, Bangalore South, Bangalore Central, Chikballapur).

---

## 4. Key Data Quality Findings & Identified Issues

### 4.1 Double File Extension Fixed (`fix_my_street.csv.csv`)
* **Issue:** The raw file on disk was named `fix_my_street.csv.csv` with a redundant `.csv` extension. When dynamically loaded with `Path.stem`, it produced `fix_my_street.csv` as the dataset name instead of `fix_my_street`.
* **Fix Applied:** Renamed `fix_my_street.csv.csv` to `fix_my_street.csv`.

### 4.2 Number Parsing with Thousands Separators
* **Issue:** In `road_crashes_2007_2025.csv`, counts over 1,000 (such as `"7,469"` and `"8,426"`) contained commas. Standard CSV reading inferred these columns as `object` (string) rather than integer, preventing immediate mathematical operations.
* **Fix Applied:** Configured `pd.read_csv(..., thousands=',')` in the ingestion pipeline, ensuring all accident count columns parse directly into `int64`.

### 4.3 Python Comparison Bug in Inspection Script
* **Issue:** The notebook previously evaluated `elif file.suffix.lower() is [".xlsx", ".xls"]:`. In Python, the `is` keyword checks object identity and always evaluates to `False` against a list literal, triggering a `SyntaxWarning`.
* **Fix Applied:** Changed to `elif file.suffix.lower() in [".xlsx", ".xls"]:`.

### 4.4 Mixed Granularity in Fix My Street
* **Issue:** In `fix_my_street.csv`, ward-level data (198 rows) and constituency-level totals (28 rows) were concatenated side-by-side in the same spreadsheet. This caused columns 5 and 6 (`Constituency Level` and `Complaint Count`) to have 170 empty rows (`NaN`), accounting for all 340 missing values in this file.
* **Remediation Plan:** During preprocessing, decouple this file into:
  1. `ward_complaints`: `['Ward #', 'Ward Name', 'Constituency', 'Complaints']` (198 rows, 0 NaNs).
  2. `constituency_complaints`: `['Constituency Level', 'Complaint Count']` (28 rows, 0 NaNs).

### 4.5 Missing Values in BBMP Grievances
* **Issue:** Exactly 54 rows in `bbmp_grievances.csv` have missing values across `Grievance Status`, `Staff Remarks`, and `Staff Name` (162 nulls total).
* **Observation:** These 54 records represent newly submitted tickets that had not yet undergone first-level triage or officer assignment.

### 4.6 Truncated Timestamps (`Grievance Date`)
* **Issue:** `Grievance Date` contains values like `39:00.0`, `36:00.0`, `35:00.0`, which are minutes and seconds (`mm:ss.0`) without full year-month-day components due to upstream spreadsheet formatting truncation.
* **Remediation Plan:** Use `bbmp_grievances` for category, frequency, and ward-level distribution analysis; temporal time-series trends should be complemented by `road_crashes_2007_2025.csv` and annual aggregates.

### 4.7 Entity Resolution & Ward Name Normalization
* **Issue:** Ward names exhibit slight spelling variations across sources (e.g., `"Banasavadi"` in Fix My Street vs. `"Banaswadi"` in BBMP Grievances and Ward Master).
* **Remediation Plan:** Use `ward_information.csv` (`Ward No` and canonical `Ward Name`) as the authoritative entity master. Standardize ward names using string normalization (lowercase, strip whitespace, remove suffixes like "Ward") and fuzzy string matching (Levenshtein distance).

---

## 5. Next Steps for CivicPulse-AI Pipeline

1. **`02_data_cleaning.py` / `02_data_cleaning.ipynb`:**
   - Separate `fix_my_street` into clean ward and constituency tables.
   - Clean and standardize ward names using the `ward_information.csv` dictionary.
   - Impute or tag unassigned tickets in `bbmp_grievances.csv`.
2. **Feature Store / Processed Layer:**
   - Save clean datasets in `data/processed/` in Parquet or clean CSV format.
3. **Exploratory Data Analysis (EDA) & Ward Risk Scoring:**
   - Compute ward-level composite civic burden scores (combining grievances, road incidents, and infrastructure issues).
