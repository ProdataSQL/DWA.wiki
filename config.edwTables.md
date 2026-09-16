| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | A central metadata repository for configuring dimension and fact tables in a star schema architecture. It enables a metadata-driven approach for managing schema generation, data loading strategies, and table-specific behaviours. Each row defines properties and behaviours for a specific dimension or fact table.    |
| Schema        | config                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | TableID                                                                                                                                                      |

---

## Table Definition

| Column                  | Description                                                                                                                                                                                                                   | Example                                       |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| TableID                 | Primary Key                                                                                                                                                                                                                   | 1                                             |
| SchemaName              | Target schema where the table will be created or loaded into.                                                                                                                                                                 | aw                                            |
| TableName               | Name of the table (either Fact or Dimension) as it appears in the data warehouse.                                                                                                                                              | DimDate                                       |
| LoadDescription         | Optional textual description of the table or load process.                                                                                                                                                                     | Calendar dimension table                      |
| TableType               | Type of table, e.g., 'Fact' or 'Dim'. Drives two defaults: UpdateFlag (Facts default to 0/no update, Dims default to 1) and TablePrefix (Facts default to 'f', Dims default to the first letter of the table name with "Dim" stripped).                                                                                                                                                                                         | Dim                                           |
| SourceObject            | Name of the source object (e.g., view or stored procedure) from which data will be loaded.                                                                                                                                      | aw_int.Date                                   |
| SourceType              | Indicates the type of source object: View or Stored Procedure. 'Proc' just executes the object directly; 'View' runs the full column-mapping/join/insert/update/dedupe pipeline.                                                                                                                                                                | View                                          |
| BusinessKeys            | Comma-separated list of business keys used to identify unique records.                                                                                                                                                         | DateKey                                       |
| PrimaryKey              | Primary key column(s) for the table. Required whenever Identity=1.                                                                                                                                                                                           | DateKey                                       |
| DefaultPackageGroup     | Logical grouping name for orchestrating ETL packages.                                                                                                                                                                           | AW                                            |
| TablePrefix             | Prefix added to table names for categorization and used in dynamically generated SQL (joins, select lists).                                                                                                                                                                                | dt                                            |
| Enabled                 | Flag to indicate whether this configuration is active.                                                                                                                                                                         | 1                                             |
| InsertFlag              | Indicates if insert operation is enabled. Defaults to 1 if null. Forced to 0 if CTAS or AutoDrop are set to 1.                                                                                                                                                                                     | 1                                             |
| UpdateFlag              | Indicates if update operation is enabled. Defaults to 0 for Fact, 1 for Dim, if not set.                                                                                                                                                                                      | 0                                             |
| DeleteFlag              | Indicates if delete operation is enabled. Defaults to 1 automatically if DeleteDDL is populated, else 0.                                                                                                                                                                                     | 0                                             |
| DedupeRows              | Indicates whether duplicate rows should be removed before loading. If 1, keeps only one row per BusinessKeys value from the source. Defaults to keeping the most recently extracted row, unless DedupeOrderBy says otherwise.                                                                                                                                                             | 1                                             |
| AutoDrop                | If enabled, the table will be dropped and recreated during processing.                                                                                                                                                         | 0                                             |
| CTAS                    | If enabled, use 'Create Table As Select' to create table dynamically.                                                                                                                                                          | 0                                             |
| AutoTruncate            | Indicates whether the table should be truncated before loading new data.                                                                                                                                                       | 1                                             |
| DeleteDDL               | Custom SQL script for deleting data from the table.                                                                                                                                                                             | DELETE FROM DimDate WHERE DateKey > 20230101 |
| SkipSqlCondition        | Conditional SQL used to determine whether to skip the load.                                                                                                                                                                    | SELECT 1 WHERE NOT EXISTS (...)              |
| PrestageSourceFlag      | Indicates if prestaging is required for the source.                                                                                                                                                                            | 0                                             |
| PrestageTargetFlag      | Indicates if prestaging is required for the target.                                                                                                                                                                            | 0                                             |
| PrestageSchema          | Schema where the prestage table will reside.                                                                                                                                                                                   | stg                                           |
| PrestageTable           | Name of the prestage table.                                                                                                                                                                                                    | stg_DimDate                                   |
| DeltaTargetObject       | Target object used for delta/incremental load logic.                                                                                                                                                                           | Delta_DimDate                                 |
| PreLoadSQL              | SQL or stored procedure to execute before loading the table.                                                                                                                                                                   | EXEC usp_PreDimDate                           |
| PostLoadSQL             | SQL or stored procedure to execute after loading the table.                                                                                                                                                                    | EXEC usp_PostDimDate                          |
| WhereSQL                | Custom SQL WHERE clause used during data extraction.                                                                                                                                                                           | WHERE Year = 2025                             |
| JoinType                | Type of SQL join to use in merge logic (e.g., inner, left).                                                                                                                                                                    | LEFT JOIN                                     |
| Language                | Language or locale info, if applicable.                                                                                                                                                                                        | en-US                                         |
| SchemaDrift             | Flag to detect and handle schema changes.                                                                                                                                                                                      | 1                                             |
| IsIncremental           | Indicates if the load is incremental.                                                                                                                                                                                          | 0                                             |
| SCD                     | Indicates if the table uses Slowly Changing Dimension logic.                                                                                                                                                                   | 1                                             |
| Identity                | Name of the identity (surrogate key) column used in the table.                                                                                                                                                                 | DateID                                        |




---

## Sample T-SQL to Add a New Table

```sql
INSERT INTO [config].[edwTables]
      ([TableID]
      ,[SchemaName]
      ,[TableName]
      ,[LoadDescription]
      ,[TableType]
      ,[SourceObject]
      ,[SourceType]
      ,[BusinessKeys]
      ,[PrimaryKey]
      ,[DefaultPackageGroup]
      ,[TablePrefix]
      ,[Enabled]
      ,[InsertFlag]
      ,[UpdateFlag]
      ,[DeleteFlag]
      ,[DedupeRows]
      ,[AutoDrop]
      ,[CTAS]
      ,[AutoTruncate]
      ,[DeleteDDL]
      ,[SkipSqlCondition]
      ,[PrestageSourceFlag]
      ,[PrestageTargetFlag]
      ,[PrestageSchema]
      ,[PrestageTable]
      ,[DeltaTargetObject]
      ,[PreLoadSQL]
      ,[PostLoadSQL]
      ,[WhereSQL]
      ,[JoinType]
      ,[Language]
      ,[SchemaDrift]
      ,[IsIncremental]
      ,[SCD]
      ,[Identity])
VALUES(1, 'aw', 'DimDate', NULL, 'Dim', 'aw_int.Date', 'View', 'DateKey', 'DateKey', 'AW', 'dt', 
       1, NULL, 0, NULL, NULL, NULL, NULL, 1, NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL, 
       NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL);
