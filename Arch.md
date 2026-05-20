Welcome to the TestCon wiki!

Documents sourced from Veeva Quality Docs (VQD) and other enterprise repositories based on business defined extraction criteria
Business users manually upload selected source documents into a shared Microsoft SharePoint Online intake library
Vendor performs automated extraction followed by manual verification and review activities
Final approved extraction outputs uploaded into a separate SharePoint Online output library
Metadata driven status tracking used across intake, extraction, review, approval, and ingestion stages
Power Automate used as ingestion automation layer between SharePoint Online and Azure Data Lake Storage Gen2 (ADLS2)
ADLS2 acts as centralized storage for extracted structured output files and metadata
Databricks consumes and transforms extracted data into analytical and harmonized tables
Supports repeated uploads and processing of newer document versions when available
Architecture designed to support auditability, monitoring, scalable ingestion, and future SAP IPD aligned data standardization initiatives