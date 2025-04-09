<table style="width: 100%; border-collapse: collapse;" border="1">
<tr><td style="width: 200px;"><b>Description</b></td><td>Stores reusable pipeline templates that define standard logic for various ETL patterns such as ingesting from APIs, copying from SFTP, or loading into a lakehouse. Templates act as a blueprint for pipeline groups and pipelines</td></tr>
<tr><td style="width: 200px;"><b>Schema</b></td><td>config</td></tr>
<tr><td style="width: 200px;"><b>Object Type</b></td><td>Table</td></tr>
<tr><td style="width: 200px;"><b>Primary Key</b></td><td>Template</td></tr>
</table>

---

## Table Definition

<table style="width: 100%; border-collapse: collapse;" border="1">
<tr>
<th style="width: 200px;">Column</th>
<th>Description</th>
<th style="width: 200px;">Example</th>
</tr>
<tr><td>Template</td><td>Primary Key</td><td>'Copy-Blob', 'Extract-CSV', 'Ingest-SFTP'</td></tr>
<tr><td>TemplateDescription</td><td>Logical description of the actions performed by template</td><td>Copy files from SFTP</td></tr>
<tr><td>SourceSettings</td><td>JSON Parameters for the Source of Pipelines. The content will vary depending on each specific template. Json properties can be inherited from the parent PipelineGroup</td><td>{"Drive": "AdventureWorks", "Directory" : "AW/erp", "File" : "*.xlsx"}</td></tr>
<tr><td>TargetSettings</td><td>JSON Parameters for the target of the Pipeline Logical Name of the Pipeline. This could be the name of the target folder if an Ingest or the name of lakehouse table to write to if an extract. Json properties can be inherited from the parent PipelineGroup</td><td>{"Directory": "landing/aw"}</td></tr>
<tr><td>ArtefactType</td><td>Specifies the implementation type of the template</td><td>Notebook or DataPipeline</td></tr>
</table>

---

## Sample T-SQL to Add a New Template

```sql
INSERT INTO config.Templates
      ([Template]
      ,[TemplateDescription]
      ,[SourceSettings]
      ,[TargetSettings]
      ,[ArtefactType])
VALUES('Ingest-SFTP', 'Copy files from SFTP', NULL, NULL, 'Notebook');