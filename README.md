# 🎬 Netflix Data Engineering & Analytics Project

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Data%20Warehouse-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-ETL-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Analytics](https://img.shields.io/badge/Advanced-SQL%20Analytics-00C2FF?style=for-the-badge)

## From Raw Netflix CSV to Clean Relational Tables, SQL Insights & Business-Ready Analytics

</div>

---

## 🌟 Project Snapshot

This project is an end-to-end **Netflix Data Engineering + SQL Analytics** case study.

It takes the raw Netflix titles dataset, loads it into **SQL Server**, cleans and normalizes messy real-world columns, and runs advanced SQL analysis to uncover patterns across directors, genres, countries, movie durations, and content trends.

This is not just a notebook project. It is structured like a professional analytics repo with:

- Python-based extraction and loading
- SQL Server table design
- Data cleaning and normalization
- Analytical SQL queries
- Documentation and setup guide
- GitHub-ready project structure

---

## 🧠 Business Questions Answered

This project answers questions like:

- Which directors created both Movies and TV Shows?
- Which country produces the most comedy movies on Netflix?
- Which director had the most movies added each year?
- What is the average movie duration by genre?
- Which directors created both comedy and horror movies?
- How can messy multi-value fields be normalized for analytics?

---

## 🏗️ Architecture

```text
Raw Netflix CSV
      |
      v
Python + Pandas Extraction
      |
      v
SQL Server Raw Table
      |
      v
SQL Cleaning Layer
      |
      v
Normalized Relational Tables
      |
      v
Advanced SQL Analytics
      |
      v
Business Insights
```

---

## 📁 Repository Structure

```bash
Netflix-Data-Engineering-Analytics/
│
├── data/
│   └── raw/
│       └── netflix_titles.csv
│
├── notebooks/
│   └── 01_extract_load_sql_server.ipynb
│
├── sql/
│   ├── 01_create_raw_table.sql
│   └── 02_transform_and_analyze.sql
│
├── docs/
│   ├── ARCHITECTURE.md
│   └── DATA_DICTIONARY.md
│
├── .github/
│   └── workflows/
│       └── sql-lint.yml
│
├── requirements.txt
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore
└── README.md
```

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python, SQL |
| Data Processing | pandas |
| Database | SQL Server |
| SQL Features | CTEs, Window Functions, Joins, Aggregations, Conditional Logic |
| Notebook | Jupyter Notebook |
| Connectivity | SQLAlchemy, pyodbc |
| Version Control | Git + GitHub |

---

## 🔥 Key Engineering Features

### 1. CSV to SQL Server ETL

The notebook reads the Netflix CSV dataset and loads it into SQL Server using SQLAlchemy.

```python
import pandas as pd
import sqlalchemy as sal

df = pd.read_csv('data/raw/netflix_titles.csv')

engine = sal.create_engine(
    'mssql+pyodbc://SERVER_NAME/DATABASE_NAME?driver=ODBC+Driver+17+for+SQL+Server',
    fast_executemany=True
)
```

---

### 2. Raw Table Design

The raw table stores the original dataset before transformation.

```sql
CREATE TABLE netflix_data (
    show_id VARCHAR(10) PRIMARY KEY,
    type VARCHAR(10),
    title NVARCHAR(200),
    director VARCHAR(250),
    cast VARCHAR(1000),
    country VARCHAR(150),
    date_added VARCHAR(20),
    release_year INT,
    rating VARCHAR(10),
    duration VARCHAR(10),
    listed_in VARCHAR(100),
    description VARCHAR(500)
);
```

---

### 3. Data Normalization

Messy comma-separated fields are converted into clean relational tables.

```sql
SELECT show_id, TRIM(value) AS director
INTO netflix_director
FROM netflix_data
CROSS APPLY STRING_SPLIT(director, ',');
```

Created normalized tables:

- `netflix_director`
- `netflix_country`
- `netflix_cast`
- `netflix_listed_in`
- `netflix`

---

### 4. Advanced SQL Analytics

The project uses SQL concepts commonly required in real data analyst and data engineering roles:

- `ROW_NUMBER()` for deduplication and ranking
- `CTEs` for readable transformation logic
- `STRING_SPLIT()` for normalization
- `CASE WHEN` for conditional aggregation
- `JOINs` across normalized tables
- `GROUP BY` analytics
- `HAVING` filters for advanced segmentation

---

## 📊 Example Insights

### Director Versatility

Find directors who worked on both Movies and TV Shows.

```sql
SELECT nd.director,
       COUNT(DISTINCT CASE WHEN n.type = 'Movie' THEN n.show_id END) AS no_of_movies,
       COUNT(DISTINCT CASE WHEN n.type = 'TV Show' THEN n.show_id END) AS no_of_tvshows
FROM netflix n
INNER JOIN netflix_director nd ON n.show_id = nd.show_id
GROUP BY nd.director
HAVING COUNT(DISTINCT n.type) > 1;
```

### Comedy Market Leader

Find the country with the highest number of comedy movies.

### Yearly Top Directors

Rank directors by number of movies added per year.

### Genre Duration Analysis

Calculate average movie duration across genres.

### Multi-Genre Directors

Identify directors who created both comedy and horror movies.

---

## 🚀 How to Run This Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Netflix-Data-Engineering-Analytics.git
cd Netflix-Data-Engineering-Analytics
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate   # Mac/Linux
.venv\Scripts\activate      # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Create SQL Server table

Open SQL Server Management Studio and run:

```bash
sql/01_create_raw_table.sql
```

### 5. Update the connection string

Open:

```bash
notebooks/01_extract_load_sql_server.ipynb
```

Replace the server and database values:

```python
mssql+pyodbc://YOUR_SERVER/YOUR_DATABASE?driver=ODBC+Driver+17+for+SQL+Server
```

### 6. Load data into SQL Server

Run the notebook from top to bottom.

### 7. Run transformations and analytics

Open SQL Server Management Studio and run:

```bash
sql/02_transform_and_analyze.sql
```

---

## 💼 Skills Demonstrated

This project demonstrates real-world skills for:

- Data Analyst roles
- Data Engineering internships
- SQL portfolio projects
- ETL pipeline development
- Database normalization
- Business intelligence preparation
- Cloud data engineering foundations

---

## 🔮 Future Improvements

- [ ] Add Power BI dashboard
- [ ] Add Tableau dashboard
- [ ] Convert notebook into production Python scripts
- [ ] Add automated data quality checks
- [ ] Add stored procedures for reusable transformations
- [ ] Add Dockerized SQL Server setup
- [ ] Add scheduled ETL workflow
- [ ] Add Python visualizations for executive summary

---

## 👨‍💻 Author

**Waiz Imran**

Cloud Data Engineering Learner | Python + SQL Enthusiast | Building Real-World Data Projects

---

## ⭐ Support

If this project helped you learn SQL, ETL, or data engineering, consider giving it a star.

<div align="center">

### Built with Python, SQL Server, and a Data Engineer mindset 🚀

</div>
