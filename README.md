# Job Postings Analytics using MS SQL Server 🚀  

This project is an end-to-end SQL Server implementation for analyzing **job postings data**. It demonstrates my ability to design relational schemas, ingest and normalize raw data, parse and standardize salary information, and build analytical SQL queries to extract **business insights** such as salary benchmarks, hiring patterns, and remote work trends.  

---

## 📌 Project Objectives  
- Design a robust database schema to store job postings with details like job title, company, salary, benefits, commute, and remote/on-site flexibility.  
- Clean and normalize raw data for analysis, including parsing free-text salary ranges into structured numeric fields.  
- Write advanced SQL queries to answer real-world business questions about hiring trends.  
- Apply T-SQL features like **CTEs, window functions, data type conversions, conditional logic, and text search** to extract insights.  
- Build a foundation for integrating this SQL dataset with BI tools like **Power BI** or **Tableau** for visualization.  

---

## 🗂️ Database Schema  

The project revolves around a single main table: **`JOBS_DATA`**.  

| Column | Type | Description |  
|--------|------|-------------|  
| index | INT | Internal identifier (later replaced with PK) |  
| job_id | NVARCHAR(255) | Unique job posting ID |  
| title | NVARCHAR(255) | Job title |  
| company_name | NVARCHAR(255) | Company name |  
| location | NVARCHAR(255) | Job location |  
| via | NVARCHAR(100) | Posting source (LinkedIn, Indeed, etc.) |  
| description | NVARCHAR(MAX) | Full job description text |  
| description_tokens | NVARCHAR(MAX) | Pre-tokenized keywords for fast search |  
| extensions | NVARCHAR(MAX) | JSON-like array of job benefits (healthcare, insurance, etc.) |  
| posted_at | DATETIME2 | Job posting date |  
| date_time | DATETIME2 | Data collection timestamp |  
| schedule_type | NVARCHAR(100) | Employment type (Full-time, Contract, Internship) |  
| work_from_home | BIT | Remote indicator (1=Remote, 0=On-site) |  
| salary | NVARCHAR(100) | Raw salary text string |  
| salary_min / salary_max / salary_avg | FLOAT | Parsed numeric salary values |  
| salary_hourly | FLOAT | Hourly equivalent (if applicable) |  
| salary_yearly | FLOAT | Yearly equivalent (if applicable) |  
| salary_standardized | FLOAT | Final standardized salary value |  
| commute_time | NVARCHAR(50) | Estimated commute time in minutes |  

🔑 **Primary key**: `job_id`  
⚡ **Indexes recommended**: `title`, `company_name`, `posted_at`, `salary_standardized`, `via`  

---

## 📥 Data Ingestion  

- Inserted **130+ job postings** from multiple roles (Software Engineer, Data Analyst, ML Engineer, Product Manager, DevOps Engineer, UX Designer, etc.).  
- Captured both raw text fields (`salary`, `extensions`, `description`) and preprocessed fields (`salary_avg`, `salary_standardized`).  
- Converted commute times from text (`"45 mins"`) to integers for classification.  
- Standardized pay formats:  
  - Hourly → Yearly using 2080 hours/year assumption.  
  - Salary ranges → Average computed from `min` and `max`.  
  - Salary tiering into **High, Medium, Low** bands.  

---

## 🧮 Analytical Queries  

### 🔹 Data Integrity & Quality Checks  
- Count total records and detect duplicates based on `job_id`.  
- Identify missing or inconsistent salary entries.  

### 🔹 Salary Analysis  
- Compute **average standardized salary** by schedule type and remote status.  
- Compare **hourly vs yearly salaries** across postings.  
- Rank job titles by **average salary** using window functions (`RANK()`).  
- Salary tier classification (`High > 120k`, `Medium 80k–120k`, `Low < 80k`).  

### 🔹 Company & Market Insights  
- Identify **top companies** by number of postings.  
- Find **top posting platforms** (`via`) contributing to highest salary roles.  
- Detect companies with repeated/duplicate job postings.  

### 🔹 Remote Work & Commute  
- Calculate proportion of **remote roles by job title**.  
- Filter for **developer jobs** requiring on-site work and group by location.  
- Categorize commute times into **Short, Medium, Long** buckets.  

### 🔹 Role Classification  
- Extract **Data/AI/ML-related roles** from `description_tokens` using text matching.  
- Use LIKE filters and token analysis for job title clustering.  

### 🔹 Advanced SQL Features  
- **CTEs** for modular queries (e.g., filtering high-paying roles first, then ranking).  
- **Window functions** (`RANK`, `ROW_NUMBER`) for salary comparisons.  
- **TRY_CAST** for safe numeric conversion of salary and commute fields.  
- **DATEADD & DATEDIFF** for analyzing job recency.  
- **NEWID()** for random row sampling.  

---

## 📊 Insights Generated  

- **Remote Work:** Some job titles (e.g., Data Scientist, ML Engineer) have >70% remote opportunities.  
- **Salary Trends:** Hourly wages converted to yearly showed competitive parity with full-time salaries in many roles.  
- **Top Companies:** Certain companies dominated hiring for Software Engineers & Analysts.  
- **Commute:** Jobs with longer commute times (>60 min) were often associated with mid-range salaries.  
- **Role Identification:** 20%+ of roles had strong alignment with **AI/ML/Data** keywords.  

---

## 🛠️ Tech Stack  

- **Database:** Microsoft SQL Server  
- **Query Language:** T-SQL  
- **Core SQL Features Used:**  
  - Schema & DDL (`CREATE TABLE`, constraints)  
  - DML (`INSERT`, `UPDATE`, `DELETE`)  
  - Aggregations (`GROUP BY`, `HAVING`)  
  - Advanced (`CTE`, `WINDOW FUNCTIONS`, `TRY_CAST`, `DATEADD`, `DATEDIFF`)  
  - Text Processing (`LIKE`, tokens, case logic)  

---

## 📈 Sample Query  

```sql
-- Top 5 job titles with highest proportion of remote opportunities
SELECT TOP 5 title,
       ROUND(SUM(CASE WHEN work_from_home = 1 THEN 1 ELSE 0 END) * 1.0 / COUNT(*), 3) AS remote_ratio
FROM JOBS_DATA
GROUP BY title
HAVING COUNT(*) > 3
```

---

## 🚀 Future Enhancements  
- Add **indexes** on high-usage columns for faster query performance.  
- Normalize `extensions` into a separate `job_benefits` table using `OPENJSON`.  
- Implement **Full-Text Search** for more accurate role classification.  
- Automate ETL with **Python + SQL Stored Procedures** for salary parsing.  
- Build a **Power BI dashboard** for salary trends, role insights, and remote work analytics.  

  

ORDER BY remote_ratio DESC;

