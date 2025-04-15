| Field            | Details                                                                                                                                                                                                                                                            |
|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description      | Stores reusable pipeline templates that define standard logic for various ETL patterns such as ingesting from APIs, copying from SFTP, or loading into a lakehouse. Templates act as a blueprint for pipeline groups and pipelines.                           |
| Schema           | config                                                                                                                                                                                                                                                             |
| Object&nbsp;Type | Table                                                                                                                                                                                                                                                              |
| Primary&nbsp;Key | Template                                                                                                                                                                                                                                                           |


---

## Table Definition

| Column             | Description                                                                                                                                                                                                                                                        | Example                                                                                           |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Template           | Primary Key                                                                                                                                                                                                                                                         | 'Copy-Blob', 'Extract-CSV', 'Ingest-SFTP'                                                          |
| TemplateDescription| Logical description of the actions performed by template                                                                                                                                                                                                          | Copy files from SFTP                                                                                |
| SourceSettings     | JSON Parameters for the Source of Pipelines. The content will vary depending on each specific template. Json properties can be inherited from the parent PipelineGroup.                                                                                              | `{"Drive": "AdventureWorks", "Directory": "AW/erp", "File": "*.xlsx"}`                            |
| TargetSettings     | JSON Parameters for the target of the Pipeline Logical Name of the Pipeline. This could be the name of the target folder if an Ingest or the name of lakehouse table to write to if an extract. Json properties can be inherited from the parent PipelineGroup.               | `{"Directory": "landing/aw"}`                                                                     |
| ArtefactType       | Specifies the implementation type of the template                                                                                                                                                                                                                   | Notebook or DataPipeline                                                                           |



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