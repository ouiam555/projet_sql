# Superstore — SQL Data Pipeline

SQL-based data modeling pipeline for the Superstore dataset. Reads cleaned CSV data, normalizes it into relational tables, and loads it into PostgreSQL.

## Overview

This project transforms a flat Superstore dataset into a normalized relational database with proper foreign key relationships, ready for SQL analytics.

## Tech Stack

**Python** · **Pandas** · **SQLAlchemy** · **PostgreSQL**

## Pipeline Architecture

```
store.csv (cleaned)
       ↓
Python + Pandas (normalization)
       ↓
PostgreSQL tables:
  ├── regions      (627 unique postal zones)
  ├── customers    (793 unique clients)
  ├── categories   (3 product categories)
  ├── products     (1,861 unique products)
  ├── orders       (4,922 unique orders)
  └── order_details (fact table)
```

## Project Structure

```
├── sql_pipeline.ipynb   # Full pipeline notebook
└── projet.csv           # Input dataset (cleaned Superstore)
```

## How to Run

1. Set up a PostgreSQL database named `superstore_db`
2. Update connection credentials in the notebook
3. Run all cells in `sql_pipeline.ipynb`
