# PostgreSQL and PostGIS

This guide covers PostgreSQL-specific backup operations in the DataExport system.

[[_TOC_]]

---

## Overview

DataExport supports backing up Azure Database for PostgreSQL databases using `pg_dump`. The system creates full database dumps that can be restored using `pg_restore`.

---

## Supported PostgreSQL Versions

| Version       | Supported |
| ------------- | --------- |
| PostgreSQL 11 | ✅        |
| PostgreSQL 12 | ✅        |
| PostgreSQL 13 | ✅        |
| PostgreSQL 14 | ✅        |
| PostgreSQL 15 | ✅        |
| PostgreSQL 16 | ✅        |

---

## Backup Process

### Backup Command

The system uses `pg_dump` with the following options:

```bash
pg_dump --host={server} --port=5432 --username={username} --format=custom --file={output_path} {database}
```

**Options Explained:**

| Option            | Description                                               |
| ----------------- | --------------------------------------------------------- |
| `--format=custom` | Creates a custom-format archive suitable for `pg_restore` |
| `--host`          | Azure PostgreSQL server hostname                          |
| `--port`          | Default PostgreSQL port (5432)                            |
| `--username`      | Database username                                         |
| `--file`          | Output file path                                          |

### Output Format

- **File Extension:** `.dump`
- **Format:** PostgreSQL custom format (compressed)
- **Naming Convention:** `{alias}_{version}.dump`
- **Version Format:** `YYYYMMDD_HHMM`

**Example:** `natur_20251210_0200.dump`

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
3. Required extensions installed (e.g., PostGIS)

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

## Container Job Configuration

The PostgreSQL backup container is configured with:

| Setting             | Value                                                       |
| ------------------- | ----------------------------------------------------------- |
| **Container Image** | `miljoeportaludv.azurecr.io/dmp-dataexport:v1.0.0-postgres` |
| **CPU**             | 2 cores                                                     |
| **Memory**          | 4Gi                                                         |
| **Timeout**         | 7200 seconds (2 hours)                                      |

---

## Troubleshooting

### Connection Issues

| Error                   | Cause             | Solution                                       |
| ----------------------- | ----------------- | ---------------------------------------------- |
| `connection refused`    | Firewall blocking | Check Azure PostgreSQL firewall rules          |
| `authentication failed` | Wrong credentials | Verify username/password                       |
| `SSL required`          | Missing SSL       | Ensure `Ssl Mode=Require` in connection string |

### Backup Issues

| Error               | Cause               | Solution                         |
| ------------------- | ------------------- | -------------------------------- |
| `out of memory`     | Large database      | Increase container memory        |
| `timeout`           | Slow database       | Increase replica timeout         |
| `permission denied` | Insufficient rights | Grant backup permissions to user |

### Required Database Permissions

```sql
GRANT CONNECT ON DATABASE {database} TO {username};
GRANT USAGE ON SCHEMA public TO {username};
GRANT SELECT ON ALL TABLES IN SCHEMA public TO {username};
GRANT SELECT ON ALL SEQUENCES IN SCHEMA public TO {username};
```

---

## Best Practices

### Schedule Recommendations

| Database Size | Recommended Schedule |
| ------------- | -------------------- |
| < 1 GB        | Every 6 hours        |
| 1-10 GB       | Every 12 hours       |
| 10-50 GB      | Daily at off-peak    |
| > 50 GB       | Daily at night       |

### Retention Guidelines

| Environment | Recommended Retention |
| ----------- | --------------------- |
| Production  | 7-14 days             |
| Staging     | 3-7 days              |
| Development | 1-3 days              |

---

## Related Documentation

- [Introduction to DataExport](Introduction-to-DataExport) - System architecture
- [Public API Guideline](Public-API-Guideline) - API endpoints
- [Authentication and Authorization](Authentication-and-Authorization) - Access control
