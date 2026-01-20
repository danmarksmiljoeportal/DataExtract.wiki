# Introduction to DataExport

DataExport is a comprehensive backup management system designed to create, manage, and distribute database backups from Azure-hosted databases.

---

## Purpose

The DataExport system provides:

- **Automated Database Backups** - Schedule recurring backups using Cron expressions
- **Multi-Database Support** - Supports both Azure SQL Server and PostgreSQL databases
- **Secure Storage** - Stores backups in Azure Blob Storage with managed identity authentication
- **Role-Based Access** - Controls access to backups based on user roles
- **Retention Management** - Automatically cleans up old backups based on retention policies

---

## Architecture Overview

The system consists of three main components:

### 1. Web API Service (b1011-api)

| Property       | Value                                                   |
| -------------- | ------------------------------------------------------- |
| **Technology** | .NET 8.0 REST API                                       |
| **Deployment** | Azure Container App                                     |
| **Purpose**    | Manages data sources, export jobs, and triggers backups |

**Responsibilities:**

- CRUD operations for data sources and roles
- Trigger manual backup jobs
- Generate SAS tokens for backup downloads
- Query backup status and history

### 2. Container App Job (b1011-container)

| Property       | Value                               |
| -------------- | ----------------------------------- |
| **Technology** | .NET Console Application            |
| **Deployment** | Azure Container App Job             |
| **Purpose**    | Executes database backup operations |

**Responsibilities:**

- Execute `pg_dump` for PostgreSQL databases
- Execute `bacpac` for SQL Server databases
- Upload backup files to Azure Blob Storage
- Send status updates to Azure Queue Storage

### 3. Azure Function Worker (b1011-worker)

| Property       | Value                      |
| -------------- | -------------------------- |
| **Technology** | Azure Functions (.NET 8.0) |
| **Deployment** | Azure Function App         |
| **Purpose**    | Scheduled background jobs  |

**Functions:**
| Function | Trigger | Purpose |
|----------|---------|---------|
| `BackupSchedulerFunc` | Timer (every 5 minutes) | Checks DataSource schedules and queues backup jobs |
| `BackupTriggerFunc` | Queue | Triggers Azure Container App Job for backup execution |
| `UpdateExportJobStatusFunc` | Queue | Updates export job status and handles retry logic |

---

## Supported Database Types

| Type           | Backup Method | File Format |
| -------------- | ------------- | ----------- |
| **PostgreSQL** | pg_dump       | .dump       |
| **SqlServer**  | SqlPackage    | .bacpac     |

---

## Key Features

### Scheduling

- **Cron Expression**: Time-based scheduling (e.g., `0 2 * * *` for daily at 2 AM)
- **Interval**: Duration-based scheduling (e.g., `06:00:00` for every 6 hours)

### Retry Logic

- **Connection Failures**: Configurable retry with delay
- **Export Errors**: No retry (e.g., schema lock errors)
- **Max Retries**: Configurable per operation

### Retention Management

- Automatic cleanup of old backups
- Configurable retention count per data source
- Runs after each successful backup

---

## Storage Structure

### Azure Table Storage

| Table         | Purpose                             |
| ------------- | ----------------------------------- |
| `DataSources` | Configuration for backup sources    |
| `ExportJobs`  | Backup job execution history        |
| `Roles`       | Role definitions for access control |

### Azure Blob Storage

```
backups/
├── {alias}/
│   ├── {alias}_{version}.dump      (PostgreSQL)
│   └── {alias}_{version}.bacpac    (SQL Server)
```

---

## Azure RBAC Permissions

### Container App Job (Backup)

| Role                           | Purpose                                    |
| ------------------------------ | ------------------------------------------ |
| Storage Blob Data Contributor  | Write backup files to Azure Blob Storage   |
| Storage Queue Data Contributor | Send backup status messages to Queue       |
| Key Vault Secrets Officer      | Access database credentials from Key Vault |

### Web API Service

| Role                            | Purpose                                   |
| ------------------------------- | ----------------------------------------- |
| Storage Blob Data Contributor   | Read/write backup files and metadata      |
| Storage Queue Data Contributor  | Send backup job requests to queues        |
| Storage Table Data Contributor  | Read/write export job metadata and status |
| Key Vault Secrets Officer       | Manage and retrieve connection strings    |
| Container Apps Jobs Contributor | Trigger and manage Container App jobs     |

### Azure Function Worker

| Role                            | Purpose                        |
| ------------------------------- | ------------------------------ |
| Storage Blob Data Contributor   | Delete expired backup files    |
| Storage Queue Data Contributor  | Process backup status messages |
| Storage Table Data Contributor  | Update export job status       |
| Key Vault Secrets Officer       | Retrieve configuration         |
| Container Apps Jobs Contributor | Start and monitor backup jobs  |

---

## Related Documentation

- [Authentication and Authorization](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Authentication-and-Authorization) - How to authenticate with the API
- [Public API Guideline](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Public-API-Guideline) - API endpoints and usage
- [Swagger How-to](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Swagger-%E2%80%90-How-to) - Using Swagger UI
- [PostgreSQL and PostGIS](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Postgresql-and-PostGIS) - PostgreSQL backup specifics
