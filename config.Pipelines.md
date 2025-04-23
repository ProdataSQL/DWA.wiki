| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | A pipeline represents a unit of execution and can be any supported Template, such as a notebook, Fabric Pipeline, stored procedure, or other artifacts. Each pipeline is stored as a row across all stages (Ingest, Extract, Load, Export, Refresh). <br><br> To generate a list of pipelines for a specific Package Group, use the following stored procedure call in the Meta database   <br><br> `Exec config.usp_PipelineQueue ‘AW’`    |
| Schema        | config                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | PipelineID                                                                                                                                                      |

---

## Table Definition

| Column                  | Description                                                                                                                                                                                                                                                         | Example                                                                                           |
|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| PipelineID              | Primary Key                                                                                                                                                                                                                                                              | 1, 2, 3                                                                                           |
| PipelineGroupID         | FK to the PipelineGroup that defines parent properties which will be inherited                                                                                                                                                                                           | 1, 2, 3                                                                                           |
| PipelineSequence        | Sequence number for orchestration. All pipelines with the same sequence will be executed in parallel. Loose Standard is: <br>100 Ingest. Copying data into One Lake (Bronze)<br>200 Extract. Copying data into Lakehouse (Silver)<br>300 Transform and Load. Transforming data into DW with TSQL View or SProc Template (Gold)<br>400 Refresh. Refresh Semantic Model<br>500 Export. Export data from data warehouse or lakehouse | 100, 200, 300                                                                                   |
| Pipeline                | Logical Name of the Pipeline                                                                                                                                                                                                                                               | Ingest AW SFTP                                                                                   |
| SourceSettings          | JSON Parameters for the Source of Pipelines. The content will vary depending on each specific template. Json properties can be inherited from the parent PipelineGroup.                                                                                                 | `{"Drive": "AdventureWorks", "Directory": "AW/erp", "File": "*.xlsx"}`                           |
| TargetSettings          | JSON Parameters for the target of the Pipeline Logical Name of the Pipeline. This could be the name of the target folder if an Ingest or the name of lakehouse table to write to if an extract. Json properties can be inherited from the parent PipelineGroup.               | `{"Directory": "landing/aw"}`                                                                     |
| ActivitySettings        | Optional transform parameters (e.g. dedupe, XLST)                                                                                                                                                                                                                        | `{"Dedupe": true}`                                                                                 |
| Enabled                 | 1 (Default) if the pipeline is enabled                                                                                                                                                                                                                                    | 0 \| 1                                                                                             |
| PackageGroup            | Related orchestration Package Group                                                                                                                                                                                                                                      | AW                                                                                                |
| PostExecuteSQL          | TSQL Statement or Stored Procedure and parameters to execute after Pipeline. Use this for data validation and data quality. Can also be inherited by the child Pipelines                                                                                                 | `usp_Finance_PostExecute`                                                                         |
| PreExecuteSQL           | TSQL Statement or Stored Procedure and parameters to execute before Pipeline. Use this for any preparation work before pipeline. Can also be inherited from the parent PipelineGroup                                                                                      | `usp_Finance_PreExecute`                                                                          |
| Template                | Name of the library Template to execute, can be Fabric Pipeline, Notebook or any other supported Artefact. This is often blank as it can be inherited from the parent PipelineGroup.                                                                                      | Extract-CSV                                                                                      |
| SourceConnectionSettings| JSON Parameters for source connection such as SFTP Server, database, or API. This is often blank as it can be inherited from the parent PipelineGroup.                                                                                                                  | `{"Host": "...", "Port": 22, ...}`                                                                |
| TargetConnectionSettings| JSON Parameters for target connection such as SFTP Server, database, or API. This is often blank as it can be inherited from the parent PipelineGroup.                                                                                                                  | `{"Host": "...", "Port": 22, ...}`                                                                |
| SourceConfigurationID   | FK to Configurations table with ConnectionSettings. This is often blank as it can be inherited from the parent PipelineGroup.                                                                                                                                               | 1, 2, 3                                                                                           |
| TargetConfigurationID   | FK to Configurations table with ConnectionSettings. This is often blank as it can be inherited from the parent PipelineGroup.                                                                                                                                               | 1, 2, 3                                                                                           |
| ContinueOnError         | 1 = Continue, 0 = Fail on error. Default is 0                                                                                                                                                                                                                             | 1, 0, null                                                                                       |
| Comments                | Comments for annotation                                                                                                                                                                                                                                                    |                                                                                                   |


---

## Foreign Keys

| Foreign Table       | Foreign Key Column     |
|---------------------|------------------------|
| [config.PipelineGroups](https://github.com/ProdataSQL/DWA/wiki/config.PipelineGroups)     | PipelineGroupID        |
| [config.Templates](https://github.com/ProdataSQL/DWA/wiki/config.Templates)     | Template               |
| [config.Configurations](https://github.com/ProdataSQL/DWA/wiki/config.Configurations)                            | SourceConfigurationID  |
| [config.PackageGroups](https://github.com/ProdataSQL/DWA/wiki/config.PackageGroups)                             | PackageGroup           |


---

## Sample T-SQL to Add a New Pipeline

```sql
INSERT INTO config.Pipelines 
      ([PipelineID]
      ,[Pipeline]
      ,[PipelineGroupID]
      ,[PipelineSequence]
      ,[SourceSettings]
      ,[TargetSettings]
      ,[ActivitySettings]
      ,[Enabled]
      ,[PackageGroup]
      ,[TableID]
      ,[Stage]
      ,[PostExecuteSQL]
      ,[Template]
      ,[PreExecuteSQL]
      ,[SourceConnectionSettings]
      ,[TargetConnectionSettings]
      ,[SourceConfigurationID]
      ,[TargetConfigurationID]
      ,[ContinueOnError]
      ,[JoinSQL]
      ,[Comments])
VALUES(1, 'Copy AW SFTP files', 1, 100, '{"Directory":"/aw/","File":"*.*"}', 
       '{"Directory": "landing/AdventureWorks/erp"}', NULL, 1, 'AW', NULL, NULL, 
       NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL, NULL, 'Copy Sharepoint Files');
