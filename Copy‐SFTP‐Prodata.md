### Description

Copy-SFTP-Prodata is a custom pipeline to download file data from SFTP location to data lake. It supports dynamic folder and file selection using parameters and preserves the original folder structure during the copy. 

The pipeline is configurable via parameters for source, target, and connection settings, and can be reused.

### Parameters
* SourceSettings: Source file settings in JSON format such as Source Directory location in Data Lake, source file name, row separator, First row as header, escape character

   > Example: `'{"Directory":"/aw/","File":"*.*"}'`

* TargetSettings = Settings for destination table such as Schema Name, write mode in JSON format

   > Example: `'{"Directory":"landing/AdventureWorks/erp"}'`

* SourceConnectionSettings = JSON settings for source connection, it could be SFTP, database, web, API, storage blob.

  > Example: `None`

* SinkConnectionSettings = JSON settings for destination connection, it could be SFTP, database, etc.

  > Example: `None`

* ActivitySettings = JSON Settings for archiving file after extract is finished such as dedupe to only store unique file, archive directory location in data lake 

  > Example: `None`

* LineageKey = Auto generated lineage key by the framework for audit trail of source file

  > Example: `'D3939E62-E6C5-4804-946B-1B567906735D'`

