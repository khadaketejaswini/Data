
# 🐍 CSV-to-SQL Loader

A Python utility to **automatically load CSV data into a SQL table**, demonstrating a lightweight ETL workflow for data engineering tasks.

---

## 📘 Overview

This project explores a common real-world task: **moving data from CSV files into SQL databases efficiently**.

The utility:

* Reads a `.csv` file
* Dynamically creates a SQL table based on CSV headers
* Inserts all rows into the database automatically

It’s ideal for learning ETL fundamentals, automating small workflows, or building a foundation for larger data pipelines.

---

## ⚙️ Features

✅ Reads any well-structured CSV file

✅ Automatically creates the SQL table if it doesn’t exist

✅ Works with SQLite (default), PostgreSQL, MySQL, or SQL Server

✅ Uses `pandas` and `SQLAlchemy` for fast and reliable loading

✅ Simple CLI usage for quick data ingestion

✅ Easy to extend with logging, validation, or batch inserts

---

## 🧩 Example

**Input (`data.csv`):**

```csv
id,name,age,city
1,John,29,New York
2,Sarah,34,Los Angeles
3,Michael,25,Chicago
```

**Output (SQL Table `people`):**

| id | name    | age | city        |
| -- | ------- | --- | ----------- |
| 1  | John    | 29  | New York    |
| 2  | Sarah   | 34  | Los Angeles |
| 3  | Michael | 25  | Chicago     |

---

## 🧰 Installation & Setup

1. **Clone the repository**

```bash
git clone https://github.com/yourusername/csv-to-sql-loader.git
cd csv-to-sql-loader
```

2. **Install dependencies**

```bash
pip install pandas sqlalchemy
```

---

## 🚀 Usage

```bash
python csv_to_sql.py data.csv my_table_name
```

By default, this will:

* Read `data.csv`
* Create `data.db` (SQLite database)
* Create a table called `my_table_name`
* Insert all CSV rows into the table

---

## 💻 Example Code

```python
import pandas as pd
from sqlalchemy import create_engine
import sys

def csv_to_sql(csv_file, table_name, db_name='data.db'):
    engine = create_engine(f'sqlite:///{db_name}')
    df = pd.read_csv(csv_file)
    df.to_sql(table_name, engine, if_exists='replace', index=False)
    print(f"✅ Loaded {len(df)} rows from {csv_file} into {table_name} in {db_name}")

if __name__ == '__main__':
    if len(sys.argv) < 3:
        print("Usage: python csv_to_sql.py <csv_file> <table_name>")
    else:
        csv_to_sql(sys.argv[1], sys.argv[2])
```

---

## 🔍 Future Enhancements

* Add **CLI options** for database type and credentials
* Implement **batch inserts** for large datasets
* Add **logging and error handling**
* Support **cloud-based data warehouses** (BigQuery, Snowflake)

---

## 🧠 Concepts Demonstrated

* Python + SQL integration
* ETL fundamentals: Extract → Load
* Schema inference from CSV headers
* Lightweight automation for data pipelines

---



`#Python` `#SQL` `#ETL` `#DataEngineering` `#Automation` `#Pandas` `#SQLite`


