| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | Package Group required for orchestration Grouping for Pipelines that share common configuration like a source system or source database. Properties can be set at the Pipeline Group level and inherited down.    |
| Schema        | config                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | PackageGroup                                                                                                                                                        |

---

## Table Definition

| Column                     | Description                                                                                                                                                                                                                                                                     | Example                                 |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|
| PackageGroup               | Related orchestration Package Group                                                                                                                                                                                                                                             | AW                                      |
| Monitored                  | Execution stage: Ingest, Extract, Load, Refresh, Export                                                                                                                                                                                                                         | Ingest                                  |
| Sort Order             | TSQL Statement or Stored Procedure and parameters to execute after Pipeline. Use this for data validation and data quality. Can also be inherited by the child Pipelines                                                                                                        | 0, 1                 |

---

## Sample T-SQL to Add a New Package Group

```sql
INSERT INTO config.PackageGroups 
      ([PackageGroup]
      ,[Monitored]
      ,[SortOrder])
VALUES('AW', 1, NULL);
