# MySQL Codes

A comprehensive structured repository containing my SQL learning journey, covering everything from fundamental relational database concepts to advanced querying techniques and real-world portfolio projects.

## 📌 Repository Overview

This repository serves as a step-by-step guide and personal code portfolio for MySQL. It is organized sequentially across three proficiency levels—Beginner, Intermediate, and Advanced—concluding with comprehensive portfolio projects applied to real-world data.

## 📂 Folder Structure & Contents

### 1. 🟢 Beginner Modules
*   **Database Creation:** Initial setup and schema creation using mock data (`Parks and Rec` database).
*   **Core Querying:** Fundamental retrieval techniques using `SELECT` and filtering with `WHERE` clauses.
*   **Data Aggregation:** Conditional filtering layouts comparing `HAVING` vs `WHERE` clauses.
*   **Data Control:** Data formatting basics utilizing `LIMIT` and column `ALIASING`.

### 2. 🟡 Intermediate Modules
*   **Data Merging:** Combining datasets horizontally using various `JOINS` (Inner, Left, Right, Outer).
*   **Data Stacking:** Vertical merging of query results using `UNIONS`.
*   **String Manipulation:** Cleaning and formatting text fields using native `String Functions`.
*   **Conditional Logic:** Implementing control-flow logic within queries using `CASE` statements.
*   **Complex Queries:** Nesting logical queries inside larger statements via `Subqueries`.
*   **Analytical Functions:** Advanced data analysis across rows using `Window Functions` (e.g., `ROW_NUMBER`, `RANK`).

### 3. 🔴 Advanced Modules
*   **Common Table Expressions (CTEs):** Writing cleaner, modular queries using named temporary result sets.
*   **Temporary Tables:** Creating session-specific `Temp Tables` for staging complex data processing steps.
*   **Stored Procedures:** Writing reusable, executable SQL code blocks for automated routines.
*   **Triggers & Events:** Automating actions on table modifications and scheduling database events.

### 4. 💼 Portfolio Projects (Using `layoffs.csv`)
*   **017_Portfolio Project - Data Cleaning.sql:** End-to-end cleaning workflow on the raw global layoffs dataset. Includes removing duplicates, standardizing text, handling null values, and dropping irrelevant columns.
*   **018_Portfolio Project - EDA.sql:** In-depth Exploratory Data Analysis (EDA) to uncover trends, company layoffs patterns, and timelines from the cleaned dataset.


The project made is file 017 and 018 are punlished in this repository 

https://github.com/SHASHANKBHATT03/World_Layoffs_Data_Engineering_and_EDA_using_MYSQL


      # 🛠️ How to Use This Repository

1.  **Database Setup:** Run `001_Beginner - Parks_and_Rec_Create_db.sql` first to build your baseline local database.
2.  **Portfolio Data:** For scripts `017` and `018`, import the provided `layoffs.csv` file into your SQL environment before execution.
3.  **Sequential Learning:** Follow the file naming numbers (`001` to `018`) to view the progressive difficulty curve.
