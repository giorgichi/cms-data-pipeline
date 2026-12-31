# CSM Data Pipeline

## Software/Tool Prerequisites  

**Database Engine**: Microsoft SQL Server Express 2022 or newer ([download](https://www.microsoft.com/en-us/sql-server/sql-server-downloads))  
**Tools**: Visual Studio Code ([download](https://code.visualstudio.com/download)) with the official [`SQL Server (mssql)`](https://marketplace.visualstudio.com/items?itemName=ms-mssql.mssql) extension installed.  

## Access & Permissions Requirements  
**Server Connection**: Ensure the SQL Server Express instance (.\SQLEXPRESS) is actively connected to Visual Studio Code using the `mssql` extension.  
**File Access & Location**: Place source CSV files in a folder path directly accessible by the SQL Server service (e.g., C:\sql_imports\), ensuring the SQL Server engine has read permissions to execute BULK INSERT without access errors.  
**Permissions**: User must have `CREATE ANY DATABASE`, `CREATE SCHEMA`, and `BULK INSERT` permissions.  


## CSM Data

**Data**: County-level Aggregate Expenditure and Risk Score Data on Assignable Beneficiaries  
**Year**: 2025  
**Version**: oc1 (Off-cycle)  
**URL**: [data.csm.gov](https://data.cms.gov/medicare-shared-savings-program/county-level-aggregate-expenditure-and-risk-score-data-on-assignable-beneficiaries/data)  

-------

### Medicare Shared Savings Program (MSSP)

An architectural profile of the CMS Medicare Shared Savings Program (MSSP) public use file (County-level Aggregate Expenditure and Risk Score Data on Assignable Beneficiaries) breaks down as follows:

**1. Data Structure & Grain**

**Data Structure:**  
The dataset utilizes a wide, flat relational file structure (typically distributed as a .csv or .xlsx). Rather than stacking demographic subgroups vertically into individual rows, the data architecture displays each geographic area on a single line, with different enrollment metrics spread horizontally across wide, distinct column naming variations (e.g., `PER_CAPITA_EXP_ESRD`, `PER_CAPITA_EXP_DIS`, `PER_CAPITA_EXP_AGDU`, etc.).

**The Grain (Primary Row Level):**  
The precise data grain is one row per County per Calendar Year. [1](https://data.cms.gov/resources/county-level-aggregate-expenditure-and-risk-score-data-on-assignable-beneficiaries-data-dictionary-0), [2](https://www.cms.gov/medicare/payment/fee-for-service-providers/shared-savings-program-ssp-acos/data)

**2. Dataset Keys**

**Composite Primary Key:**  
To uniquely isolate a single row in this dataset, a composite primary key consisting of `YEAR` + `STATE_ID` + `COUNTY_ID` must be used.

**Foreign Keys / Linking Keys:**  
`STATE_ID` (SSA State Code) and `COUNTY_ID` (SSA County Code) act as regional foreign keys. They must be mapped through crosswalk tables if you intend to join this dataset with standard federal datasets that use FIPS geo-codes. [1](https://www.cms.gov/medicare/payment/fee-for-service-providers/shared-savings-program-ssp-acos/data)

**3. Column Data Types**

The schema maps columns into three distinct database classifications:  
- Column Category	Target Column Examples	Database Data Type	Architectural Notes Geographic Context	`STATE_NAME`, `COUNTY_NAME`	VARCHAR / TEXT	Standard alphanumeric string literals.
- Identifiers & Temporals	`YEAR`, `STATE_ID`, `COUNTY_ID`	VARCHAR / STRING	Crucial: State and County IDs must be treated as strings to safely retain necessary structural leading zeros (e.g., 01, 001).
- Calculated Metrics	`PER_CAPITA_EXP_...`, `AVG_RISK_SCORE_...`, `PERSON_YEARS_...`	NUMERIC / DECIMAL / FLOAT	Financial balances, floating-point risk proportions, and fractional person-year intervals.  

**4. Critical Data-Quality Concerns**

When parsing this data for analytical workflows, four data-quality vulnerabilities must be explicitly handled in your ETL (Extract, Transform, Load) code logic:  
- Data Masking and Suppression Bloat (* or . Alpha Characters): For counties housing small beneficiary populations (1 to 10 individuals), CMS deliberately substitutes numeric fields with an asterisk (*) or a period (.) to enforce strict HIPAA privacy laws. Because these columns contain mixed data types (numbers and alpha characters), strict database parsers will throw formatting errors unless you explicitly clean these strings into database NULL markers prior to calculation. [1](https://data.cms.gov/resources/county-level-aggregate-expenditure-and-risk-score-data-on-assignable-beneficiaries-methodology)  
- Destructive Automatic Type-Casting (The Excel Trap): Standard analytical tooling (especially Microsoft Excel and basic Python Pandas routines) automatically assumes `STATE_ID` and `COUNTY_ID` are standard integers. This strips away vital leading zeros, mangling SSA code 001 into 1. This corrupts subsequent spatial table joins unless the source data is explicitly forced to import as raw text strings.  
- Denominator Skew from Fractional Time Frames: Small rural counties often hold incredibly low PERSON_YEARS tallies (e.g., a county total of 0.25 person-years). While mathematically valid, calculating annualized county metrics against tiny fractional denominators introduces severe statistical noise and wild, unrepresentative baseline spikes. [1](https://www.cms.gov/medicare/payment/fee-for-service-providers/shared-savings-program-ssp-acos/data)  
- The Retroactive Policy Shift Dilemma: The underlying statistical models (such as the specific CMS-HCC risk adjustment matrices) change over time based on changing federal rule updates. Consequently, comparing a risk score from a previous year against a newer data year introduces severe tracking errors, as the physical criteria for what constitutes an baseline score changes outside of the dataset itself. [1](https://data.cms.gov/resources/county-level-aggregate-expenditure-and-risk-score-data-on-assignable-beneficiaries-methodology) 

