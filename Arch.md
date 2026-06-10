Welcome to the TestCon wiki!

End-to-End Process
Step 1 – Document Identification
Business users identify documents using predefined criteria that are covered in a separate document but will be referenced here.
Step 2 – Document Upload
Selected documents are uploaded to SharePoint Source Documents Library for the vendor to complete the extraction.
Step 3 – Vendor Extraction
Vendor (Freyr) retrieves documents and performs extraction activities. They go through their own cycle of automated plus manual extraction, then review and approval to create structured excel outputs. All their related steps are covered in their SOW, this step is merely mentioned to indicate flow and that task is outsourced to vendor.
Step 4 – Output Generation
Vendor generates structured Excel outputs and uploads them to the SharePoint Extracted Documents Library.
Step 5 – Business Review
Business performs review and sampling verification.
Step 6 – Approval
Files are marked:
Approved/Ready for Ingestion
Step 7 – Ingestion
Logic App copies approved files into ADLS2 Raw Landing Zone. Please refer to section details to understand steps involved.
Step 8 – Processing
Databricks processes files and creates Delta outputs.
Step 9 – Validation
Automated and business validation activities are executed.
Step 10 – RDDE Load
Curated data is loaded into RDDE.
Step 11 – Publication
Validated data is surfaced through QSC Hub and/or GPC.


Solution Components
You will need:
SharePoint Online output library
Azure Logic App Standard or Consumption 
Other options could be: 
 ADF (Azure Data Factory)
Databricks SP Connector (Databricks now supports SharePoint ingestion through its SharePoint connector/Lakeflow Connect capabilities, allowing files to be read from SharePoint into Databricks processing pipelines - but not recommended as its in beta and not tested widely by enterprises yet)

ADLS Gen2 storage account
Databricks workspace
Databricks compute
Unity Catalog or ADLS storage access
RDDE target schema / database / catalog
Service account or managed identity
App registration only if using Microsoft Graph instead of standard SharePoint connector
For Logic Apps, Microsoft supports managed identities for secure access to Azure resources, which is preferred where possible.

Logic App: Copy File from SharePoint to ADLS2
Step: Create Logic App
In Azure Portal:
portal.azure.com
→ Create a resource
→ Logic App
→ Choose Standard or Consumption any of them would work 
Recommended:
Logic App Standard is recommended for enterprise implementations requiring greater control over networking, deployment, monitoring, and future scalability. Logic App Consumption remains a viable alternative and would satisfy the current ingestion requirements if minimizing infrastructure and operational costs is a key driver. 

Following attributes would be required: 

Subscription
Resource Group
Logic App Name
Region
Storage Account
App Service Plan / Workflow Standard Plan

Step: Enable Managed Identity
Go to the Logic App:
Logic App
→ Identity
→ System Assigned
→ On
→ Save

It will create the Managed Identity for the Logic App that we can use to grant permissions.
Step: Grant ADLS2 Permission
Go to the ADLS2 storage account:
Storage Account
→ Access Control (IAM)
→ Add role assignment
Assign the Logic App managed identity that we created:
Storage Blob Data Contributor
This allows the Logic App to write files into ADLS2.
Step: Create Logic App Workflow

High level for workflow would be: 

Manual Trigger
↓
Get files properties only from SharePoint
↓
Filter files where Status = Approved for Ingestion
↓
Apply to each approved file
↓
Validate required metadata
↓
Get file content from SharePoint
↓
Create dynamic ADLS2 path
↓
Create file in ADLS2 raw landing zone
↓
Update SharePoint status and notes for auditing
↓
Write audit log (optional if required to create a separate audit log)

Steps: 
In the Logic App:
Workflows
→ Add
→ Stateful workflow
Name it something like: 
WF_SPO_To_ADLS2_Ingestion

Choose trigger:
When an HTTP request is received
or
Manually trigger a workflow

Then use SharePoint Connector to 
↓
Get files properties only
↓
Filter where Status = Approved for Ingestion

Detail steps: 
Add action:
SharePoint → Get files (properties only)
Configure:
Site Address = SharePoint site URL
Library Name = Extracted Documents
This action retrieves file metadata only, not the actual file content.

To filter the array, Add action:
Filter array
From:
value from Get files (properties only)
Condition:
Status is equal to Approved for Ingestion

Add Apply to Each
Add:
Apply to each
Input:
Output from Filter array
Inside this loop, the workflow processes each approved file individually.
Get File Content from SharePoint
Add action:
SharePoint → Get file content
Use:
Identifier
from the current item in Apply to Each.
This retrieves the binary Excel file content.
Build ADLS2 Target Path
Target path:
/raw/sharepoint/excel/{DocumentID}/{VersionCode}/{FileName}.xlsx
Use expression:
concat(
'/raw/sharepoint/excel/',
items('Apply_to_each')?['DocumentID'],
'/',
items('Apply_to_each')?['VersionCode'],
'/',
items('Apply_to_each')?['{FilenameWithExtension}']
)
Example output:
/raw/sharepoint/excel/DOC-1001/V1/Formulation_Extract.xlsx
Create File in ADLS2
Add action:
Azure Blob Storage / ADLS Gen2 → Create blob
or:
Azure Data Lake Storage Gen2 → Create file
Configure:
Storage Account = RDDE raw storage account
Container = raw
Path = sharepoint/excel/{DocumentID}/{VersionCode}/{FileName}.xlsx
File Content = Body from Get file content
Update SharePoint Status on Success
After ADLS2 file creation succeeds:
SharePoint → Update file properties
Set:
Status = Ingestion Completed
Updates the Notes column to say: IngestionTimestamp = utcNow()
IngestionError = blank
IngestionBatchID = BatchID
ADLSPath = generated ADLS2 path

Update SharePoint Status on Failure:
Configure failure handling using:
Run after → has failed / has timed out
If file copy fails, write following to notes column: 
IngestionStatus = Failed
IngestionError = error message
IngestionTimestamp = utcNow()

Next steps: 
ADLS2 Raw Landing → Databricks Job creation with manual trigger → Workbook Parsing → Load data to Bronze Layer → Schema Validation → Business Rule Validation → Load data to Silver Layer (Delta tables) → Gold Layer ↓ RDDE Load ↓ Reconciliation ↓ Audit Reporting ↓ QSC Hub, GPC

https://learn.microsoft.com/en-us/azure/databricks/ingestion/sharepoint 

