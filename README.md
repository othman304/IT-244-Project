# Clinic Management System Database 

## Overview
This repository contains the SQL scripts for designing and implementing a relational database for a Clinic Management System (`clinic_db`). This project was developed as part of the Database coursework for the IT244 program at Saudi Electronic University (SEU). 

The database is designed to handle core clinical operations, including staff management, patient registration, medical appointments, prescriptions, and automated financial billing.

## Team Members 
* **Waleed Safi Alkhathami**
* **Othman Saad Alharbi**
* **Muath Albadrani**
* **Faisal Mohammed Shafei**

## Repository Structure 
To maintain a clean and professional workflow, the project is modularized into 9 distinct SQL scripts, separating the Data Definition Language (DDL) and Data Manipulation Language (DML) operations:

* `01_Task2_Create_Database_and_Tables.sql`: Initializes the `clinic_db` and defines the schema for 11 relational tables with proper constraints (Primary/Foreign keys, ENUMs).
* `02_Task2_Insert_Data.sql`: Populates the database with initial mock data for testing purposes.
* `03_Task3_SELECT_Statements.sql`: Contains basic retrieval operations with filtering and sorting clauses.
* `04_Task3_JOIN_Queries.sql`: Demonstrates complex `INNER JOIN` and `LEFT JOIN` operations for comprehensive medical reporting.
* `05_Task3_Nested_Queries.sql`: Utilizes subqueries to filter data against calculated aggregates (e.g., averages).
* `06_Task3_Aggregate_GROUP_BY.sql`: Groups data and applies aggregate functions (`COUNT`, `SUM`, `AVG`, `MAX`, `MIN`) for analytical summaries.
* `07_Task3_UPDATE_DELETE.sql`: Contains scripts to safely modify and delete specific records.
* `08_Task3_CREATE_VIEW.sql`: Creates a virtual table (`vw_appointment_summary`) to simplify reading complex appointment records.
* `09_Task3_CREATE_TRIGGER.sql`: Implements an automated trigger (`trg_after_payment_insert`) that dynamically updates the invoice paid amount and status upon receiving a new payment.

## How to Run the Project 
To test and execute this database locally (e.g., using MySQL Workbench), you must run the files in the following exact order:

1. **Build the Schema:** First, run `01_Task2_Create_Database_and_Tables.sql` to build the database architecture.
2. **Insert the Data:** Run `02_Task2_Insert_Data.sql` to insert the required test data.
3. **Execute Queries:** Once the schema and data are ready, you can run any of the remaining scripts (03 to 09) independently to test queries, views, and triggers. 
    
> **Note:** Ensure that your SQL environment uses `clinic_db` before executing the operations.

## Key Features 
* **Data Integrity:** Strict usage of foreign key cascades, proper data types, and check constraints to prevent invalid data entry.
* **Automated Billing:** The database automatically calculates and updates invoice statuses instantly when payments are inserted, utilizing an optimized SQL Trigger.
* **Analytical Reporting:** Pre-built complex queries to track doctor performance, low-stock medicines, and financial summaries.
