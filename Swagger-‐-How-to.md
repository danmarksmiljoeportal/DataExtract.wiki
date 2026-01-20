# Swagger - How to

This guide explains how to use the Swagger UI to test the DataExport API.

[[_TOC_]]

---

## Access Swagger UI

| Environment | Swagger URL                                                    |
| ----------- | -------------------------------------------------------------- |
| UDV         | https://dataexport.udv.miljoeportal.dk/api/swagger/index.html  |
| TEST        | https://dataexport.test.miljoeportal.dk/api/swagger/index.html |
| PROD        | https://dataexport.miljoeportal.dk/api/swagger/index.html      |

---

## Authentication

### Step 1: Open Swagger UI

Navigate to the Swagger URL for your environment.

### Step 2: Authorize

1. Click the **Authorize** button (🔒) at the top right
2. Enter your credentials:
   - **client_id**: Your assigned client ID (e.g., `dmp-dataexport-test`)
   - **Scopes**: Select `openid`
3. Click **Authorize**
4. You will be redirected to the identity provider login page
5. After successful login, you will be redirected back to Swagger

### Step 3: Verify Authorization

After authorization, the lock icon should appear closed (🔒), indicating you are authenticated.

---

## Available Endpoints

### Backup Controller (`/backups`)

| Method | Endpoint                                       | Description                   | Auth Required |
| ------ | ---------------------------------------------- | ----------------------------- | ------------- |
| GET    | `/backups`                                     | Get all backup jobs metadata  | ❌            |
| GET    | `/backups/{alias}/versions`                    | Get all versions for an alias | ❌            |
| GET    | `/backups/{alias}/latest/download`             | Download latest backup        | ✅            |
| GET    | `/backups/{alias}/versions/{version}/download` | Download specific version     | ✅            |
| GET    | `/backups/{alias}/latest-status`               | Get latest backup status      | ✅            |
| POST   | `/backups/{alias}/trigger`                     | Trigger manual backup         | ✅ (Admin)    |

### Data Source Controller (`/sources`)

| Method | Endpoint        | Description            | Auth Required |
| ------ | --------------- | ---------------------- | ------------- |
| GET    | `/sources`      | Get all data sources   | ✅ (Admin)    |
| POST   | `/sources`      | Create new data source | ✅ (Admin)    |
| PUT    | `/sources/{id}` | Update data source     | ✅ (Admin)    |
| DELETE | `/sources/{id}` | Delete data source     | ✅ (Admin)    |

### Role Controller (`/roles`)

| Method | Endpoint      | Description     | Auth Required |
| ------ | ------------- | --------------- | ------------- |
| GET    | `/roles`      | Get all roles   | ✅ (Admin)    |
| POST   | `/roles`      | Create new role | ✅ (Admin)    |
| PUT    | `/roles/{id}` | Update role     | ✅ (Admin)    |
| DELETE | `/roles/{id}` | Delete role     | ✅ (Admin)    |

---

## Testing Endpoints

### Example: Get All Backups (Public)

1. Expand the **GET /backups** endpoint
2. Click **Try it out**
3. Click **Execute**
4. View the response in the **Response body** section

### Example: Download Latest Backup (Authenticated)

1. Make sure you are authenticated (see Authentication section)
2. Expand the **GET /backups/{alias}/latest/download** endpoint
3. Click **Try it out**
4. Enter the alias (e.g., `natur`)
5. Click **Execute**
6. Copy the `downloadUrl` from the response
7. Open the URL in a new browser tab to download

### Example: Create Data Source (Admin)

1. Make sure you are authenticated as admin
2. First, create a Role using **POST /roles**
3. Copy the `id` from the response
4. Expand **POST /sources**
5. Click **Try it out**
6. Enter the request body:

```json
{
  "name": "My Database Backup",
  "alias": "mydb",
  "type": "PostgreSql",
  "connectionSecret": "Server=myserver.postgres.database.azure.com;Database=mydb;Port=5432;User Id=admin;Password=secret;Ssl Mode=Require",
  "schedule": "0 2 * * *",
  "scheduleType": "Cron",
  "retentionCount": 7,
  "roleId": "your-role-id-here"
}
```

7. Click **Execute**

---

## Understanding Response Codes

| Code | Description                          |
| ---- | ------------------------------------ |
| 200  | Success                              |
| 400  | Bad Request - Invalid input          |
| 401  | Unauthorized - Not authenticated     |
| 403  | Forbidden - Insufficient permissions |
| 404  | Not Found - Resource does not exist  |
| 500  | Internal Server Error                |

---

## Tips

- 💡 Use **Persist authorization** option to keep your token across page reloads
- 💡 Check the **Response headers** for additional information
- 💡 Use the **Schema** section to understand request/response models
- 💡 The **curl** command is shown for each request, useful for scripting

---

## Troubleshooting

### "401 Unauthorized" Error

- Your token may have expired (tokens last 1 hour)
- Click **Authorize** again to refresh your token

### "403 Forbidden" Error

- Your user role doesn't have permission for this endpoint
- Admin endpoints require the `miljoe_dataexport_admin` role

### Download URL Expired

- SAS token in download URL has a limited lifetime
- Request a new download URL

---

## Related Documentation

- [Authentication and Authorization](Authentication-and-Authorization) - Security details
- [Public API Guideline](Public-API-Guideline) - API documentation
