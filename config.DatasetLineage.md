| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | Table to tract the dataset changes for operations dashboard to audit and track the source data lineage |
| Schema        | config                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | No primary key                                                                                                                                                      |

---

## Table Definition
| Column             | Description                                                                                                       | Example                                                                                                         |
|--------------------|-------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Dataset    | The name or identifier of the dataset                                                                                                       | Finance-GL                                                                                                         |
| DatasetTableName  | The specific table name within the dataset                                                                          | FactSales                                                                |
| SourceDatabase | The name of the database where the source data resides                      | SalesDB                                                   |
| SourceObject            | The object within the database used as the source (e.g., table or view)                                  | reports.Finance                                                                                                               |
| SourceType | Type of the source object, such as "Table" or "View"                      | View                                                   |
| SourceConnection | Connection string or identifier to connect to the source system or database                      | `{"DataLakeHouseID" : "xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxx"}`                                                   |
| PipelineID | Identifier for the data pipeline used to process or load the data                      | 1, 2, 3                                                   |

---


## Foreign Keys

| Foreign Table       | Foreign Key Column     |
|---------------------|------------------------|
| [config.Datasets](https://github.com/ProdataSQL/DWA/wiki/config.Datasets)     | Dataset        |
| [config.Pipelines](https://github.com/ProdataSQL/DWA/wiki/config.Pipelines)     | PipelineID               |

---

## Sample T-SQL to Add a New row

```sql
INSERT INTO config.Pipelines 
      ([Dataset]
      ,[DatasetTableName]
      ,[SourceDatabase]
      ,[SourceObject]
      ,[SourceType]
      ,[SourceConnection]
      ,[PipelineID])
VALUES('Finance', 'FactFinance', 'SalesDB', 'reports.Finance', 'View', 
       '{"lakehouse":"FabricLH","lakehouseId" : "xxxxx-xxxxx-xxxx-xxxx-xxxxxxxxxx", "workspaceId":"xxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxx"}', 5);
