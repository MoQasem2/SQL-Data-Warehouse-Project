# SQL Data Warehouse Project

A modern data warehouse built with SQL Server that consolidates sales data
from two source systems (ERP and CRM) into a single analytical model for
reporting and analysis.

## Architecture

The warehouse follows the medallion architecture:

- **Bronze:** raw data ingested from CSV source files
- **Silver:** cleansed, standardised and integrated data
- **Gold:** business-ready star schema (fact and dimension tables) for reporting

![Data architecture](docs/data_architecture.png)

![Data flow](docs/Data_flow%20Diagram.png)

## Data model

![Data integration model](docs/Data%20Integration%20Model.png)

![Data mart](docs/Data%20Mart.png)

## What this project demonstrates

- ETL design with stored procedures (e.g. `bronze.load_bronze` with `BULK INSERT`)
- Data cleansing and standardisation rules in the Silver layer
- Dimensional modelling (star schema) in the Gold layer
- Data-quality tests for the Silver and Gold layers

## Repository structure

- `datasets/` — expected location of the ERP/CRM source CSV files (see `datasets/README.md`)
- `scripts/` — `init_database.sql` plus Bronze/Silver/Gold DDL and load procedures
- `tests/` — quality checks for the Silver and Gold layers
- `docs/` — architecture, data-flow and data-model diagrams

## How to run

1. Run `scripts/init_database.sql` to create the database and schemas.
2. Place the ERP and CRM CSV files in `datasets/` (details in `datasets/README.md`).
3. Run `scripts/bronze/ddl_bronze.SQL`, then `scripts/bronze/proc_load_bronze.sql` and execute `bronze.load_bronze`.
4. Run `scripts/silver/ddl_silver.sql`, then `scripts/silver/proc_load_silver.sql`.
5. Run `scripts/gold/ddl_gold.sql` to build the Gold views.
6. Run the checks in `tests/` (`quality_checks_silver.sql`, `quality_checks_gold.sql`).

## Next step

A Power BI dashboard on the Gold layer is in progress.

## Related project

Analytical queries on the Gold layer:
[SQL Data Analytics Project](https://github.com/MoQasem2/SQL-data-analytics-project)

## About me

Mohammed Qasem — Data Analyst & BI Developer (SQL · Python · Power BI), Munich.
