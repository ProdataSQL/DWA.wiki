| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | The datasets table stores information about datasets being monitored. It includes the dataset name, whether it’s being monitored, how old the data can be before it's considered stale, the related package group, configuration details, and the data owner. This helps ensure data is fresh and properly managed.    |
| Schema        | config                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | Dataset                                                                                                                                                      |

---

## Table Definition

| Column           | Description                                                                                           | Example     |
|------------------|-------------------------------------------------------------------------------------------------------|-------------|
| Dataset          | Name of the dataset                                                                   | Finance-GL  |
| Monitored        | Flag indicating whether the dataset is actively monitored. (1 = Monitored, 0 = Not Monitored)        | 1           |
| MaxAgeHours      | Maximum age in hours before the dataset is considered stale or outdated.                              | 24          |
| PackageGroup     | Name of the package group to which the dataset belongs.                                                | AW          |
| ConfigurationID  | Foreign key that refers to the configuration settings associated with the dataset.                    | 4           |
| DataOwner        | Name of the data owner or responsible party for the dataset.                                          | Prodata     |

---

## Foreign Keys

| Foreign Table       | Foreign Key Column     |
|---------------------|------------------------|
| [config.Configurations](https://github.com/ProdataSQL/DWA/wiki/config.Configurations)                            | ConfigurationID  |



---

## Sample T-SQL to Add a New Pipeline

```sql
INSERT INTO [config].[Datasets]
      ([Dataset]
      ,[Monitored]
      ,[MaxAgeHours]
      ,[PackageGroup]
      ,[ConfigurationID]
      ,[DataOwner])
VALUES('Finance-GL', 1, 24, 'AW', 4, 'Prodata');
