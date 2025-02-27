<table style="width: 100%; border-collapse: collapse;" border="1">
<tr>
<td><b>Description</b></td>
<td>Stores one row per Pipeline across all stages (Ingest, Extract, Load, Export, Refresh). Use this table to add a new pipeline</td>
</tr>
<tr>
<td><b>Schema</b></td>
<td>config</td>
</tr>
<tr>
<td><b>Object Type</b></td>
<td>Table</td>
</tr>
<tr>
<td><b>Primary Key</b></td>
<td>PipelineID</td>
</tr>
</table>

<b>Table Definition</b>     
<table style="width: 100%; border-collapse: collapse;" border="1">
<tr>
<th style="width: 150px;">Column</th>
<th style="width: 800px;">Description</th>
<th style="width: 100px;">Example</th>
</tr>
<tr>
<td>PipelineID</td>
<td>Primary Key</td>
<td>1,2,3</td>
</tr>
<tr>
<td>Pipeline</td>
<td>Logical Name of the Pipeline</td>
<td>Ingest AW SFTP</td>
</tr>
<tr>
<td>PipelineGroupID</td>
<td>FK to the PipelineGroup that defines parent properties which will be inherited</td>
<td>1,2,3</td>
</tr>
<tr>
<td>PipelineSequence</td>
<td>Sequence number for orchestration. All pipelines with same sequence will be executed in parallel. Loose Standard is:<br>100 Ingest. Copying data into One Lake (Bronze)<br>200 Extract. Copying data into Lakehouse (Silver)<br>300 Transform and Load. Transforming data into DW with TSQL View or SProc Template (Gold)<br>400 Refresh. Refresh Semantic Model<br>500 Export. Export data from data warehouse or lakehouse</td>
<td>100,200,300</td>
</tr>
<tr>
<td>SourceSettings</td>
<td>JSON Parameters for the Source of Pipelines. The content will vary depending on each specific template. Json properties can be inherited from the parent PipelineGroup</td>
<td>{"Drive": "AdventureWorks", "Directory" : "AW/erp", "File" : "*.xlsx"}</td>
</tr>
<tr>
<td>TargetSettings</td>
<td>JSON Parameters for the target of the Pipeline. This could be the name of the target folder if an Ingest or the name of lakehouse table to write to if an extract. Json properties can be inherited from the parent PipelineGroup</td>
<td>{"Directory": "landing/aw"}</td>
</tr>
<tr>
<td>ActivitySettings</td>
<td>Optional Parameter for a transform. This could be de-dupe instructions or an XLST transform if the template is XML. Often left empty</td>
<td>{"Dedupe":true}</td>
</tr>
<tr>
<td>Enabled</td>
<td>1 (Default) if the pipeline is enabled</td>
<td>0 | 1</td>
</tr>
<tr>
<td>PackageGroup</td>
<td>Name of the related Package Group for orchestration. Can also be inherited from parent PipelineGroup</td>
<td>AW</td>
</tr>
<tr>
<td>Stage</td>
<td>Name of the Stage. This can be used to only execute a stage:<br>Ingest<br>Extract<br>Load<br>Refresh<br>Export</td>
<td>Extract</td>
</tr>
<tr>
<td>PostExecuteSQL</td>
<td>TSQL Statement or Stored Procedure and parameters to execute after Pipeline. Use this for data validation and data quality</td>
<td>usp_Finance_PostExecute</td>
</tr>
<tr>
<td>PreExecuteSQL</td>
<td>TSQL Statement or Stored Procedure and parameters to execute before Pipeline. Use this for any preparation work before pipeline.</td>
<td>usp_Finance_PreExecute</td>
</tr>
<tr>
<td>Template</td>
<td>Name of the library Template to execute. Can be inherited from parent PipelineGroup</td>
<td>Extract-CSV</td>
</tr>
<tr>
<td>SourceConnectionSettings</td>
<td>JSON Parameters for source connection such as SFTP Server, database, or API. Can be inherited from parent PipelineGroup</td>
<td>{"Host":"prodatasftp.blob.core.windows.net", "Port":22, "Username":"prodatasftp.prodata","keyvault":"https://kv-fabric-dev.vault.azure.net/", "SecretName":"prodata-sftp-password"}</td>
</tr>
<tr>
<td>ContinueOnError</td>
<td>1 = Continue ETL if Error occurs<br>0 = Fail entire ETL Process on error. Default is 0. Can be inherited from parent PipelineGroup</td>
<td>1,0,null</td>
</tr>
<tr>
<td>Comments</td>
<td>Comments for annotation</td>
<td></td>
</tr>
</table>

<b>Related Tables</b>
Todo: List link to related Tables

<b>Sample TSQL to add a New Pipeline to metadata</b>
