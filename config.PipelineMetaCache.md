| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | Hash-based fingerprint representing the current state of data in the Pipelines, PipelineGroups, and related Configurations tables. It is used for change detection and rebuilds PipelineMeta table upon any change. |
| Schema        | config                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | No Primary Key                                                                                                                                                      |

---

## Table Definition

| Column                   | Description                                                                                                 | Example                                                                                                       |
|--------------------------|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| ChecksumToken               | Checksum value across config.Pipelines, config.PipelineGroups, and config.Configurations tables                                                                    | -802706329                                                                                                             |


---

## Related Tables 

* [config.PipelineMeta](https://github.com/ProdataSQL/DWA/wiki/config.PipelineMeta)

---

## Sample T-SQL that checks and updates new checksumToken  

```sql
exec [config].[usp_PipelineQueue];
