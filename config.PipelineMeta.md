| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | A materialized table used by the metadata framework to optimize query performance. It is populated either by a stored procedure and automatically updated via triggers when changes occur in related configuration tables. This table serves as a central reference for pipeline metadata, reducing the need for frequent joins across multiple tables. |
| Schema        | config                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | PipelineID                                                                                                                                                      |

---

## Table Definition

| Column                   | Description                                                                                                 | Example                                                                                                       |
|--------------------------|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| PipelineID               | Primary key identifier for the pipeline.                                                                    | 1                                                                                                             |
| Pipeline                 | Logical name of the pipeline.                                                                               | Copy AW SFTP files                                                                                           |
| Template                 | Name of the template used for the pipeline (e.g., Copy, Extract, Load).                                     | Copy-SFTP-Prodata                                                                                            |
| SourceConnectionSettings | JSON settings for the source connection. May include credentials, URLs, or configuration keys.              | `{"sharepoint_url":"...", "site":"Fabric"}`                                                                  |
| TargetConnectionSettings | JSON settings for the target connection.                                                                    | `{"DataLakeHouseID":"..."}`                                                                                   |
| SourceSettings           | JSON settings specific to the source data (e.g., path, file format, filters).                              | `{"Directory":"/aw/","File":"*.*"}`                                                                           |
| TargetSettings           | JSON settings for the target destination (e.g., target folder, schema).                                     | `{"SchemaName":"aw_stg"}`                                                                                     |
| ActivitySettings         | JSON for optional activity-level parameters such as deduplication or archiving.                             | `{"ArchiveDirectory":"raw/AdventureWorks/erp"}`                                                               |
| PipelineSequence         | Sequence number indicating the execution order. Pipelines with the same number may run in parallel.         | 100, 200, 300                                                                                                 |
| PackageGroup             | Name of the group the pipeline belongs to for orchestration.                                                | AW                                                                                                            |
| PreExecuteSQL            | Optional SQL or procedure to run before the pipeline.                                                       | `usp_PreValidate`                                                                                            |
| PostExecuteSQL           | Optional SQL or procedure to run after the pipeline.                                                        | `usp_PostAudit`                                                                                               |
| Enabled                  | Flag indicating whether the pipeline is active (1 = Active, 0 = Inactive).                                  | 1                                                                                                             |
| Stage                    | Logical stage of the pipeline (e.g., Ingest, Extract, Load).                                                | Ingest, Extract, Load                                                                                        |
| TemplateType             | Type of template used (e.g., DataPipeline, Notebook).                                                       | DataPipeline                                                                                                  |
| TemplateID               | Unique identifier for the template.                                                                         | `AAB1D2BE-66A1-4260-AD99-00DBA7B2734A`                                                                         |
| TableID                  | Foreign key to the target table in the data warehouse (nullable for non-table pipelines).                   | 1, 2, 3                                                                                                       |

---

## Related Tables 

* [config.Pipelines](https://github.com/ProdataSQL/DWA/wiki/config.Pipelines)
* [config.PipelineGroups](https://github.com/ProdataSQL/DWA/wiki/config.PipelineGroups)
* [config.Templates](https://github.com/ProdataSQL/DWA/wiki/config.Templates)
* [config.Configurations](https://github.com/ProdataSQL/DWA/wiki/config.Configurations)
* [config.PackageGroups](https://github.com/ProdataSQL/DWA/wiki/config.PackageGroups)

---

## Sample T-SQL to refresh PipelineMeta

```sql
exec [config].[usp_PipelineBuildMetaData];
