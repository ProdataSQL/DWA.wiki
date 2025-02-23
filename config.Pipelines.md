|   |   |
|---|---|     
| Description       | stores one row per Pipeline across all stages (Ingest,Extract,Load,Export,Refresh). Use this table to add a new pipeline    |    
| Schema       | config     |
| Object Type | Table      |
| Primary Key | PipelineID |

<b>Table Definition</b>     
| Column       | Description     | Example
|---|---|---|         
| PipelineID | Primary Key&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;    | 1,2,3 
| Pipeline | Logical Name of the Pipeline    | Ingest AW SFTP
| PipelineGroupID | FK to the PipelineGroup that defines parent properties which will be inherited    | 1,2,3  
| PipelineSequence | Sequence number for orchestration. All pipelines with same sequence will be executed in parallel. Loose Standard is:<BR>100 Ingest.  Copying data into One Lake (Bronze)<BR>200 Extract. Copying data into Lakehouse (Silver)<BR>300 Transform and Load. Transforming data into DW with TSQL View or SProc Template (Gold)<BR>400 Refresh. Refresh Semantic Model<BR>500 Export. Export data from data warehouse or lakehouse | 100,200,300
| Pipeline | Logical Name of the Pipeline    | Ingest AW SFTP
| SourceSettings | JSON Parameters for the Source of Pipelines. The content will vary depending on each specific template. Json properties can be inherited from the parent PipelineGroup | {"Drive": "AdventureWorks", "Directory" : "AW/erp", "File" : "*.xlsx"}
| TargetSettings | JSON Parameters for the target of the Pipeline Logical Name of the Pipeline. This could be the name of the target folder if an Ingest or the name of lakehouse table to write to if an extract. Json properties can be inherited from the parent PipelineGroup   | {"Directory": "landing/aw"}Ingest AW SFTP
| ActivitySettings | Optional Parameter for a transform. This could be de-dupe instructions or an XLST transform if the template is XML. Often left empty    | {"Dedupe":true}
| Enabled | 1 (Default) if the pipeline is enabled | 0 | 1
| PackageGroup | Name of the related Package Group for orchestration. Can also be inherited from parent PipelineGroup | AW
| TableID | Only used for Load Stage. FK to the Dimensional Model table to Load | 1,2,3
| Stage | Name of the Stage. This can be used to only execute a stage:<BR>Ingest<BR>Extract<BR>Load<BR>Refresh<BR>Export | Extract
| PostExecuteSQL | TSQL Statement or Stored Procedure and parameters to execute after Pipeline. Use this for data validation and data quality | usp_Finance_PostExecute
| PreExecuteSQL | TSQL Statement or Stored Procedure and parameters to execute after Pipeline. Use this for any preparation work before pipeline. | usp_Finance_PreExecute
| Template| Name of the library Template to execute can be Fabric Pipeline, Notebook or any other supported Artefact. This is often blank as can be inherited from parent PipelineGroup  | Extract-CSV
| SourceConnectionSettings| Json Parameters for source connection such as SFTP Server, database or API  This is often blank as can be inherited from parent PipelineGroup  | {"Host":"prodatasftp.blob.core.windows.net", "Port":22,  "Username":"prodatasftp.prodata","keyvault":"https://kv-fabric-dev.vault.azure.net/", "SecretName":"prodata-sftp-password"}
| TargetConnectionSettings| Json Parameters for target connection such as SFTP Server, database or API. This is often blank as can be inherited from parent PipelineGroup  | { "sharepoint_url":"prodata365.sharepoint.com","site":"Fabric","tenant_id":"d8ca992a-5fbe-40b2-9b8b-844e198c4c94","app_client_id":"app-fabricdw-dev-clientid","app_client_secret":"app-fabricdw-dev-clientsecret","keyvault":"kv-fabric-dev"}
| SourceConfigurationID | FK to Configurations table with ConnectionSettings.  This is often blank as can be inherited from parent PipelineGroup  | 1,2,3
| TargetConfigurationID | FK to Configurations table with ConnectionSettings.  This is often blank as can be inherited from parent PipelineGroup  | 1,2,3
| ContinueOnError | 1 = Continue ETL if Error occurs<BR>0=Fail entire ETL Process on error. Default is 0. This is often blank as can be inherited from parent PipelineGroup  | 1,0,null
| Comments | Comments for annotation  | 


Todo: add Links to FKs

<b>Related Tables</b>
Todo: List link to related Tables

<b>Sample TSQL to add a New Pipeline to metadata</b>

