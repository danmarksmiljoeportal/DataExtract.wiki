# PostgreSQL and PostGIS

This guide covers PostgreSQL-specific backup operations in the DataExport system.

---

## Overview

DataExport supports backing up Azure Database for PostgreSQL databases using `pg_dump`. The system creates full database dumps that can be restored using `pg_restore`.

---

## Supported PostgreSQL Versions

| Version       | Supported |
| ------------- | --------- |
| PostgreSQL 15 | ✅        |
| PostgreSQL 16 | ✅        |
| PostgreSQL 17 | ❌        |
| PostgreSQL 18 | ❌        |
---

## Connection String Format

```
Server={server}.postgres.database.azure.com;Database={database};Port=5432;User Id={username};Password={password};Ssl Mode=Require;Trust Server Certificate=true
```

**Required Parameters:**

| Parameter                  | Description             | Example                                |
| -------------------------- | ----------------------- | -------------------------------------- |
| `Server`                   | Azure PostgreSQL server | `myserver.postgres.database.azure.com` |
| `Database`                 | Database name           | `postgres`                             |
| `Port`                     | PostgreSQL port         | `5432`                                 |
| `User Id`                  | Database username       | `myadmin`                              |
| `Password`                 | Database password       | `mypassword`                           |
| `Ssl Mode`                 | SSL mode                | `Require`                              |
| `Trust Server Certificate` | Trust cert              | `true`                                 |

---

## PostGIS Support

### What is PostGIS?

PostGIS is a spatial database extension for PostgreSQL that adds support for geographic objects, allowing location queries to be run in SQL.

### PostGIS Backup Considerations

- ✅ PostGIS extensions are included in the backup
- ✅ Spatial data (geometry, geography types) are fully backed up
- ✅ Spatial indexes are included
- ⚠️ PostGIS extension must be installed on the restore target

### Verifying PostGIS in Backup

When restoring to a new database, ensure PostGIS is installed:

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS postgis_topology;
```

---

## Restoring PostgreSQL Backups

### Prerequisites

1. PostgreSQL client tools installed (`pg_restore`)
2. Target database created
3. Required extensions installed (PostGIS)

### Restore Command

```bash
pg_restore --host={server} --port=5432 --username={username} --dbname={database} --verbose {backup_file.dump}
```

### Restore Options

| Option        | Description                                      |
| ------------- | ------------------------------------------------ |
| `--clean`     | Drop database objects before recreating          |
| `--if-exists` | Don't report errors if objects don't exist       |
| `--no-owner`  | Don't set ownership of objects                   |
| `--no-acl`    | Don't restore access privileges                  |
| `--jobs=N`    | Use N parallel jobs (faster for large databases) |

### Example Full Restore

```bash
pg_restore \
  --host=myserver.postgres.database.azure.com \
  --port=5432 \
  --username=myadmin \
  --dbname=mydatabase \
  --clean \
  --if-exists \
  --no-owner \
  --verbose \
  natur_20251210_0200.dump
```

---

### Required Database Permissions

```sql
GRANT CONNECT ON DATABASE {database} TO {username};
GRANT USAGE ON SCHEMA public TO {username};
GRANT SELECT ON ALL TABLES IN SCHEMA public TO {username};
GRANT SELECT ON ALL SEQUENCES IN SCHEMA public TO {username};
```
---

## Related Documentation

- [Authentication and Authorization](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Authentication-and-Authorization) - How to authenticate with the API
- [Introduction to DataExport](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Introduction-to-DataExport) - System overview and architecture
- [Public API Guideline](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Public-API-Guideline) - API endpoints and usage
- [Swagger How-to](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Swagger-%E2%80%90-How-to) - Using Swagger UI