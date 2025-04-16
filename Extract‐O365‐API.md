### Description

Extract-o365-API ingests Office 365 usage data (e.g., OneDrive, Mailbox reports) directly from the Microsoft Graph API into a staging schema in Lakehouse. 

It relies on secure credential access via Azure Key Vault and supports incremental loads, deduplication, and merge operations.

### Parameters
* SourceSettings: Source file settings in JSON format such as Source Directory location in Data Lake, source file name, row separator, First row as header, escape character

   > Example: `'{"Url":["getOneDriveUsageAccountDetail", "getMailboxUsageDetail"]}'`

* TargetSettings = Settings for destination table such as Schema Name, write mode in JSON format

   > Example: `'{"SchemaName": "o365", "condition" : "target.Report_Refresh_Date = source.Report_Refresh_Date ","mode":"merge"}'`

* SourceConnectionSettings = JSON settings for source connection, it could be SFTP, database, web, API, storage blob.

  > Example: `{"tenant_id":"xxxxxxxx-5fbe-xxxx-xxxx-xxxxxxc4c94","app_client_id":"<clientid>","app_client_secret":"<clientsecret>","keyvault":"<key vault name>"}`

* SinkConnectionSettings = JSON settings for destination connection, it could be SFTP, database, etc.

  > Example: `{"Server":"<server name>","Database":"<database name>"}`

* ActivitySettings = JSON Settings for archiving file after extract is finished such as dedupe to only store unique file, archive directory location in data lake 

  > Example: `{"with_checksum" : true, "dedupe": false}`

* LineageKey = Auto generated lineage key by the framework for audit trail of source file

  > Example: `'932D6F1C-C3D4-4515-B297-EDAAE0C11B0B'`

