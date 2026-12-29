# AW_ETL — Data Warehouse ETL Pipeline (AdventureWorks2025)

## Objective
Build a Star Schema Data Warehouse from the `AdventureWorks2025` OLTP database with a complete SSIS ETL pipeline.

## Architecture
- **Source**: `AdventureWorks2025` (OLTP, SQL Server 2025 Express)
- **Data Warehouse**: `DW_AdventureWorks` (schemas `staging` and `dw`)
- **ETL**: SSIS packages (Visual Studio 2026)
- **Model**: Star Schema

## Star Schema
| Table | Rows | Type |
|---|---|---|
| `dw.DimProduct` | 504 | Dimension |
| `dw.DimCustomer` | 19,119 | Dimension |
| `dw.DimSalesTerritory` | 10 | Dimension |
| `dw.DimDate` | 1,461 | Dimension |
| `dw.FactInternetSales` | 60,398 | Fact |

## SSIS Pipeline
- `Load_FactInternetSales.dtsx`: loads the fact table
- `Load DimProduct`: `SELECT DISTINCT` to avoid duplicates
- `Load DimCustomer`: `ROW_NUMBER()` to deduplicate
- `Load DimSalesTerritory`: loads the 10 territories

## Problems Solved
1. **Cartesian product** (59M rows) → join on `ProductNumber` instead of `ProductID`
2. **Dimension duplicates** (×12, ×11) → `DISTINCT` / `ROW_NUMBER()`
3. **Collation conflict** → `COLLATE DATABASE_DEFAULT`
4. **Missing FK Date** → reloaded `DimDate` for 2022–2025

## Quality Control
- Source ↔ DW: **60,398 = 60,398**
- Dimensions without duplicates
- Referential integrity validated (`DBCC CHECKCONSTRAINTS`)

## Tech Stack
SQL Server 2025 Express · SSIS · Visual Studio 2026 · T-SQL
## Trade-offs & Decisions
| Decision | Why | Alternative rejected |
|---|---|---|
| SSIS over dbt/Airflow | On-premises SQL Server context, consistent with enterprise legacy stacks | dbt (cloud-native, not adapted to 100% on-prem) |
| Full load on dimensions | Small dimensions (504, 19k, 10) → simple and safe | Incremental (unnecessary complexity for these volumes) |
| SQL joins in Source OLE DB | Avoids memory-heavy Lookup transformations | SSIS Lookup (slower, more maintenance) |
| No SCD Type 2 | Demo focused on pipeline; SCD Type 2 already mastered at DRS | SCD Type 2 (can be added later) |
| DELETE before load (idempotence) | Makes the package safe to rerun without PK errors | TRUNCATE (permission issues on some environments) |
