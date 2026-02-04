# Demographic-Variations-in-Serum-Creatinine-Levels-A-Retrospective-Analysis-of-EHR-Data

Analyzed EHR data to study creatinine variation across age, gender, and race. Performed QA checks in R including missing values, outliers, and distribution validation. Conducted age–gender and race–age analyses, stored cleaned data in SQL Server, and built interactive Power BI dashboards for insights.

Inspiration : Inspired by the growing impact of chronic kidney disease (CKD), this project explores how serum creatinine—a key indicator of kidney function—varies across age, gender, and race, with particular attention to older adults. The goal was to identify population-level patterns and groups that may show elevated risk based on creatinine levels alone. This work serves as a small prototype analysis, designed to build foundational insights rather than provide clinical conclusions. It can be extended further by incorporating additional CKD-related factors such as albumin, eGFR, comorbidities, and longitudinal trends for deeper clinical understanding.

End-to-End Healthcare Data Pipeline Annotation

Step 1: Uploading EHR Data into R
In this step, raw Electronic Health Record (EHR) data was imported into R for initial exploration. R was used due to its strong data handling capabilities and statistical inspection tools, enabling early detection of missing values and anomalies.

Step 2: Data Management & Cleaning in R
The dataset was cleaned by handling missing values, validating ranges, and standardizing formats. Quality assurance checks ensured clinically plausible values (e.g., creatinine levels) were retained while preserving data integrity.

Step 3: Quality Assurance (QA) Checks
QA checks were performed to confirm that missing values, outliers, and distributions aligned with real-world clinical expectations. For example, high creatinine values were reviewed for plausibility rather than automatically removed.

Step 4: Converting Cleaned Data to CSV
After validation, the cleaned dataset was exported as a CSV file to ensure compatibility across systems. This intermediate format enabled seamless ingestion into relational databases.

Step 5: Loading Data into SQL Server
The CSV file was imported into SQL Server, transforming the dataset into a structured relational format. This step enabled scalable storage, indexing, and efficient querying of healthcare data.

Step 6: SQL Queries & Data Exploration
Basic SQL queries were executed to validate row counts, check missing values, and compute summary statistics. These queries ensured consistency between the R-processed data and the database representation.

Step 7: Importing Data from SQL Server into Power BI
Power BI was connected directly to SQL Server to import curated data. This ensured a single source of truth while enabling live or refreshable analytics.

Step 8: Data Modeling in Power BI
Relationships between tables were defined and optimized using Power BI’s data model. This modeling step ensured accurate aggregations and performant analytics.

Step 9: Measures & DAX Calculations
Custom measures were created to compute KPIs and clinical metrics dynamically. These measures allowed flexible slicing, filtering, and real-time insights across dashboards.

Step 10:Creating meaningful insights through the dashboards created and analysing them further .
