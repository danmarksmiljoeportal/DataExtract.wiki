# Swagger - How to

A streamlined guide for creating and configuring a new DataSource.

---

## Prerequisites

Before creating a DataSource need to contact the Operations Team to:

- For SQL Server: Assign Managed Identity Permissions in SQL Server

- For SQL Server and PostgreSQL: Check firewall has restrictions?

  

---

  

#  Guide Line

  
  

  

## Quick Reference

  

  

### Checklist


- [ ] Login to Swagger with admin account

  

- [ ] Create Role and save RoleId

  

- [ ] Prepare connection string
- PostgreSQL:
```
Server=tcp:{server}.database.windows.net,1433;Initial Catalog={database};Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;Authentication="Active Directory Default";
```
- PostgreSQL:
```
Server={server};Database={database};Port=5432;User Id={username};Password={password};Ssl Mode=Require;Trust Server Certificate=true
```

- [ ] Create DataSource


  
  
  

## Create DataSource

  

  

### Access Swagger UI

  

  

Login with admin account:

  

  

| Environment | Swagger URL |
|-------------|-------------|
| PROD | https://dataexport.miljoeportal.dk/api/swagger/index.html |

  

  

### Create Role (Required First - Admin Only)

  

**Endpoint:** `POST /roles`

  

**Request Body:**

```json
{
  "name": "miljoe_dataexport_natur_laes",
  "description": "Role for database backup natur"
}
```

  

  

**Response:**


```json
{
  "id": "070e9e9f-d686-4b1f-af33-5bbb371e519a"
}

```

  

  

> **Important:** Save the `RoleId` from the response. You'll need it in the next step.

  

  

### Create DataSource (Admin Only)

  

  

**Endpoint:** `POST /sources`

  

  

**Request Body:**

  

  

```json

{
  "name": "SQL Server with Managed Identity",
  "alias": "natur",
  "type": "SqlServer",
  "connectionSecret": "Server=tcp:b0910-udv-main-sqs.database.windows.net,1433;Initial Catalog=b0910-udv-main-sqd;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;Authentication=\"Active Directory Default\";",
  "schedule": "0 */6 * * *",
  "scheduleType": "Cron",
  "retentionCount": 7,
  "roleId": "070e9e9f-d686-4b1f-af33-5bbb371e519a"
}

```

  

**Field Descriptions:**

  

  

| Field | Description | Example |
|-------|-------------|---------|
| `name` | Descriptive name for DataSource | `"SQL Server with Managed Identity"` |
| `alias` | **Unique identifier**, must be meaningful | `"natur"` |
| `type` | Database type (case-sensitive) | `"SqlServer"` or `"PostgreSql"` |
| `connectionSecret` | Connection string with Managed Identity | See format below |
| `schedule` | Backup schedule | `"0 */6 * * *"` <br> **[More Detail](https://dev.azure.com/miljoeportal/DataExport/_wiki/wikis/DataExport.wiki/17036/Schedule-Configuration)** |
| `scheduleType` | Schedule type | `"Cron"` or `"Interval"` |
| `retentionCount` | Number of backups to keep | `7` |
| `roleId` | ID from Role creation step | `"070e9e9f-d686-4b1f-af33-5bbb371e519a"` |

  

  

#### SQL Server Connection String Format

  

  

```

Server=tcp:{server}.database.windows.net,1433;Initial Catalog={database};Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;Authentication="Active Directory Default";

```


  

#### PostgreSQL Connection String Format

  

  

```

Server={server};Database={database};Port=5432;User Id={username};Password={password};Ssl Mode=Require;Trust Server Certificate=true

```

---

## Related Documentation

- [Authentication and Authorization](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Authentication-and-Authorization) - How to authenticate with the API
- [Introduction to DataExport](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Introduction-to-DataExport) - System overview and architecture
- [Public API Guideline](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Public-API-Guideline) - API endpoints and usage
- [PostgreSQL and PostGIS](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Postgresql-and-PostGIS) - PostgreSQL backup specifics