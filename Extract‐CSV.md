### Description

Extract-CSV template copies any csv data from a Data lake into a table in the staging schema in Lakehouse. It supports features like schema customization, optional deduplication, checksum calculation, file archiving, and merge operations. 

It dynamically handles single or multiple files and organizes data into structured tables with lineage tracking.

### Parameters
* SourceSettings: Source file settings in JSON format such as Source Directory location in Data Lake, source file name, row separator, First row as header, escape character

   > Example: `'{"Directory": "unittest/aw/", "File": "*.csv"}'`

* TargetSettings = Settings for destination table such as Schema Name, write mode in JSON format

   > Example: `'{"SchemaName":"aw_stg", "mode":"overwrite" }'`

* SourceConnectionSettings = JSON settings for source connection, it could be SFTP, database, web, API, storage blob.

  > Example: `{"BaseUrl":"https://<source connection url>", "FileType":"json"}`

* SinkConnectionSettings = JSON settings for destination connection, it could be SFTP, database, etc.

  > Example: `{"Server":"<server name>","Database":"<database name>"}`

* ActivitySettings = JSON Settings for archiving file after extract is finished such as dedupe to only store unique file, archive directory location in data lake 

  > Example: `{"ArchiveDirectory":"raw/AdventureWorks/erp"}`

* LineageKey = Auto generated lineage key by the framework for audit trail of source file

  > Example: `'D3939E62-E6C5-4804-946B-1B567906735D'`

