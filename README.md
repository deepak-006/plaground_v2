# ITSM Data Migration — API Execution Order

> **Purpose:** Reverse-engineering reference. APIs are listed in the order they execute during a full migration run. The response of each API feeds into subsequent requests as noted.

---

## Phase 1 — Table Mapping

---

### Step 1 — `POST /api/v2/connector/table-mapping`

**Purpose:** Initiates the full table-mapping workflow. Fetches source data from ITSM (ServiceNow), uploads source Excel to S3, matches source tables to Salesforce target tables using predefined templates (and optionally AI), saves result to DB and S3.

**Request Body:**
```json
{
  "project_id": 671,
  "itsm_source": "servicenow",
  "servicenow_file": "<s3_key_for_source_excel>",
  "salesforce_file": "<s3_key_for_target_excel>",
  "descriptions_file": "<optional_s3_key_source_desc>",
  "descriptions_file2": "<optional_s3_key_target_desc>",
  "workitems": [ { "output_table_name": "Incident" } ],
  "limit": -1,
  "mapping_strategy": 0
}
```

**Response:**
```json
{
  "message": "...",
  "output_files": { "table_mapping": "671/table_mapping.json" },
  "mapping_results": {
    "table_mapping": { "Incident": { "target_sheet": "Incidents" } }
  }
}
```

**Data produced → used in Step 2:**
- `mapping_results.table_mapping` (table pairs like `Incident → Incidents`)

---

## Phase 2 — Field Mapping (Async)

---

### Step 2 — `POST /api/v2/connector/trigger_field_mapping_task`

**Purpose:** Queues a background field-mapping job (locally runs in-process thread; in production sends to SQS). Returns a `job_id` for polling.

**Request Body:**
```json
{
  "project_id": 671,
  "itsm_source": "servicenow",
  "mapping_strategy": 0,
  "confidence_threshold": 70,
  "table_mapping_overrides": {},
  "workitems": [ { "output_table_name": "Incident" } ]
}
```

**Response:**
```json
{
  "statusCode": 200,
  "job_id": "5e3fb4ce-73ed-4344-b538-4b9580372dba"
}
```

**Data produced → used in Step 3:**
- `job_id`

---

### Step 3 — `GET /api/v2/connector/fetch_field_mapping_job_data/{job_id}` *(poll until complete)*

**Purpose:** Polls the background field-mapping job. Returns `"inprogress"` until done, then returns the full mapping result.

**Path param:** `job_id` from Step 2.

**Response (while running):**
```json
{ "message": "inprogress", "output_files": {}, "mapping_results": {} }
```

**Response (complete):**
```json
{
  "message": "completed",
  "output_files": {
    "mapping_report": "671/outputs/mapping_report.xlsx",
    "mapped_data": "671/outputs/mapped_data.xlsx",
    "json_result": "671/outputs/mapping_output.json"
  },
  "mapping_results": {
    "table_mapping": { "Incident": { "target_sheet": "Incidents" } },
    "field_mapping": {
      "Incident": {
        "mappings": [
          { "source": "priority", "target": "Priority", "status": "approved" }
        ],
        "summary": { "mapped_count": 29 }
      }
    },
    "metadata": { "itsm_source": "servicenow", "timestamp": "..." }
  },
  "mapping_statistics": { "total_mapped_columns": 29 }
}
```

**Data produced → used in Steps 4–5:**
- Full `mapping_results` (field_mapping, table_mapping)
- S3 keys for `mapping_report.xlsx`, `mapped_data.xlsx`

---

## Phase 3 — Fetch & Display Results

---

### Step 4 — `GET /api/v1/project-details/{project_id}`

**Purpose:** Loads project config and metadata from DB.

**Path param:** `project_id`

**Response:**
```json
[{
  "project_id": 671,
  "project_name": "...",
  "project_config": {},
  "project_metadata": {},
  "mapping_strategy": 0,
  "source_itsm_id": "servicenow"
}]
```

---

### Step 5 — `GET /api/v1/predefinedtemplates/fetch-list`

**Purpose:** Retrieves all predefined field-mapping templates for display/reference in UI.

**Response:**
```json
[
  { "id": 1, "source_itsm": "servicenow", "sf_table": "Incidents" }
]
```

---

### Step 6 — `GET /api/v2/connector/fetch_field_mapping_data/{project_id}`

**Purpose:** Fetches the persisted field mapping JSON for the project from the `mappings_v2` DB table (saved at end of Phase 2).

**Path param:** `project_id`

**Response:** Same schema as Step 3 completed response.

**Data produced → used in Steps 7–9:**
- `mapping_results`, `output_files`, `mapping_statistics`

---

### Step 7 — `GET /api/v1/mappings/fetch/{project_id}`

**Purpose:** Fetches raw mapping record (including `mapping_json`, `mapping_json_u`, file names) from `mappings_v2`.

**Response:**
```json
{
  "mapping_id": 1,
  "project_id": 671,
  "mapping_json": {},
  "mapping_json_u": {},
  "sourcefile_name": "source.xlsx",
  "targetfile_name": "Target_Data.xlsx"
}
```

---

### Step 8 — `GET /api/v1/transformation_steps?project_id=671`

**Purpose:** Gets ordered transformation steps configured for this project.

**Query param:** `project_id=671`

**Response:**
```json
[
  { "id": 1, "project_id": 671, "step_order": 1, "step_name": "..." }
]
```

---

### Step 9 — `GET /api/v1/project/{project_id}/mapping-data`

**Purpose:** Returns table-mapping data enriched with workitem details fetched from S3 (`{project_id}/config/workitems.json`).

**Path param:** `project_id`

**Response:**
```json
{
  "table_mapping": {
    "Incident": {
      "target_sheet": "Incidents",
      "workitem": { "output_table_name": "Incident" }
    }
  }
}
```

---

## Phase 4 — Attachments Export (Background)

---

### Step 10 — `POST /api/v2/attachments/import_export`

**Purpose:** Triggers a background job to fetch attachments from the source ITSM (ServiceNow) for all mapped tables and zip-upload them to S3.

**Request Body:**
```json
{
  "project_id": 671,
  "source_file": "671/source_Gaurav.sharma@nexturn.com-source_20260522_170331.xlsx",
  "itsm_source": "servicenow"
}
```

**S3 output:** `671/attachments/Incidents.zip`

**Response:**
```json
{ "message": "Attachment processing triggered", "job_id": "..." }
```

---

## Phase 5 — Salesforce Lookup Mapping

---

### Step 11 — `GET /api/v1/salesforce/check_salesforce_profile_exists?project_id=671&profile_name=User,Group`

**Purpose:** Verifies that Salesforce profiles (e.g., User, Group) exist before proceeding with lookup resolution.

**Query params:** `project_id`, `profile_name` (comma-separated)

**Response:**
```json
{ "all_exist": true, "profiles": { "User": true, "Group": false } }
```

---

### Step 12 — `POST /api/v1/salesforce/salesforce_object_mapping_data` *(called × N for each lookup object)*

**Purpose:** For each Salesforce lookup object (e.g., User, Group), fetches Salesforce records and maps IDs against the local mapped CSV. Resolves foreign-key columns like `ReportedById → Salesforce User ID`.

**Request Body:**
```json
{
  "project_id": 671,
  "sf_object_tobe_fetched": "User",
  "source_object": "Incident",
  "target_object": "Incidents",
  "mapping_output_filename": "mapping_output.zip"
}
```

**Response:** Updated CSV rows with resolved SF IDs.

**Data produced → used in Step 13:**
- Merged/updated mapped data with Salesforce lookup IDs

---

### Step 13 — `POST /api/v1/salesforce/salesforce_object_mapping_data_update`

**Purpose:** Saves the updated lookup-resolved mapping data back to S3/DB.

**Request Body:** Same structure as Step 12 result.

---

### Step 14 — `GET /api/v1/salesforce/check_salesforce_profile_exists?project_id=671&profile_name=User,Group` *(re-check after update)*

**Purpose:** Re-verifies profile existence after the lookup mapping update.

---

## Phase 6 — Data Transformation

---

### Step 15 — `GET /api/v1/get_itsm_connection_by_org`

**Purpose:** Fetches ITSM source connection config for the org (used to validate/configure transformation context).

**Header:** `org: nexturn`

**Response:**
```json
{ "itsm_id": "servicenow", "url": "...", "username": "..." }
```

---

### Step 16 — `GET /api/v1/transformation_rules/itsm/{source_itsm}`

**Purpose:** Fetches all SQL transformation rules for the source ITSM. Rules are SQL UPDATE statements that normalize picklist values, null out unmappable fields, etc.

**Path param:** `source_itsm = servicenow`

**Response:**
```json
[
  {
    "id": 60,
    "rule_name": "Incident Impact, Priority, Status, Urgency",
    "source_itsm": "servicenow",
    "target_object": "Incidents",
    "transformation_logic": "UPDATE \"Incidents\" SET \"Urgency\" = CASE ..."
  }
]
```

**Data produced → used in Step 17:**
- List of transformation rules (SQL queries) grouped by `target_object`

---

### Step 17 — `POST /api/v1/get_transformed_zip/{project_id}`

**Purpose:** Applies the transformation SQL rules to the mapped CSVs from `mapping_output.zip`. Produces transformed CSVs and saves them as `{project_id}/transformed_{timestamp}.zip` in S3.

**Path param:** `project_id`

**Request Body:** Array of rule objects from Step 16 + allowed table list appended at end:
```json
[
  { "target_object": "Incidents", "transformation_logic": "UPDATE ...", "rule_name": "...", "source_itsm": "servicenow" },
  ["Incident-Incidents"]
]
```

**Response:**
```json
{
  "zip_key": "671/transformed_20260522_170448.zip",
  "files": ["Incidents.csv"]
}
```

**Data produced → used in Step 18:**
- S3 key of transformed ZIP

---

### Step 18 — `GET /api/v1/get_transformed_zip_files/{project_id}`

**Purpose:** Lists all CSV files inside the latest transformed ZIP with presigned S3 download URLs (valid 1 hour).

**Path param:** `project_id`

**Response:**
```json
[
  {
    "file_name": "Incidents",
    "download_url": "https://s3.amazonaws.com/671/transformed_.../Incidents.csv?...",
    "file_size": 4684
  }
]
```

---

### Step 19 — `GET /api/v1/get_user_mapped_objects?source_name=servicenow`

**Purpose:** Returns the list of Salesforce objects that have predefined templates for the given ITSM source. Used to build the migration execution UI table.

**Query param:** `source_name=servicenow`

**Response:**
```json
["Incidents", "Problems", "Knowledge", "Contact", "User"]
```

---

## Phase 7 — Salesforce Bulk API Upload

---

### Step 20 — `GET /api/v1/salesforce/migration_execution_completed_task/{project_id}`

**Purpose:** Checks which tables have already been migrated (to allow resume). Returns empty on first run.

**Path param:** `project_id`

**Response:**
```json
[]
```

---

### Step 21 — `POST /api/v1/salesforce/trigger_salesforce_job?tableName=Incidents&project_id=671`

**Purpose:** Creates a Salesforce Bulk API v2 ingest job for the given table. Returns `salesforceToken` and `salesforceJobId` needed to upload data.

**Query params:** `tableName=Incidents`, `project_id=671`

**Response:**
```json
{
  "salesforceToken": "00DWs00000BpmIn!...",
  "salesforceJobId": "750Ws00000bLjckIAC",
  "tableName": "Incident"
}
```

**Data produced → used in Steps 22–24:**
- `salesforceToken`
- `salesforceJobId`

---

### Step 22 — `POST /api/v1/salesforce/process_sf_csv_data?salesforceToken=...&salesforceJobId=...&rowId=1&tableName=Incidents&project_id=671`

**Purpose:** Uploads the transformed CSV to the open Salesforce Bulk API job. If no file is passed, auto-fetches from the latest transformed ZIP in S3. Closes the job after upload (`UploadComplete`).

**Query params:** All from Step 21 response + `rowId=1`

**Response:**
```json
{
  "uploadResult": "...",
  "finishResult": { "state": "UploadComplete", "id": "750Ws00000bLjckIAC" }
}
```

---

### Step 23 — `POST /api/v1/salesforce/checkSalesfroceJobStatus?salesforceToken=...&salesforceJobId=...&org=nexturn&rowId=1` *(polled)*

**Purpose:** Polls the Salesforce job state until it moves from `UploadComplete` → `JobComplete` or `Failed`.

**Query params:** `salesforceToken`, `salesforceJobId` (from Step 21), `org`, `rowId`

**Response:**
```json
{
  "data": {
    "id": "750Ws00000bLjckIAC",
    "state": "JobComplete",
    "numberRecordsProcessed": 59,
    "numberRecordsFailed": 59
  },
  "rowId": "1"
}
```

**Data produced → used in Step 24:**
- Job completion state and record counts

---

### Step 24 — `POST /api/v1/salesforce/check_failed_results?salesforceToken=...&salesforceJobId=...&rowId=1&org=nexturn`

**Purpose:** Downloads the failed-records CSV from Salesforce Bulk API for the completed job. Returns CSV text with `sf__Error` details per failed row.

**Query params:** `salesforceToken`, `salesforceJobId` (from Step 21), `rowId`, `org`

**Response:** CSV text with columns `sf__Id`, `sf__Error`, and all data fields.

---

### Step 25 — `PUT /api/v1/salesforce/migration_execution_completed_task/{project_id}`

**Purpose:** Atomically appends the completed task record (table name, job ID, row count, errors) to the migration execution log in DB.

**Path param:** `project_id`

**Request Body:**
```json
{
  "task_data": {
    "tableName": "Incidents",
    "salesforceJobId": "750Ws00000bLjckIAC",
    "rowId": 1,
    "status": "JobComplete",
    "recordsProcessed": 59,
    "recordsFailed": 59
  }
}
```

**Response:**
```json
{ "id": 1, "project_id": 671, "row_id": 1, "task_data": {} }
```

---

### Step 26 — `GET /api/v1/salesforce/migration_execution_completed_task/{project_id}`

**Purpose:** Re-fetches the updated task list to refresh migration execution status in the UI.

**Path param:** `project_id`

**Response:**
```json
[
  { "row_id": 1, "task_data": { "tableName": "Incidents", "status": "JobComplete" } }
]
```

---

## Data Dependency Chain

```
POST /api/v2/connector/table-mapping
  └─► table pairs (Incident → Incidents)
        └─► POST /api/v2/connector/trigger_field_mapping_task  →  job_id
              └─► GET /api/v2/connector/fetch_field_mapping_job_data/{job_id}  (poll)
                    └─► field mapping JSON (S3 keys + DB record)
                          ├─► GET /api/v1/project-details/{project_id}
                          ├─► GET /api/v1/predefinedtemplates/fetch-list
                          ├─► GET /api/v2/connector/fetch_field_mapping_data/{project_id}
                          ├─► GET /api/v1/mappings/fetch/{project_id}
                          ├─► GET /api/v1/transformation_steps?project_id=...
                          ├─► GET /api/v1/project/{project_id}/mapping-data
                          ├─► POST /api/v2/attachments/import_export  (background)
                          └─► GET /api/v1/salesforce/check_salesforce_profile_exists
                                └─► POST /api/v1/salesforce/salesforce_object_mapping_data  ×N
                                      └─► POST /api/v1/salesforce/salesforce_object_mapping_data_update
                                            └─► GET /api/v1/get_itsm_connection_by_org
                                                  └─► GET /api/v1/transformation_rules/itsm/{source_itsm}
                                                        └─► POST /api/v1/get_transformed_zip/{project_id}
                                                              └─► GET /api/v1/get_transformed_zip_files/{project_id}
                                                                    └─► GET /api/v1/get_user_mapped_objects
                                                                          └─► GET /api/v1/salesforce/migration_execution_completed_task/{project_id}
                                                                                └─► POST /api/v1/salesforce/trigger_salesforce_job  →  salesforceToken + salesforceJobId
                                                                                      └─► POST /api/v1/salesforce/process_sf_csv_data
                                                                                            └─► POST /api/v1/salesforce/checkSalesfroceJobStatus  (poll)
                                                                                                  └─► POST /api/v1/salesforce/check_failed_results
                                                                                                        └─► PUT /api/v1/salesforce/migration_execution_completed_task/{project_id}
                                                                                                              └─► GET /api/v1/salesforce/migration_execution_completed_task/{project_id}
```

---

## Key Cross-API Data Dependencies

| Produced by | Key Field | Consumed by |
|---|---|---|
| `POST trigger_field_mapping_task` | `job_id` | `GET fetch_field_mapping_job_data/{job_id}` |
| `GET fetch_field_mapping_job_data` | `output_files.mapped_data` (S3 key) | `POST salesforce_object_mapping_data` (`mapping_output_filename`) |
| `POST trigger_salesforce_job` | `salesforceToken` | `POST process_sf_csv_data`, `checkSalesfroceJobStatus`, `check_failed_results` |
| `POST trigger_salesforce_job` | `salesforceJobId` | `POST process_sf_csv_data`, `checkSalesfroceJobStatus`, `check_failed_results` |
| `POST get_transformed_zip` | transformed ZIP in S3 | `POST process_sf_csv_data` (auto-fetches if no file sent) |
| `POST check_failed_results` | failure CSV details | `PUT migration_execution_completed_task` (stored as `task_data`) |
| `POST salesforce_object_mapping_data` | resolved SF IDs in CSV | `POST salesforce_object_mapping_data_update` |
