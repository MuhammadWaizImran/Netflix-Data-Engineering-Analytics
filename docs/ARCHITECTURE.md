# Project Architecture

```text
Netflix CSV Dataset
        |
        v
Jupyter Notebook Extraction Layer
        |
        v
SQL Server Raw Table: netflix_data
        |
        v
Cleaning + Normalization SQL
        |
        +--> netflix_director
        +--> netflix_country
        +--> netflix_cast
        +--> netflix_listed_in
        +--> netflix
        |
        v
Business Analytics Queries
```

## Pipeline Stages

1. Load the raw CSV using Python and pandas.
2. Push data into SQL Server using SQLAlchemy and pyodbc.
3. Clean duplicate and missing records.
4. Normalize multi-value fields into relational tables.
5. Run advanced SQL analytics using joins, CTEs, aggregations, and window functions.
