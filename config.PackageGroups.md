| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | A package group is a high-level category used to logically organize pipelines based on a common theme or business function. It simplifies data management, governance, and analysis by grouping similar data assets together.    |
| Schema        | config                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | PackageGroup                                                                                                                                                        |

---

## Table Definition

| Column                     | Description                                                                                                                                                                                                                                                                     | Example                                 |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|
| PackageGroup               | Logical name of the package group                                                                                                                                                                                                                                             | AW                                      |
| Monitored                  | Tracking status for monitoring dashboard                                                                                                                                                                                                                         | 0, 1                                  |
| Sort Order             | Specifies the execution order of the package groups                                                                                                        | 0, 1, 2                 |

---

## Sample T-SQL to Add a New Package Group

```sql
INSERT INTO config.PackageGroups 
      ([PackageGroup]
      ,[Monitored]
      ,[SortOrder])
VALUES('AW', 1, NULL);
