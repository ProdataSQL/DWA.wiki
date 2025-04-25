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
| ChecksumToken               | Primary key identifier for the pipeline.                                                                    | 1                                                                                                             |

---

## Related Tables 

* [config.Pipelines](https://github.com/ProdataSQL/DWA/wiki/config.Pipelines)
* [config.PipelineGroups](https://github.com/ProdataSQL/DWA/wiki/config.PipelineGroups)
* [config.Templates](https://github.com/ProdataSQL/DWA/wiki/config.Templates)
* [config.Configurations](https://github.com/ProdataSQL/DWA/wiki/config.Configurations)
* [config.PackageGroups](https://github.com/ProdataSQL/DWA/wiki/config.PackageGroups)

---

## Sample T-SQL to Add a New CheckumToken 

```sql
exec [config].[usp_PipelineBuildMetaData];
