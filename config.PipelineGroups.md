<table style="width: 100%; border-collapse: collapse;" border="1">
<tr>
<td style="width: 200px;"><b>Description</b></td>
<td>Stores one row per group of pipelines that performs a common action (Ingest, Extract, Load, Export, Refresh). Use this table to add a new parent for pipelines for them to inherit common properties</td>
</tr>
<tr>
<td style="width: 200px;"><b>Schema</b></td>
<td>config</td>
</tr>
<tr>
<td style="width: 200px;"><b>Object Type</b></td>
<td>Table</td>
</tr>
<tr>
<td style="width: 200px;"><b>Primary Key</b></td>
<td>PipelineGroupID</td>
</tr>
</table>

### Table Definition
<table style="width: 100%; border-collapse: collapse;" border="1">
<tr>
<th style="width: 200px;">Column</th>
<th>Description</th>
<th style="width: 100px;">Example</th>
</tr>
<tr>
<td>PipelineGroupID</td>
<td>Primary Key</td>
<td>1,2,3</td>
</tr>
<tr>
<td>PipelineGroupName</td>
<td>Logical Name of the group of pipelines</td>
<td>Copy SFTP Pipeline</td>
</tr>
<tr>
<td>PipelineGroupDesc</td>
<td>Logical description of the actions performed by the PipelineGroup</td>
<td>Copy files from SFTP</td>
</tr>
<tr>
<td>Template</td>
<td>Name of the library Template to execute. Can be passed on the child table Pipelines</td>
<td>Copy-SFTP-Prodata</td>
</tr>
<tr>
<td>SourceSettings</td>
<td>JSON Parameters for the Source of pipelines group. The content will vary depending on each specific template. Json properties can be inherited by the child Pipelines and also inherited from the parent Templates</td>
<td>{ "Drive": "AdventureWorks", "Directory": "AW/erp", "File": "*.xlsx" }</td>
</tr>
<tr>
<td>TargetSettings</td>
<td>JSON Parameters for the target of the pipelines group. This could be the name of the target folder if an Ingest or the name of Lakehouse table to write to if an extract. Json properties can be inherited by the child Pipelines and also inherited from the parent Templates</td>
<td>{ "Directory": "landing/aw" }</td>
</tr>
<tr>
<td>Enabled</td>
<td>1 (Default) if the pipeline is enabled</td>
<td>0 | 1</td>
</tr>
<tr>
<td>ActivitySettings</td>
<td>Optional Parameter for a transform. This could be de-dupe instructions or an XLST transform if the template is XML. Often left empty</td>
<td>{ "Dedupe": true }</td>
</tr>
<tr>
<td>SourceConfigurationID</td>
<td>Stores the link to Configuration ID to retrieve the connection settings for the source. Can be inherited by the parent Configurations</td>
<td>1,2,3</td>
</tr>
<tr>
<td>TargetConfigurationID</td>
<td>Stores the link to Configuration ID to retrieve the connection settings for the target. Can be inherited by the parent Configurations</td>
<td>1,2,3</td>
</tr>
<tr>
<td>PackageGroup</td>
<td>Name of the related Package Group for orchestration. Can also be inherited by the child Pipelines</td>
<td>AW</td>
</tr>
<tr>
<td>Stage</td>
<td>Name of the Stage. This can be used to only execute a stage:<br>Ingest<br>Extract<br>Load<br>Refresh<br>Export. Can also be inherited by the child Pipelines</td>
<td>Ingest</td>
</tr>
<tr>
<td>PostExecuteSQL</td>
<td>TSQL Statement or Stored Procedure and parameters to execute after Pipeline. Use this for data validation and data quality. Can also be inherited by the child Pipelines</td>
<td>usp_Finance_PostExecute</td>
</tr>
<tr>
<td>PreExecuteSQL</td>
<td>TSQL Statement or Stored Procedure and parameters to execute before Pipeline. Use this for any preparation work before pipeline. Can also be inherited by the child Pipelines</td>
<td>usp_Finance_PreExecute</td>
</tr>
<tr>
<td>SourceConnectionSettings</td>
<td>JSON Parameters for source connection such as SFTP Server, database, or API. Can also be inherited by the child Pipelines</td>
<td>{ "Host": "prodatasftp.blob.core.windows.net", "Port": 22, "Username": "prodatasftp.prodata", "keyvault": "https://kv-fabric-dev.vault.azure.net/", "SecretName": "prodata-sftp-password" }</td>
</tr>
<tr>
<td>TargetConnectionSettings</td>
<td>JSON Parameters for target connection such as SFTP Server, database, or API. Can also be inherited by the child Pipelines</td>
<td>{ "Host": "prodatasftp.blob.core.windows.net", "Port": 22, "Username": "prodatasftp.prodata", "keyvault": "https://kv-fabric-dev.vault.azure.net/", "SecretName": "prodata-sftp-password" }</td>
</tr>
<tr>
<td>ContinueOnError</td>
<td>1 = Continue ETL if Error occurs<br>0 = Fail entire ETL Process on error. Default is 0. Can also be inherited by the child Pipelines</td>
<td>1,0,null</td>
</tr>
</table>


### Foreign Keys
<table style="width: 100%; border-collapse: collapse;" border="1">
<tr>
<th style="width: 150px;">Table</th>
<th style="width: 300px;">Foreign Table</th>
<th style="width: 150px;">Foreign Key Column</th>
</tr>
<tr>
<td>config.PipelineGroups</td>
<td>config.Pipelines</td>
<td>PipelineGroupID</td>
</tr>
<tr>
<td>config.PipelineGroups</td>
<td>config.Templates</td>
<td>Template</td>
</tr>
<tr>
<td>config.PipelineGroups</td>
<td>config.Configurations</td>
<td>SourceConfigurationID</td>
</tr>
<tr>
<td>config.PipelineGroups</td>
<td>config.Configurations</td>
<td>TargetConfigurationID</td>
</tr>
</table>

### Related Tables
<table style="width: 100%; border-collapse: collapse;" border="1">
<tr>
<th style="width: 150px;">Table</th>
<th style="width: 300px;">Link</th>
</tr>
<tr>
<td>config.Pipelines</td>
<td><a href="https://github.com/ProdataSQL/DWA/wiki/config.Pipelines" target="_blank">https://github.com/ProdataSQL/DWA/wiki/config.Pipelines</a></td>
</tr>
<tr>
<td>config.Templates</td>
<td></td>
</tr>
<tr>
<td>config.Configurations</td>
<td></td>
</tr>
</table>

### Sample TSQL to add a New Pipeline Group to metadata:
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
    VALUES(2, 'Extract Adventure Works CSV Files', 'Extract CSV Source files into Lakehouse', 'Extract-CSV', '{"header":true}', '{"SchemaName":"aw_stg"}', 1, NULL, 3, 5, 'AW', 'Extract', NULL, NULL, NULL, NULL, 1);
