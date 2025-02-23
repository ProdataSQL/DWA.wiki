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
| PipelineSequenbce | Sequence number for orchestration. All pipelines with same sequence will be executed in parallel. Loose Standard is:<BR>100 Ingest.  Copying data into One Lake (Bronze)<BR>200 Extract. Copying data into Lakehouse (Silver)<BR>300 Transform and Load. Transforming data into DW with TSQL View or SProc Template (Gold)<BR>400 Refresh. Refresh Semantic Model<BR>500 Export. Export data from data warehouse or lakehouse


<b>Related Tables</b>
Todo: List link to related Tables

<b>Sample TSQL to add a New Pipeline to metadata</b>

