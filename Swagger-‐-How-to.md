# Swagger - How to

A guide for using Swagger UI to explore and test the DataExport API.

---

## Accessing Swagger UI

| Environment | Swagger URL                                          |
| ----------- | ---------------------------------------------------- |
| UDV         | https://dataexport.udv.miljoeportal.dk/api/swagger/  |
| TEST        | https://dataexport.test.miljoeportal.dk/api/swagger/ |
| PROD        | https://dataexport.miljoeportal.dk/api/swagger/      |

---

## Testing API Endpoints

### View Available Backups (Public)

1. Expand **GET /backups**
2. Click **Try it out**
3. Click **Execute**
4. View the response with backup metadata

### Download Backup (Authenticated)

1. Ensure you are authorized (see above)
2. Expand **GET /backups/{alias}/latest/download**
3. Click **Try it out**
4. Enter the alias (e.g., `natur`)
5. Click **Execute**
6. The response contains a `downloadUrl` with a SAS token
7. Open the URL in a new browser tab to download the file

### Check Backup Status (Authenticated)

1. Expand **GET /backups/{alias}/latest-status**
2. Click **Try it out**
3. Enter the alias
4. Click **Execute**
5. View the backup status, last execution time, and next scheduled run

---

## Available Endpoints for Read Roles

| Endpoint                                  | Description                          |
| ----------------------------------------- | ------------------------------------ |
| `GET /backups`                            | List all backup metadata             |
| `GET /backups/{alias}/versions`           | List available versions for a backup |
| `GET /backups/{alias}/latest/download`    | Download latest backup               |
| `GET /backups/{alias}/versions/{version}/download` | Download specific version   |
| `GET /backups/{alias}/latest-status`      | Get current backup status            |

---

## Token Information

| Property           | Value                |
| ------------------ | -------------------- |
| **Token Lifetime** | 1 hour (3600 seconds)|
| **Token Type**     | Bearer               |

> **Note:** When your token expires, you will receive a `401 Unauthorized` response. Repeat the authentication flow to get a new token.

---

## Related Documentation

- [Authentication and Authorization](Authentication-and-Authorization) - Detailed authentication guide
- [Public API Guideline](Public-API-Guideline) - API endpoints and usage
- [PostgreSQL and PostGIS](Postgresql-and-PostGIS) - PostgreSQL backup specifics
