# Azure Data Engineering Fundamentals

A curated collection of screenshots documenting hands-on Azure Data Engineering activities.

## 📁 Folder Structure

| Folder | Description |
|--------|-------------|
| `API to ADLS/` | Ingesting REST API JSON data (SearchAPI Google News & Flipkart) into ADLS Gen2 |
| `Azure Account & IAM/` | Portal welcome, IAM role assignments |
| `Azure Account & IAM/Resource Groups/` | Creating and viewing resource groups |
| `Azure Account & IAM/SQL Server & Database/` | SQL Server & Database creation, Query Editor |
| `Copy Data/` | Copy Data activity (Blob-to-Blob) + Triggers |
| `Copy Data - SQL to Blob/` | Copy Data activity (SQL-to-Blob) |
| `Data Flow/` | Data Flow transformations: Filter, Sort, Derived Column, Select, Conditional Split |
| `Data Flow - Joins/` | Data Flow with Join transformation (Inner Join) |
| `Execute Pipeline, Fail & Wait/` | Execute Pipeline, Fail, and Wait activities |
| `ForEach/` | ForEach activity with dynamic iteration |
| `Get Metadata/` | Get Metadata activity with child items |
| `If Condition/` | If Condition activity with parameter-driven branching |
| `Incremental Load/` | Watermark-based incremental load using Lookup, Copy Data, and Stored Procedure |
| `SCD Type 1/` | Slowly Changing Dimension Type 1 (Upsert) using Data Flow Alter Row transformation |
| `Set & Append Variable/` | Set Variable and Append Variable activities |
| `Switch & Validation/` | Switch activity and Validation activity |

## 🛠️ Tools & Services Covered

- **Azure Data Factory (ADF)** – Pipelines, Activities, Linked Services, Datasets, Triggers, Debug Runs
- **Azure Blob Storage & ADLS Gen2** – Source & Sink datasets, Container management, REST API JSON ingestion
- **Azure SQL Database & Server** – Table creation, Query Editor, Watermark tables, Stored Procedures, Upsert sinks
- **ADF Activities** – Copy Data, Data Flow, Lookup, Stored Procedure, ForEach, Get Metadata, If Condition, Switch, Execute Pipeline, Fail, Wait, Set Variable, Append Variable, Validation
- **ADF Transformations** – Filter, Sort, Derived Column, Select, Join, Conditional Split, Alter Row (SCD Type 1)
