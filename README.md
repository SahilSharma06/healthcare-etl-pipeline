# Healthcare Appointment Data Warehouse: End-to-End ETL Pipeline

An optimized Python and PostgreSQL data engineering pipeline that extracts over 111,000+ transactional clinical records, normalizes missing data anomalies, and loads the records into a highly performant, relational **Star Schema** data warehouse.

## 🏗️ Data Warehouse Architecture
The architecture is designed to enforce data normalization, eliminating text-based metadata redundancy while optimizing analytical execution.

* **`dim_patients`**: Dimension table managing unique patient profile details (`patient_id`, `name`, `sex`, `dob`, `insurance`).
* **`dim_slots`**: Dimension table managing historical clinic availability slots (`slot_id`, `appointment_date`, `appointment_time`, `is_available`).
* **`fact_appointments`**: Central transactional fact table maintaining operational metrics, foreign keys, and event durations.

---

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Data Ingestion & Transformation:** Pandas, NumPy
* **Database Driver:** Psycopg2 (Extras Batch Core)
* **Target Storage:** PostgreSQL RDBMS

---

## 🚀 Key Engineering Challenges Overcome

### 1. Navigating the Pandas Safe-Casting (`int64` vs `object`) Trap
**Challenge:** Cancelled or missed appointments left columns like `waiting_time` and `appointment_duration` with a chaotic mixture of float-based `NaN` and Pandas integer `<NA>` null markers simultaneously. This mixed-type layout forced the internal tracking array to drop back to an generic `object` format, causing safe-casting script failures when running data splits.

**Solution:** Bypassed dataframe column-level allocation guardrails by transforming the rows into standard dictionaries (`.to_dict(orient='records')`). Designed an item-level normalization loop leveraging a tuple-comprehension wrapper (`None if pd.isna(val) else val`). This stripped away Pandas index constraints, delivering native Python types and pure `None` parameters directly to the database driver.

### 2. High-Performance Bulk Load Architecture
**Challenge:** Standard sequential `cursor.execute()` loops require an independent database network round-trip for every row, resulting in unacceptable execution lag profiles across 100k+ data points.

**Solution:** Implemented `psycopg2.extras.execute_batch()`. By decoupling connection initialization into an isolated step and passing structured tuple chunks through a live active connection channel, the entire operational dataset migrates into PostgreSQL in mere seconds.

---

## 📂 Repository Structure
```text
├── notebooks/
│   └── data_pipeline.ipynb  # End-to-End processing ETL notebook
├── .gitignore               # Excludes environment and passwords
├── README.md                # Project documentation
└── requirements.txt         # Replicable python dependencies

## 📊 How to Run and Reproduce Locally

### 1. Download the Datasets
To run this pipeline locally, you must first create a folder named `data/` in your root directory and place the project source CSV files (`appointments.csv`, `patients.csv`, and `slots.csv`) inside it.

### 2. Database Setup
Spin up your local PostgreSQL instance and execute your table initialization script (`CREATE TABLE`) matching the 13-column relational schema configuration for `fact_appointments`.

### 3. Install Dependencies & Run
Ensure your local Python virtual environment is active and run:
```bash
pip install -r requirements.txt