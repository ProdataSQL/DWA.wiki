| Field         | Details                                                                                                                                                                  |
|---------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Description   | Log table that captures detailed execution metadata for each pipeline run within the framework and populated by stored procedure during pipeline execution. It provides essential tracking information such as start and end times, pipeline names, execution status, sequence, error details, and monitoring URLs. It is used to monitor, audit, and troubleshoot data pipeline executions efficiently.    |
| Schema        | audit                                                                                                                                                                   |
| Object&nbsp;Type | Table                                                                                                                                                                |
| Primary&nbsp;Key | LineageKey                                                                                                                                                      |

---

## Table Definition

| Column            | Description                                                                 | Example                                                                 |
|-------------------|-----------------------------------------------------------------------------|-------------------------------------------------------------------------|
| LineageKey        | Unique identifier for the specific execution instance.                      | `5A62ACB9-318F-4670-936E-005EDD0CFB32`                                  |
| RunID             | Unique ID for each pipeline run coming from Data Pipeline.                                            | `C457B538-31FC-43E3-AFB6-5521B6CC866E`                                  |
| PipelineID        | Identifier linking to the pipeline definition.                              | `8`                                                                     |
| PackageGroup      | Logical grouping of pipelines.                                              | `AW`                                                                    |
| PipelineName      | Name of the pipeline instance.                                              | `Pipeline-Worker`                                                       |
| Status            | Current execution status (e.g., Started, Completed, Failed).                | `Started`                                                               |
| StartDate         | Execution start date.                                                       | `2025-04-18`                                                            |
| StartDateTime     | Execution start timestamp.                                                  | `2025-04-18 09:35:06.213333`                                           |
| EndDateTime       | Execution end timestamp (if available).                                     | `NULL`                                                                  |
| Template          | Template used for execution, if applicable.                                 | `Load`                                                                  |
| StartedBy         | User or process that initiated the run.                                     | `NULL`                                                                  |
| PipelineSequence  | Sequence number for execution ordering.                                     | `320`                                                                   |
| ErrorCode         | Code indicating failure reason (if any).                                    | `NULL`                                                                  |
| ErrorMessage      | Message detailing the failure (if any).                                     | `NULL`                                                                  |
| Stage             | Execution stage (e.g., Load, Extract).                                      | `Load`                                                                  |
| Pipeline          | Internal pipeline identifier.                                               | `F19BEF17-CBF6-47E9-A292-3CE5D5D59FF4`                                  |
| ParentRunID       | ID of the parent run (if executed as part of a parent pipeline).            | `NULL`                                                                  |
| ParentGroupID     | Group ID of the parent pipeline (if applicable).                            | `NULL`                                                                  |
| WorkspaceID       | Workspace where the pipeline resides.                                       | `5941A6C0-8C98-4D79-B065-A3789E9E0960`                                  |
| MonitoringUrl     | URL for monitoring the pipeline execution in Power BI or related tools.     | `https://app.powerbi.com/.../pipeline-worker/...`                      |
| RowsRead          | Number of rows read during the run (if available).                          | `NULL`                                                                  |
| CopyDuration      | Duration of data copy operation.                                            | `NULL`                                                                  |
| DataRead          | Volume of data read.                                                        | `NULL`                                                                  |
| DataWritten       | Volume of data written.                                                     | `NULL`                                                                  |
| ExtendedLog       | Additional diagnostic or verbose logging.                                   | `NULL`                                                                  |
| DebugOutput       | Debug-level information captured during execution.                          | `NULL`                                                                  |

---

## Foreign Keys

| Foreign Table       | Foreign Key Column     |
|---------------------|------------------------|
| [config.Pipelines](https://github.com/ProdataSQL/DWA/wiki/config.Pipelines)     | PipelineID        |
| [config.PackageGroups](https://github.com/ProdataSQL/DWA/wiki/config.PackageGroups)                             | PackageGroup           |



---


## Sample T-SQL to Add a New Log Entry 

```sql
EXEC [audit].[usp_PipelineStart]  37, 'XXXXXXXX-D9F9-4204-AC47-XXXXXXXXXX', 'XXXXXXXXX-90FB-XXXX-A3CB-XXXXXXXXXXX', 'XXXXXXXX-90FB-XXXX-A3CB-XXXXXXXXXXX';

SELECT * FROM audit.PipelineLog
