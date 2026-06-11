If we were implementing SAP IPD from scratch and had formulation and raw material specification data extracted from documents, what information would we need to provide to successfully populate SAP IPD and support future maintenance of those records?
Once the data is structured and available in RDDE, what would be the simplest and most sustainable approach for transferring and maintaining that information in SAP IPD?
Have you seen similar implementations where data is first consolidated and governed within a data platform before being loaded into SAP IPD? If so, what worked well and what lessons learned should we consider?
For ongoing synchronization between RDDE and SAP IPD, what integration approach has proven most effective in your experience (e.g., batch loads, APIs, or another mechanism)?
Looking at formulation and raw material specification data, what information should we plan to provide to create and maintain those records successfully within SAP IPD?
Are there any key attributes, relationships, or business rules that are commonly overlooked during migration planning but become important once the solution is operational?
We are currently planning to capture source document identifiers and version information from VQD. How should that information be represented and managed within SAP IPD?
How are formulation versions and raw material specification revisions typically managed within SAP IPD?
What information should we retain during migration to support future version management and maintenance activities?
We are interested in maintaining traceability back to the original VQD documents used during extraction. How should we approach lineage and source document references within SAP IPD?
Should references to the originating VQD documents and versions be retained as part of the migrated records, or is it more common to establish SAP IPD as the authoritative source and manage historical document references elsewhere?
If a future user needs to understand the origin of a formulation, specification, or business decision, how would they typically navigate back to the supporting source documentation?
As we design the future-state process, what information would you recommend we retain from the source documents to support auditability, traceability, version management, and ongoing maintenance within SAP IPD?
How would packaging information typically be managed within SAP IPD, and if packaging specifications are in scope, what information would be required to support them?
What would you consider the minimum set of data elements required to successfully migrate formulation and raw material specification information into SAP IPD while still supporting future business and regulatory needs?
If we were starting with historical formulations and specifications extracted from approved VQD documents, what would be your recommended approach for onboarding that information into SAP IPD and establishing a sustainable operating model going forward?