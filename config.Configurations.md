| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | Configuration details for various data connections where each row represents a unique configuration with attributes such as the configuration name, connection parameters, and whether the configuration is enabled.   |
| Schema        | config                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | ConfigurationID                                                                                                                                                      |

---

## Table Definition

| Column             | Description                                                                                                       | Example                                                                                                         |
|--------------------|-------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| ConfigurationID    | Primary Key                                                                                                       | 1, 2, 3                                                                                                         |
| ConfigurationName  | Name of the configuration or connection                                                                          | LakehouseID, Fabric-Workspace, Prodata-Sharepoint                                                                |
| ConnectionSettings | JSON object containing connection-specific settings, such as API keys, URLs, or credentials                      | `{"DataLakeHouseID" : "xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx"}`                                                   |
| Enabled            | Flag indicating whether the configuration is active (1 = Active, 0 = Inactive)                                  | 1                                                                                                               |


---

## Foreign Keys

| Foreign Table       | Foreign Key Column     |
|---------------------|------------------------|
| config.Configurations                            | ConfigurationID  |



---

## Sample T-SQL to Add a New Pipeline

```sql
INSERT INTO [config].[Datasets]
      ([ConfigurationID]
      ,[ConfigurationName]
      ,[ConnectionSettings]
      ,[Enabled])
VALUES(1, 'LakehouseID', '{"DataLakeHouseID" : "xxxxxxx-xxx2-xxxx-bxxx-xxxxxxcxxxce"}', 1);
