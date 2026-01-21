# Public API Guideline

This guide presents an introduction to how systems integrate with the DataExport REST API for managing database backups.

---

## Overview

The DataExport API provides endpoints for:

- **Backup Viewing** - View backup metadata and versions
- **Backup Download** - Download backup files for your assigned system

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

## Related Documentation

- [Authentication and Authorization](Authentication-and-Authorization) - How to authenticate
- [Swagger How-to](Swagger-‐-How-to) - Using Swagger UI
- [PostgreSQL and PostGIS](Postgresql-and-PostGIS) - PostgreSQL backup specifics
