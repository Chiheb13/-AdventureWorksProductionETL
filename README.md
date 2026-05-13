AWProductionETL – Business Intelligence ETL Project
📌 Project Overview

AWProductionETL is my first Business Intelligence (BI) project, developed using Microsoft SQL Server Integration Services (SSIS) and SQL Server Data Tools (SSDT).

The objective of this project is to design and implement a complete ETL architecture for loading and managing production data in a Data Warehouse environment using different ETL strategies and advanced SSIS components.

This project allowed me to explore real-world BI concepts such as:

Data Extraction, Transformation and Loading (ETL)
Full Load processing
Incremental ETL using High Watermark
Change Data Capture (CDC)
Data staging
Fact and Dimension loading
Data flow orchestration
ETL automation and optimization
🛠 Technologies Used
Microsoft SQL Server
SQL Server Integration Services (SSIS)
SQL Server Data Tools (SSDT)
Visual Studio 2015
T-SQL
AdventureWorks Database
📂 Project Architecture

The project is organized into several SSIS packages:

Package	Description
Extract_To_Staging.dtsx	Extracts source data into staging tables
Load_Dimensions.dtsx	Loads dimension tables
Load_FactProduction.dtsx	Loads fact production tables
highwatermarkincremental.dtsx	Implements incremental ETL using High Watermark
LoadCDCTransactionHistory.dtsx	Handles CDC-based loading
Master_ETL.dtsx	Orchestrates the complete ETL workflow
🔄 ETL Strategies Implemented
✅ Full Load ETL

The project first implements a traditional Full Load ETL strategy where all records are reloaded into the Data Warehouse.

Advantages:
Simple implementation
Easy maintenance
Suitable for initial loading
✅ Incremental ETL using High Watermark

An incremental ETL mechanism was implemented using the High Watermark technique.

Only newly inserted or updated records are processed based on the last loaded value.

Benefits:
Improved performance
Reduced execution time
Lower resource consumption
✅ Change Data Capture (CDC)

The project also integrates SQL Server CDC to capture database changes automatically.

CDC allows tracking:

INSERT operations
UPDATE operations
DELETE operations
Advantages:
Real-time change tracking
Efficient incremental loading
Better synchronization with source systems
🧰 SSIS Components and Toolboxes Used

This project uses many SSIS toolbox components, including:

OLE DB Source
OLE DB Destination
Lookup Transformation
Derived Column
Conditional Split
Data Conversion
Execute SQL Task
Data Flow Task
CDC Source
CDC Splitter
Sequence Container
Variables and Parameters
📊 Learning Outcomes

Through this project, I learned:

ETL process design
Data Warehouse loading strategies
Incremental data processing
CDC implementation
SSIS package orchestration
BI project structuring
SQL optimization and transformation logic
🎯 Project Goals
Build a robust ETL pipeline
Compare multiple ETL loading techniques
Improve ETL performance
Understand real-world BI workflows
Practice professional SSIS development
📸 Features

✅ Full Load ETL
✅ Incremental ETL
✅ CDC Integration
✅ Master ETL orchestration
✅ Data Staging Area
✅ Fact & Dimension Loading
✅ SSIS Automation

🚀 Future Improvements
Add logging and auditing
Add error handling workflows
Integrate SSAS Cube
Create Power BI dashboards
Schedule ETL execution using SQL Server Agent
👨‍💻 Author

Chiheb Yahya
Business Intelligence & Data Engineering Student
Passionate about BI, Data Warehousing, ETL and Analytics
