# Public API Guideline

This guide presents an introduction to how systems integrate with the DataExport REST API for managing database backups.

[[_TOC_]]

---

## Overview

The DataExport API provides endpoints for:

- **Backup Management** - View, download, and trigger backups
- **Data Source Management** - Configure backup sources (Admin only)
- **Role Management** - Manage access roles (Admin only)

---

## Public Endpoints (No Authentication Required)

### GET /backups

Returns metadata for all configured backup jobs.

**Response Example:**

```json
[
  {
    "alias": "natur",
    "lastRun": "2025-12-10T02:00:00Z",
    "lastSuccessfulRun": "2025-12-10T02:00:00Z",
    "latestSuccessfulVersion": "20251210_0200",
    "latestFileSize": 2097152,
    "lastStatus": "Succeeded"
  }
]
```

**Fields:**

| Field                     | Description                                         |
| ------------------------- | --------------------------------------------------- |
| `alias`                   | Unique identifier for the backup source             |
| `lastRun`                 | Timestamp of the most recent job                    |
| `lastSuccessfulRun`       | Timestamp of the most recent successful backup      |
| `latestSuccessfulVersion` | Version tag of the most recent successful backup    |
| `latestFileSize`          | Size in bytes of the most recent successful backup  |
| `lastStatus`              | Status: `Succeeded`, `Failed`, `Running`, `Pending` |

---

### GET /backups/{alias}/versions

Returns all available backup versions for a specific alias.

**Request:**

```
GET /backups/natur/versions
```

**Response:**

```json
["20251210_0200", "20251209_2000", "20251209_1400", "20251209_0800"]
```

**Version Format:** `YYYYMMDD_HHMM` (UTC)

---

## Authenticated Endpoints

### GET /backups/{alias}/latest/download

Downloads the most recent successful backup for a given alias.

**Authorization:** Required (User with read access to the alias)

**Response:**

```json
{
  "downloadUrl": "https://storage.blob.core.windows.net/backups/natur/natur_20251210_0200.dump?sv=...",
  "expiresAt": "2025-12-10T03:00:00Z"
}
```

---

### GET /backups/{alias}/versions/{version}/download

Downloads a specific backup version.

**Authorization:** Required (User with read access to the alias)

**Request:**

```
GET /backups/natur/versions/20251210_0200/download
```

---

### GET /backups/{alias}/latest-status

Returns the current status of the most recent backup execution.

**Authorization:** Required

**Response (Success):**

```json
{
  "alias": "natur",
  "status": "Succeeded",
  "lastExecute": "2025-12-10T02:00:00Z",
  "nextExecute": "2025-12-10T08:00:00Z"
}
```

**Response (Failed):**

```json
{
  "alias": "natur",
  "status": "Failed",
  "lastExecute": "2025-12-10T02:00:00Z",
  "nextExecute": "2025-12-10T08:00:00Z",
  "error": "Connection timeout after 30 seconds"
}
```

---

## Admin Endpoints (Requires Administrator Role)

### POST /backups/{alias}/trigger

Manually triggers a backup job for the specified alias.

**Authorization:** Required (Administrator)

**Response (Success):**

```json
{
  "jobId": "dfea2f06-95c2-4abc-8b08-fff2b0b3f567",
  "status": "Running",
  "version": "20251210_1045",
  "startTime": "2025-12-10T10:45:00Z",
  "message": "Backup job triggered successfully"
}
```

**Response (Job Already Running):**

```json
{
  "error": "A backup job for alias 'natur' is already running",
  "existingJobId": "abc123-def456-789",
  "existingVersion": "20251210_1030"
}
```

---

## Data Source Management (Admin Only)

### GET /sources

Retrieves all data sources.

### POST /sources

Creates a new data source.

**Request Body:**

```json
{
  "name": "SQL Server with Managed Identity",
  "alias": "natur",
  "type": "SqlServer",
  "connectionSecret": "Server=tcp:server.database.windows.net,1433;...",
  "schedule": "0 */6 * * *",
  "scheduleType": "Cron",
  "retentionCount": 7,
  "roleId": "070e9e9f-d686-4b1f-af33-5bbb371e519a"
}
```

**Field Descriptions:**

| Field              | Description                           | Example                                           |
| ------------------ | ------------------------------------- | ------------------------------------------------- |
| `name`             | Descriptive name                      | `"SQL Server with Managed Identity"`              |
| `alias`            | Unique identifier (used in API paths) | `"natur"`                                         |
| `type`             | Database type                         | `"SqlServer"` or `"PostgreSql"`                   |
| `connectionSecret` | Connection string                     | See connection string formats below               |
| `schedule`         | Backup schedule                       | `"0 */6 * * *"` (Cron) or `"06:00:00"` (Interval) |
| `scheduleType`     | Schedule type                         | `"Cron"` or `"Interval"`                          |
| `retentionCount`   | Number of backups to keep             | `7`                                               |
| `roleId`           | Associated role ID                    | GUID from role creation                           |

### PUT /sources/{id}

Updates an existing data source.

### DELETE /sources/{id}

Soft deletes a data source.

---

## Role Management (Admin Only)

### GET /roles

Retrieves all roles.

### POST /roles

Creates a new role.

**Request Body:**

```json
{
  "name": "miljoe_dataexport_natur_laes",
  "description": "Role for database backup natur"
}
```

### PUT /roles/{id}

Updates an existing role.

### DELETE /roles/{id}

Soft deletes a role.

---

## Connection String Formats

### SQL Server (Managed Identity)

```
Server=tcp:{server}.database.windows.net,1433;Initial Catalog={database};Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;Authentication="Active Directory Default";
```

### PostgreSQL

```
Server={server};Database={database};Port=5432;User Id={username};Password={password};Ssl Mode=Require;Trust Server Certificate=true
```

---

## Schedule Configuration

### Cron Expression Format

```
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of month (1 - 31)
│ │ │ ┌───────────── month (1 - 12)
│ │ │ │ ┌───────────── day of week (0 - 6)
│ │ │ │ │
* * * * *
```

**Examples:**

| Expression    | Description                  |
| ------------- | ---------------------------- |
| `0 2 * * *`   | Daily at 2 AM                |
| `0 */6 * * *` | Every 6 hours                |
| `0 0 * * 0`   | Weekly on Sunday at midnight |

### Interval Format

Format: `HH:mm:ss`

**Examples:**

| Expression | Description      |
| ---------- | ---------------- |
| `06:00:00` | Every 6 hours    |
| `01:00:00` | Every 1 hour     |
| `00:30:00` | Every 30 minutes |

---

## Export Job Status Values

| Status      | Description                       |
| ----------- | --------------------------------- |
| `Pending`   | Job is queued but not yet started |
| `Running`   | Job is currently executing        |
| `Succeeded` | Job completed successfully        |
| `Failed`    | Job failed (check error message)  |

---

## Error Responses

All error responses follow this format:

```json
{
  "message": "Error description",
  "errorCode": 400
}
```

---

## Related Documentation

- [Authentication and Authorization](Authentication-and-Authorization) - How to authenticate
- [Swagger How-to](Swagger-‐-How-to) - Using Swagger UI
- [Introduction to DataExport](Introduction-to-DataExport) - System architecture
