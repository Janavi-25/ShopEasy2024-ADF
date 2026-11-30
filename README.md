# ShopEasy2024 – Azure Data Engineering Project

## Project Overview

ShopEasy2024 is an Azure Data Engineering project focused on loading, cleaning, transforming, and storing e-commerce data using Microsoft Azure services.

The project uses customer, product, order, and return data stored in CSV files. Azure Blob Storage is used to store the source data, Azure Data Factory is used to build data pipelines and perform transformations, and Azure SQL Database is used to store the processed data in structured tables.

The main objective is to automate data movement, perform basic data cleaning, and load the data into the required database tables.

## Technologies Used

- Microsoft Azure
- Azure Blob Storage
- Azure Data Factory (ADF)
- Azure SQL Database
- SQL Server Management Studio (SSMS)
- GitHub
- CSV Files

## Source Data

The project uses the following source CSV files:

| File | Description |
|---|---|
| customers.csv | Customer information |
| products.csv | Product details |
| orders_jan2024.csv | January 2024 orders |
| orders_feb2024.csv | February 2024 orders |
| orders_mar2024.csv | March 2024 orders |
| returns.csv | Product return information |

## Azure Resources

The following Azure resources were created:

- Resource Group
- Azure Blob Storage Account
- Blob Container for storing raw source files
- Azure SQL Database and SQL Server
- Azure Data Factory

### Naming Convention

The following naming conventions were followed:

- Storage Account: `st`
- Data Warehouse: `dw`
- Resource Group: `rg`

## Project Workflow

### 1. Data Storage

- Created an Azure Blob Storage account.
- Created a container to store raw CSV files.
- Uploaded customer, product, order, and return data into Blob Storage.

### 2. Database Setup

- Created an Azure SQL Database and SQL Server.
- Configured database connectivity.
- Connected to the database using SQL Server Management Studio (SSMS).
- Created the required database tables.

### 3. Azure Data Factory Setup

- Created and launched Azure Data Factory.
- Configured the following linked services:
  - Azure Blob Storage
  - Azure SQL Database
  - GitHub
- Created 8 datasets to connect the source CSV files and SQL database tables.

### 4. Pipeline Creation – Dimension Loading

Created a pipeline named `PL_load_dimension` to load customer and product data from Blob Storage into Azure SQL Database.

Activities performed:

- Created Copy Data activities for customer and product data.
- Configured source and destination datasets.
- Used table truncation before loading customer data.
- Imported source and destination schemas.
- Configured column mapping.
- Connected activities using the On Success dependency.
- Validated and debugged the pipeline.

### 5. Data Flow – Order Transformation

Created a Mapping Data Flow named `DF_Clean_order` to clean and transform order data.

The data flow includes the following transformations:

- **Source:** Connected to the order CSV files stored in Blob Storage.
- **Wildcard Path:** Used a wildcard path to read the 2024 order files.
- **Cast:** Changed column data types into the required formats.
- **Filter:** Applied filter conditions to the source data.
- **Derived Column:** Created additional columns using expressions.
- **Select:** Selected the required columns for the output.
- **Sink:** Loaded the transformed order data into the Azure SQL Database.

Data Flow Debug was enabled to preview and test the transformations.

### 6. Order Transformation Pipeline

Created another pipeline named `PL_transformation_orders` to execute the order transformation process.

The pipeline uses the Mapping Data Flow to process the source order data and load the transformed records into the SQL destination.

## Azure Data Factory Components

| Component | Count |
|---|---:|
| Linked Services | 3 |
| Datasets | 8 |
| Pipelines | 2 |
| Mapping Data Flows | 1 |

## Database Tables

The following tables were created in Azure SQL Database:

- `dim_customer`
- `dim_product`
- `fact_orders`
- `fact_return`

## Key Learning Outcomes

- Working with Azure Blob Storage for CSV data storage.
- Creating and configuring Azure Data Factory linked services.
- Creating datasets for source and destination connections.
- Building pipelines using Copy Data activities.
- Performing data transformations using Mapping Data Flows.
- Using Cast, Filter, Derived Column, and Select transformations.
- Configuring source-to-sink mapping.
- Loading data into Azure SQL Database.
- Validating and debugging Azure Data Factory pipelines.

## Author

**Janavi Parmar**

Aspiring  BI & Data Engineer | Power BI | SQL | Python | Data Analytics

**LinkedIn:** [Janavi Parmar](https://www.linkedin.com/in/janavi-parmar-45a5b02b0/)
