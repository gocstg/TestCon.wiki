Welcome to the TestCon wiki!

Logic App copies approved Excel files from SPO
↓
ADLS2 stores unchanged raw Excel files
↓
Databricks reads raw Excel files
↓
Each Excel sheet becomes Bronze Delta / JSON
↓
Schema and business validations run
↓
Clean data moves to Silver
↓
Curated RDDE tables are created and loaded
↓
Validation results and audit logs are generated
↓
Data is verified and surfaced to QSC Hub