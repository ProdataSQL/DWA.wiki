| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | Defines related EDW tables for each package group, used for operations dashboard to monitor the loads     |
| Schema        | config                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | PackageGroup & TableID                                                                                                                                                      |

---

## Table Definition

| Column                  | Description                                                                                                                                                                                                                                                         | Example                                                                                           |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| PackageGroup              | Logical name of the related parent package group defined in config.PackageGroups                                                                                                                                                                                                                                                              | AW, Sales                                                                                           |
| TableID         | Related TableID                                                                                                                                                                                             | 1, 2, 3                                                                                          |


---

## Foreign Keys

| Foreign Table       | Foreign Key Column     |
|---------------------|------------------------|
| [config.PackageGroups](https://github.com/ProdataSQL/DWA/wiki/config.PackageGroups)     | PackageGroup           |
| [config.edwTables](https://github.com/ProdataSQL/DWA/wiki/config.edwTables)                             | TableID           |


---

## Sample T-SQL to add a new PackagegroupTables

```sql
INSERT INTO config.[PackageGroupTables] 
      ([PackageGroup]
      ,[TableID])
VALUES('AW', 2);
