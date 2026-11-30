# ShopEasy2024 – Azure Data Engineering Project

## Project Overview

ShopEasy2024 is an end-to-end Azure Data Engineering project focused on loading, cleaning, transforming, and storing e-commerce data using Microsoft Azure services.

The project uses customer, product, order, and return data stored in CSV files. Azure Blob Storage is used to store the source files, Azure Data Factory (ADF) is used to build data pipelines and perform data transformations, and Azure SQL Database is used to store the processed data in structured tables.

The main objective is to automate data movement, clean and transform order data, and load the processed records into the final database tables.

## Technologies Used

- Microsoft Azure
- Azure Blob Storage
- Azure Data Factory (ADF)
- Azure SQL Database
- SQL Server Management Studio (SSMS)
- GitHub
- SQL
- CSV Files

## Project Architecture

The project follows this data processing flow:

**CSV Files → Azure Blob Storage → Azure Data Factory → Data Cleaning & Transformation → Azure SQL Database → SSMS**

## Source Data

The project uses the following six CSV files:

| File Name | Description |
|---|---|
| customers.csv | Customer information |
| products.csv | Product details |
| orders_jan2024.csv | January 2024 order records |
| orders_feb2024.csv | February 2024 order records |
| orders_mar2024.csv | March 2024 order records |
| returns.csv | Product return information |

## Azure Resource Setup

The following Azure resources were created:

- Resource Group
- Azure Blob Storage Account
- Blob Container for storing raw CSV files
- Azure SQL Database
- SQL Server
- Azure Data Factory

### Naming Convention

The following naming conventions were followed:

- Storage Account: `st`
- Data Warehouse: `dw`
- Resource Group: `rg`

## Project Implementation

### 1. Data Storage – Azure Blob Storage

- Created an Azure Resource Group.
- Created an Azure Blob Storage account.
- Created a container to store raw source data.
- Uploaded customer, product, order, and return CSV files into Blob Storage.

### 2. Database Setup – Azure SQL Database

- Created an Azure SQL Database and SQL Server.
- Configured server connectivity and authentication.
- Connected to the database using SQL Server Management Studio (SSMS).
- Created the following database tables:
  - `dim_customer`
  - `dim_product`
  - `fact_orders`
  - `fact_return`

### 3. Azure Data Factory Setup

- Created an Azure Data Factory instance.
- Configured three linked services:
  - Azure Blob Storage
  - Azure SQL Database
  - GitHub
- Created 8 datasets:
  - 4 datasets for CSV source files in Azure Blob Storage.
  - 4 datasets for destination tables in Azure SQL Database.

### 4. Dimension Data Loading – PL_load_dimentions

Created a pipeline named `PL_load_dimentions` to load customer and product data from Azure Blob Storage into Azure SQL Database.

Activities performed:

- Added Copy Data activities for customer and product data.
- Configured source and destination datasets.
- Applied table truncation before loading customer data.
- Imported source and destination schemas.
- Configured column mapping.
- Connected activities using On Success dependencies.
- Validated and debugged the pipeline.

### 5. Order Data Cleaning – DF_clean_orders

Created a Mapping Data Flow named `DF_clean_orders` to clean the source order data.

Activities performed:

- Configured the Blob Storage source dataset.
- Used wildcard paths to read the 2024 order CSV files.
- Applied Cast transformation to change column data types.
- Applied Filter transformation to filter records.
- Used Select transformation to select the required columns.
- Used Data Preview to check the transformation output.

### 6. Order Data Enrichment – DF_enrich_orders

Created another Mapping Data Flow named `DF_enrich_orders` to enrich the order data.

Activities performed:

- Applied Derived Column transformation.
- Created additional calculated columns using expressions.
- Configured the required columns for the next processing step.
- Checked the transformed output using Data Preview.

### 7. Order Transformation Pipeline – PL_transform_orders

Created a pipeline named `PL_transform_orders` to execute the order transformation process.

- Configured the required Mapping Data Flow activities.
- Connected the transformation workflow.
- Configured the destination dataset.
- Validated and debugged the pipeline.

### 8. Master Pipeline – PL_master_shopeasy

Created a master pipeline named `PL_master_shopeasy` to manage the overall project execution.

- Configured the required pipeline activities.
- Organized the data loading and transformation workflow.
- Executed the pipeline to process the project data.

### 9. Final Data Loading and Validation

- Loaded the processed data into the final destination tables in Azure SQL Database.
- Executed the pipeline workflow.
- Connected to Azure SQL Database through SSMS.
- Verified the loaded data in the database tables.

## Database Tables

The following tables were created in Azure SQL Database:

| Table Name | Description |
|---|---|
| `dim_customer` | Stores customer information |
| `dim_product` | Stores product information |
| `fact_orders` | Stores order transaction data |
| `fact_return` | Stores product return information |

## Azure Data Factory Components Summary

| Component | Count |
|---|---:|
| Linked Services | 3 |
| Datasets | 8 |
| Pipelines | 3 |
| Mapping Data Flows | 2 |

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Creating and configuring Azure resources.
- Storing raw CSV files in Azure Blob Storage.
- Connecting Azure services using Linked Services.
- Creating source and destination datasets in ADF.
- Building pipelines using Copy Data activities.
- Performing data cleaning and transformation using Mapping Data Flows.
- Using Cast, Filter, Select, and Derived Column transformations.
- Working with wildcard paths for multiple source files.
- Configuring source-to-destination column mapping.
- Orchestrating pipeline execution.
- Loading data into Azure SQL Database.
- Connecting and validating database tables using SSMS.


## Author

**Janavi Parmar**

Aspiring  BI & Data Engineer | Power BI | SQL | Python | Data Analytics

**LinkedIn:** [Janavi Parmar](https://www.linkedin.com/in/janavi-parmar-45a5b02b0/)
