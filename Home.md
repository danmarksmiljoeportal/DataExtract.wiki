# Purpose and Reading Guide

DataExport is a backup management system that creates database backups from Azure-hosted SQL Server and PostgreSQL databases and stores them in Azure Storage Account. The system provides a REST API for managing data sources, triggering backups, and downloading backup files.

The REST API has predictable resource-oriented URLs, accepts JSON request bodies, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

You can learn more about using the REST service via Swagger. You can find links to these below.

## Endpoints

| Environment | Type    | Endpoint                                             |
| ----------- | ------- | ---------------------------------------------------- |
| UDV         | REST    | https://dataexport.udv.miljoeportal.dk/api/          |
| UDV         | Swagger | https://dataexport.udv.miljoeportal.dk/api/swagger/  |
| TEST        | REST    | https://dataexport.test.miljoeportal.dk/api/         |
| TEST        | Swagger | https://dataexport.test.miljoeportal.dk/api/swagger/ |
| PROD        | REST    | https://dataexport.miljoeportal.dk/api/              |
| PROD        | Swagger | https://dataexport.miljoeportal.dk/api/swagger/      |

## Architecture Overview

The DataExport system consists of three main components:

| Component                 | Technology              | Purpose                                                                  |
| ------------------------- | ----------------------- | ------------------------------------------------------------------------ |
| **Web API**               | .NET 8.0 REST API       | Manages data sources, export jobs, and triggers backups                  |
| **Container App Job**     | Azure Container App Job | Executes database backup operations (pg_dump, SqlPackage)                |
| **Azure Function Worker** | Azure Functions         | Scheduled background jobs for backup orchestration and retention cleanup |

## Supported Database Types

| Type           | Description                            |
| -------------- | -------------------------------------- |
| **PostgreSQL** | Azure Database for PostgreSQL          |
| **SqlServer**  | Azure SQL Server with Managed Identity |

## Quick Links

- [Authentication and Authorization](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Authentication-and-Authorization) - How to authenticate with the API
- [Introduction to DataExport](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Introduction-to-DataExport) - System overview and architecture
- [Public API Guideline](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Public-API-Guideline) - API endpoints and usage
- [Swagger How-to](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Swagger-%E2%80%90-How-to) - Using Swagger UI
- [PostgreSQL and PostGIS](https://github.com/danmarksmiljoeportal/DataExtract/wiki/Postgresql-and-PostGIS) - PostgreSQL backup specifics