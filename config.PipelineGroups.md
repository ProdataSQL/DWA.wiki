| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | Grouping for Pipelines that share common configuration like a source system or source database. Properties can be set at the Pipeline Group level and inherited down.    |
| Schema        | config                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | PipelineGroupID                                                                                                                                                      |

---

## Table Definition

| Column                     | Description                                                                                                                                                                                                                                                                     | Example                                 |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|
| PipelineGroupID            | Primary Key                                                                                                                                                                                                                                                                     | 1, 2, 3                                 |
| PipelineGroupName          | Logical Name of the group of pipelines                                                                                                                                                                                                                                          | Copy SFTP Pipeline                      |
| PipelineGroupDesc          | Logical description of the actions performed by the PipelineGroup                                                                                                                                                                                                              | Copy files from SFTP                    |
| Template                   | Name of the library Template to execute. Can be passed on the child table Pipelines                                                                                                                                                                                            | Copy-SFTP-Prodata                       |
| SourceSettings             | JSON Parameters for the Source of pipelines group. The content will vary depending on each specific template. Json properties can be inherited by the child Pipelines and also inherited from the parent Templates                                                              | `{ "Drive": "AdventureWorks", "Directory": "AW/erp", "File": "*.xlsx" }`     |
| TargetSettings             | JSON Parameters for the target of the pipelines group. This could be the name of the target folder if an Ingest or the name of Lakehouse table to write to if an extract. Json properties can be inherited by the child Pipelines and also inherited from the parent Templates | `{ "Directory": "landing/aw" }`         |
| Enabled                    | 1 (Default) if enabled                                                                                                                                                                                                                                                           | 0 &#124; 1                              |
| ActivitySettings           | Optional transform parameters (e.g. dedupe, XLST)                                                                                                                                                                                                                               | `{ "Dedupe": true }`                    |
| SourceConfigurationID      | Link to source config                                                                                                                                                                                                                                                           | 1, 2, 3                                 |
| TargetConfigurationID      | Link to target config                                                                                                                                                                                                                                                           | 1, 2, 3                                 |
| PackageGroup               | Related orchestration Package Group                                                                                                                                                                                                                                             | AW                                      |
| Stage                      | Execution stage: Ingest, Extract, Load, Refresh, Export                                                                                                                                                                                                                         | Ingest                                  |
| PostExecuteSQL             | TSQL Statement or Stored Procedure and parameters to execute after Pipeline. Use this for data validation and data quality. Can also be inherited by the child Pipelines                                                                                                        | usp_Finance_PostExecute                 |
| PreExecuteSQL              | TSQL Statement or Stored Procedure and parameters to execute before Pipeline. Use this for any preparation work before pipeline. Can also be inherited by the child Pipelines                                                                                                   | usp_Finance_PreExecute                  |
| SourceConnectionSettings   | JSON Parameters for source connection such as SFTP Server, database, or API. Can also be inherited by the child Pipelines                                                                                                                                                        | `{ "Host": "...", "Port": 22, ... }`    |
| TargetConnectionSettings   | JSON Parameters for target connection such as SFTP Server, database, or API. Can also be inherited by the child Pipelines                                                                                                                                                        | `{ "Host": "...", "Port": 22, ... }`    |
| ContinueOnError            | 1 = Continue, 0 = Fail on error. Default is 0                                                                                                                                                                                                                                    | 1, 0, null                              |


---

## Foreign Keys

<table style="width: 100%; border-collapse: collapse;" border="1">
<tr>
<th style="width: 300px;">Foreign Table</th>
<th style="width: 200px;">Foreign Key Column</th>
</tr>
<tr><td><a href="https://github.com/ProdataSQL/DWA/wiki/config.Pipelines" target="_blank">config.Pipelines</a></td><td>PipelineGroupID</td></tr>
<tr><td><a href="https://github.com/ProdataSQL/DWA/wiki/config.Templates" target="_blank">config.Templates</a></td><td>Template</td></tr>
<tr><td>config.Configurations</td><td>SourceConfigurationID</td></tr>
<tr><td>config.Configurations</td><td>TargetConfigurationID</td></tr>
</table>

---

## Sample T-SQL to Add a New Pipeline Group

```sql
INSERT INTO config.PipelineGroups 
      ([PipelineGroupID]
      ,[PipelineGroupName]
      ,[PipelineGroupDesc]
      ,[Template]
      ,[SourceSettings]
      ,[TargetSettings]
      ,[Enabled]
      ,[ActivitySettings]
      ,[SourceConfigurationID]
      ,[TargetConfigurationID]
      ,[PackageGroup]
      ,[Stage]
      ,[PostExecuteSQL]
      ,[PreExecuteSQL]
      ,[SourceConnectionSettings]
      ,[TargetConnectionSettings]
      ,[ContinueOnError])
VALUES(2, 'Extract Adventure Works CSV Files', 'Extract CSV Source files into Lakehouse', 
       'Extract-CSV', '{"header":true}', '{"SchemaName":"aw_stg"}',
       1, NULL, 3, 5, 'AW', 'Extract', NULL, NULL, NULL, NULL, 1);
