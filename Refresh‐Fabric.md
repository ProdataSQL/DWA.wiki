### Description

Refresh-Fabric refreshes a Dataset in Power BI and is usually executed after the load stage of the DWA framework.

It initializes workspace and dataset settings by parsing input parameters and preparing configuration details for actions like dataset refresh or monitoring.

### Parameters
* SourceSettings: Source file settings in JSON format such as Source Directory location in Data Lake, source file name, row separator, First row as header, escape character

   > Example: `'{"dataset":"Finance-GL","refresh_type":"full","max_parallelism":"10","retry_count":"0"}'`

* TargetSettings = Settings for destination table such as Schema Name, write mode in JSON format

   > Example: `'{"SchemaName":"aw_stg", "mode":"overwrite" }'`

* SourceConnectionSettings = JSON settings for source connection, it could be SFTP, database, web, API, storage blob.

  > Example: `{"BaseUrl":"https://<source connection url>", "FileType":"json"}`

* SinkConnectionSettings = JSON settings for destination connection, it could be SFTP, database, etc.

  > Example: `{"Server":"<server name>","Database":"<database name>"}`

* ActivitySettings = JSON Settings for archiving file after extract is finished such as dedupe to only store unique file, archive directory location in data lake 

  > Example: `{"ArchiveDirectory":"raw/AdventureWorks/erp"}`


