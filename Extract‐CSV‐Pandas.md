### Description

Extract-CSV-Pandas copies a single CSV file using Pandas from a Data lake into a table in the staging schema in Lakehouse. 

It supports configurable CSV read options (like delimiter and encoding) and writes the data in either append or overwrite mode.

### Parameters
* SourceSettings: Source file settings in JSON format such as Source Directory location in Data Lake, source file name, row separator, First row as header, escape character

   > Example: `'{"Directory" : "unittest/csv/", "File" : "Date_NoHeader.csv", "header":0,"delimiter":",","encoding":"UTF-8"}'`

* TargetSettings = Settings for destination table such as Schema Name, write mode in JSON format

   > Example: `'{"TableName":"ZipExample", "SchemaName":"dbo", "mode":"overwrite"}'`

* SourceConnectionSettings = JSON settings for source connection, it could be SFTP, database, web, API, storage blob. If not provided, it defaults to NULL.

  > Example: `none`

* SinkConnectionSettings = JSON settings for destination connection, it could be SFTP, database, etc. If not provided, it defaults to NULL.

  > Example: `none`

* ActivitySettings = JSON Settings for archiving file after extract is finished such as dedupe to only store unique file, archive directory location in data lake. If not provided, it defaults to NULL.

  > Example: `none`

* LineageKey = Auto generated lineage key by the framework for audit trail of source file

  > Example: `'D3939E62-E6C5-4804-946B-1B567906735D'`

