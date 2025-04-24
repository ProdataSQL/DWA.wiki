| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | Defines orchestration hierarchy between parent and child package groups and used to manage the execution flow     |
| Schema        | config                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | PackageGroup & childPackageGroup                                                                                                                                                      |

---

## Table Definition

| Column                  | Description                                                                                                                                                                                                                                                         | Example                                                                                           |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| PackageGroup              | Logical name of the related parent package group defined in config.PackageGroups                                                                                                                                                                                                                                                              | AW, Sales                                                                                           |
| ChildPackageGroup         | Logical name of the related child package group triggered under the parent package group                                                                                                                                                                                            | AW-Ops, AW-Finance                                                                                          |


---

## Foreign Keys

| Foreign Table       | Foreign Key Column     |
|---------------------|------------------------|
| [config.PackageGroups](https://github.com/ProdataSQL/DWA/wiki/config.PackageGroups)     | PackageGroup           |
| [config.PackageGroups](https://github.com/ProdataSQL/DWA/wiki/config.PackageGroups)                             | ChildPackageGroup           |


---

## Sample T-SQL to Add a New Child PackageGroup

```sql
INSERT INTO config.[PackageGroupLinks] 
      ([PackageGroup]
      ,[ChildPackageGroup])
VALUES('AW', 'AW-Ops');
