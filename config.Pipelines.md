<table style="width: 100%; border-collapse: collapse;" border="1">
<tr><td style="width: 200px;"><b>Description</b></td><td>stores one row per Pipeline across all stages (Ingest,Extract,Load,Export,Refresh). Use this table to add a new pipeline</td></tr>
<tr><td style="width: 200px;"><b>Schema</b></td><td>config</td></tr>
<tr><td style="width: 200px;"><b>Object Type</b></td><td>Table</td></tr>
<tr><td style="width: 200px;"><b>Primary Key</b></td><td>PipelineID</td></tr>
</table>

---

## Table Definition

<table style="width: 100%; border-collapse: collapse;" border="1">
<tr>
<th style="width: 200px;">Column</th>
<th>Description</th>
<th style="width: 200px;">Example</th>
</tr>
<tr><td>PipelineID</td><td>Primary Key</td><td>1, 2, 3</td></tr>
<tr><td>PipelineGroupID</td><td>FK to the PipelineGroup that defines parent properties which will be inherited </td><td>1, 2, 3</td></tr>
<tr><td>PipelineSequence</td><td>Sequence number for orchestration. All pipelines with same sequence will be executed in parallel. Loose Standard is:<BR>100 Ingest.  Copying data into One Lake (Bronze)<BR>200 Extract. Copying data into Lakehouse (Silver)<BR>300 Transform and Load. Transforming data into DW with TSQL View or SProc Template (Gold)<BR>400 Refresh. Refresh Semantic Model<BR>500 Export. Export data from data warehouse or lakehouse</td><td>100,200,300</td></tr>
<tr><td>Pipeline</td><td>Logical Name of the Pipeline</td><td>Ingest AW SFTP</td></tr>
<tr><td>SourceSettings</td><td>JSON Parameters for the Source of Pipelines. The content will vary depending on each specific template. Json properties can be inherited from the parent PipelineGroup</td><td>{"Drive": "AdventureWorks", "Directory" : "AW/erp", "File" : "*.xlsx"}</td></tr>
<tr><td>TargetSettings</td><td>JSON Parameters for the target of the Pipeline Logical Name of the Pipeline. This could be the name of the target folder if an Ingest or the name of lakehouse table to write to if an extract. Json properties can be inherited from the parent PipelineGroup</td><td>{"Directory": "landing/aw"}</td></tr>
<tr><td>ActivitySettings</td><td>Optional transform parameters (e.g. dedupe, XLST)</td><td>{ "Dedupe": true }</td></tr>
<tr><td>Enabled</td><td>1 (Default) if the pipeline is enabled</td><td>0 \| 1</td></tr>
<tr><td>PackageGroup</td><td>Related orchestration Package Group</td><td>AW</td></tr>
<tr><td>PostExecuteSQL</td><td>TSQL Statement or Stored Procedure and parameters to execute after Pipeline. Use this for data validation and data quality. Can also be inherited by the child Pipelines</td><td>usp_Finance_PostExecute</td></tr>
<tr><td>PreExecuteSQL</td><td>TSQL Statement or Stored Procedure and parameters to execute before Pipeline. Use this for any preparation work before pipeline. Can also be inherited by the child Pipelines</td><td>usp_Finance_PreExecute</td></tr>
<tr><td>Template</td><td>Name of the library Template to execute can be Fabric Pipeline, Notebook or any other supported Artefact. This is often blank as can be inherited from parent PipelineGroup</td><td>Extract-CSV</td></tr>
<tr><td>SourceConnectionSettings</td><td>Json Parameters for source connection such as SFTP Server, database or API  This is often blank as can be inherited from parent PipelineGroup</td><td>{ "Host": "...", "Port": 22, ... }</td></tr>
<tr><td>TargetConnectionSettings</td><td>Json Parameters for target connection such as SFTP Server, database or API. This is often blank as can be inherited from parent PipelineGroup</td><td>{ "Host": "...", "Port": 22, ... }</td></tr>
<tr><td>SourceConfigurationID</td><td>FK to Configurations table with ConnectionSettings.  This is often blank as can be inherited from parent PipelineGroup</td><td>1, 2, 3</td></tr>
<tr><td>TargetConfigurationID</td><td>FK to Configurations table with ConnectionSettings.  This is often blank as can be inherited from parent PipelineGroup</td><td>1, 2, 3</td></tr>
<tr><td>ContinueOnError</td><td>1 = Continue, 0 = Fail on error. Default is 0</td><td>1, 0, null</td></tr>
<tr><td>Comments </td><td>Comments for annotation</td><td></td></tr>
</table>

---

## Foreign Keys

<table style="width: 100%; border-collapse: collapse;" border="1">
<tr>
<th style="width: 200px;">Table</th>
<th style="width: 300px;">Foreign Table</th>
<th style="width: 200px;">Foreign Key Column</th>
</tr>
<tr><td>config.Pipelines</td><td>config.Configurations</td><td>SourceConfigurationID</td></tr>
<tr><td>config.Pipelines</td><td>config.PackageGroups</td><td>PackageGroup</td></tr>
<tr><td>config.Pipelines</td><td>config.PipelineGroups</td><td>PipelinegroupID</td></tr>
<tr><td>config.Pipelines</td><td>config.Templates</td><td>Template</td></tr>
</table>

---

## Related Tables

<table style="width: 100%; border-collapse: collapse;" border="1">
<tr>
<th style="width: 200px;">Table</th>
<th style="width: 500px;">Link</th>
</tr>
<tr>
<td>config.PipelineGroups</td>
<td><a href="https://github.com/ProdataSQL/DWA/wiki/config.PipelineGroups" target="_blank">https://github.com/ProdataSQL/DWA/wiki/config.PipelineGroups</a></td>
</tr>
<tr>
<td>config.Templates</td>
<td><a href="https://github.com/ProdataSQL/DWA/wiki/config.Templates" target="_blank">https://github.com/ProdataSQL/DWA/wiki/config.Templates</a></td>
</tr>
<tr>
<td>config.Configurations</td>
<td></td>
</tr>
<tr>
<td>config.PackageGroups</td>
<td></td>
</tr>
</table>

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
