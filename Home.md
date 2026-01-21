# DataExport

DataExport is a backup management system that creates database backups from Azure-hosted SQL Server and PostgreSQL databases and stores them in Azure Storage Account. The system provides a REST API for viewing backup status and downloading backup files.

The REST API has predictable resource-oriented URLs, accepts JSON request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

---

## Key Features

- **Automated Database Backups** - Recurring backups are scheduled automatically
- **Multi-Database Support** - Supports both Azure SQL Server and PostgreSQL databases
- **Secure Storage** - Backups stored in Azure Blob Storage with secure access
- **Role-Based Access** - Access to backups is controlled based on user roles
- **Retention Management** - Old backups are automatically cleaned up

---

## Endpoints

| Environment | Type    | Endpoint                                             |
| ----------- | ------- | ---------------------------------------------------- |
| UDV         | REST    | https://dataexport.udv.miljoeportal.dk/api/          |
| UDV         | Swagger | https://dataexport.udv.miljoeportal.dk/api/swagger/  |
| TEST        | REST    | https://dataexport.test.miljoeportal.dk/api/         |
| TEST        | Swagger | https://dataexport.test.miljoeportal.dk/api/swagger/ |
| PROD        | REST    | https://dataexport.miljoeportal.dk/api/              |
| PROD        | Swagger | https://dataexport.miljoeportal.dk/api/swagger/      |

---

## Supported Database Types

| Type           | Backup Format | Description                   |
| -------------- | ------------- | ----------------------------- |
| **PostgreSQL** | .dump         | Azure Database for PostgreSQL |
| **SqlServer**  | .bacpac       | Azure SQL Server              |

---

## Backup File Structure

Backup files are stored with the following naming convention:

```
{alias}_{version}.dump      (PostgreSQL)
{alias}_{version}.bacpac    (SQL Server)
```

Where:
- `{alias}` is the unique identifier for the data source (e.g., `natur`, `jord`)
- `{version}` is the backup version in format `YYYYMMDD_HHMM` (UTC)

**Example:** `natur_20251210_0200.dump`

---

## Quick Links

- [Authentication and Authorization](Authentication-and-Authorization) - How to authenticate with the API
- [Public API Guideline](Public-API-Guideline) - API endpoints and usage
- [Swagger How-to](Swagger-‐-How-to) - Using Swagger UI for testing
- [PostgreSQL and PostGIS](Postgresql-and-PostGIS) - PostgreSQL backup specifics