### Description

Extract-o365-API copies the excel data from a SharePoint site directly into a staging schema in Lakehouse. 

"Sharepoint-Shared-Function" is also required to handle authentication and SharePoint API access, as there are other SharePoint related notebooks in our wider system.

### Parameters
* SourceSettings: Source file settings in JSON format such as Source Directory location in Data Lake, source file name, row separator, First row as header, escape character

   > Example: `'{"Drive": "AdventureWorks", "Directory" : "AW/erp", "File" : "*.xlsx" }'`

* TargetSettings = Settings for destination table such as Schema Name, write mode in JSON format

   > Example: `'{"SchemaName":"aw_stg"}'`

* SourceConnectionSettings = JSON settings for source connection, it could be SFTP, database, web, API, storage blob.

  > Example: `{ "sharepoint_url":"<sharepoint url>","site":"Fabric","tenant_id":"xxxxxxxx-5fbe-xxxx-xxxx-xxxxxxxxxx","app_client_id":"<clientid>","app_client_secret":"<clientsecret>","keyvault":"<key vault name>"}`

* SinkConnectionSettings = JSON settings for destination connection, it could be SFTP, database, etc.

  > Example: `none`

* ActivitySettings = JSON Settings for archiving file after extract is finished such as dedupe to only store unique file, archive directory location in data lake 

  > Example: `none`

* LineageKey = Auto generated lineage key by the framework for audit trail of source file

  > Example: `'932D6F1C-C3D4-4515-B297-EDAAE0C11B0B'`

