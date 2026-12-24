# Data Engineering Journey

My journey learning Data Engineering - SQL, Databases, Python, ETL

## Projects

### 1. Library Management System - `library.sql`
A simple relational database for a library.
- Tables: Books, Members, Borrowed
- Skills: CREATE TABLE, INSERT, JOIN, FOREIGN KEY

### 2. University Student Data Warehouse - `university_data_warehouse.sql`
A simple Data Warehouse using a Star Schema.

**Why a Warehouse?**
Normal databases are for daily operations. A warehouse is for reporting and analysis.

**Design:**
- `dim_students` - Who is studying
- `dim_courses` - What they study
- `dim_time` - When they study
- `fact_enrollments` - The center table with marks, grades

**Skills:** Star Schema, Dimension Tables, Fact Table, Analytical Queries, GROUP BY, AVG

## Tech Used
SQL, GitHub, Database Design
