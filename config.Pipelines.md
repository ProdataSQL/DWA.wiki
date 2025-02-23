|   |   |
|---|---|     
| Description       | stores one row per Pipeline across all stages (Ingest,Extract,Load,Export,Refresh). Use this table to add a new pipeline    |    
| Schema       | config     |
| Object Type | Table      |
| Primary Key | PipelineID |

<b>Table Definition</b>     
| Column       | Description     | Example
|---|---|---|         
| PipelineID | Primary Key    | 1,2,3 
| Pipeline | Logical Name of the Pipeline    | Ingest AW SFTP
| PipelineGroupID | FK to the PipelineGroup that defines parent properties which will be inherited    | 1,2,3  
| PipelineSequence | Sequence number for orchestration. All pipelines with same sequence will be executed in parallel. Loose Standard is:<BR>100 Ingest.  Copying data into One Lake (Bronze)<BR>200 Extract. Copying data into Lakehouse (Silver)<BR>300 Transform and Load. Transforming data into DW with TSQL View or SProc Template (Gold)<BR>400 Refresh. Refresh Semantic Model<BR>500 Export. Export data from data warehouse or lakehouse | 100,200,300
| Pipeline | Logical Name of the Pipeline    | Ingest AW SFTP
| SourceSettings | JSON Parameters for the Source of Pipelines. The content will vary depending on each specific template. Json properties can be inherited from the parent PipelineGroup | {"Drive": "AdventureWorks", "Directory" : "AW/erp", "File" : "*.xlsx"}
| TargetSettings | JSON Parameters for the target of the Pipeline Logical Name of the Pipeline. This could be the name of the target folder if an Ingest or the name of lakehouse table to write to if an extract. Json properties can be inherited from the parent PipelineGroup   | {"Directory": "landing/aw"}Ingest AW SFTP
| ActivitySettings | Optional Parameter for a transform. This could be de-dupe instructions or an XLST transform if the template is XML    | {"Dedupe":true}
| Enabled | 1 (Default) if the pipeline is enabled | 0 | 1
| PackageGroup | 1 (Default) if the pipeline is enabled | 0 | 1
| Enabled | 1 (Default) if the pipeline is enabled | 0 | 1
| Enabled | 1 (Default) if the pipeline is enabled | 0 | 1



<b>Related Tables</b>
Todo: List link to related Tables

<b>Sample TSQL to add a New Pipeline to metadata</b>

