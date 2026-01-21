# Authentication and Authorization

The DataExport REST API uses **Role-Based Access Control (RBAC)** with JWT token authentication provided by Miljøportal's centralized identity provider.

## Security and Authorization

The system uses **JWT Bearer Token Authentication** with role-based authorization.

| Property                  | Value                                                     |
| ------------------------- | --------------------------------------------------------- |
| **Authentication Method** | OAuth2 JWT tokens issued by Miljøportal identity provider |
| **Token Lifetime**        | 1 hour (3600 seconds)                                     |
| **Role Claim**            | `role` field in JWT payload                               |

---

## Connecting to the API

Danmarks Miljøportal's identity provider supports OpenID Connect, a simple identity layer on top of the OAuth 2.0 protocol, which allows computing clients to verify the identity of an end-user based on the authentication performed by an authorization server, as well as to obtain basic profile information about the end-user in an interoperable and REST-like manner. In technical terms, OpenID Connect specifies a RESTful HTTPS API, using JSON as a data format.

OpenID Connect allows a range of clients, including Web-based, mobile, and JavaScript clients, to request and receive information about authenticated sessions and end-users. The specification suite is extensible, supporting optional features such as encryption of identity data, discovery of OpenID Providers, and session management.

OpenID Connect defines a discovery mechanism, called OpenID Connect Discovery, where an OpenID server publishes its metadata at a well-known URL. The discovery documents are available on the following URL's for the test and production environment respectively.

| Environment | Discovery URL                                                              |
| ----------- | -------------------------------------------------------------------------- |
| TEST        | https://log-in.test.miljoeportal.dk/runtime/oauth2/.well-known/openid-configuration |
| PROD        | https://log-in.miljoeportal.dk/runtime/oauth2/.well-known/openid-configuration      |

---

## Authorization Code Flow

The identity provider supports the OAuth 2.0 / OpenID Connect **Authorization Code** flow.

### Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant Swagger as Swagger UI
    participant IDP as Miljøportal IDP
    participant API as DataExport API

    User->>Swagger: 1. Open Swagger UI
    User->>Swagger: 2. Click Authorize button
    Swagger->>IDP: 3. Redirect to login page
    User->>IDP: 4. Enter credentials
    IDP->>Swagger: 5. Return JWT token (with role claim)
    User->>Swagger: 6. Call API endpoint
    Swagger->>API: 7. Request with Bearer token
    API->>API: 8. Validate JWT & check role claim
    API->>Swagger: 9. Response (based on role permissions)
```

### How It Works

| Step | Action                                                                 |
| ---- | ---------------------------------------------------------------------- |
| 1    | Open Swagger UI at `https://dataexport.miljoeportal.dk/api/swagger/`   |
| 2    | Click the **Authorize** button (🔓)                                    |
| 3    | You are redirected to Miljøportal login page                           |
| 4    | Enter your credentials and login                                       |
| 5    | After login, you receive a JWT token with your assigned `role` claim   |
| 6    | Use Swagger to call API endpoints                                      |
| 7    | Swagger sends request with `Authorization: Bearer {token}`             |
| 8    | API validates token and checks `role` claim in middleware              |
| 9    | API returns response based on your role permissions                    |

### Role-Based Authorization

```mermaid
flowchart LR
    A[JWT Token] --> B{Check role claim}
    B -->|miljoe_dataexport_admin| C[Admin Access]
    B -->|miljoe_dataexport_*_laes| D[Reader Access]
    C --> E[All Endpoints]
    D --> F[Read-Only Endpoints]
```

> **Note:** Your role is pre-assigned by the system administrator. The `role` claim in your JWT token determines which endpoints you can access.

---

## Role-Based Access Control

The system implements **Role-Based Access Control (RBAC)** with the following read roles:

| Role                             | System | Description                                                |
| -------------------------------- | ------ | ---------------------------------------------------------- |
| **miljoe_dataexport_natur_laes** | Natur  | Read-only access - can view and download Natur backups     |
| **miljoe_dataexport_jord_laes**  | Jord   | Read-only access - can view and download Jord backups      |
| **miljoe_dataexport_jxl_laes**   | JXL    | Read-only access - can view and download JXL backups       |
| **miljoe_dataexport_puls_laes**  | Puls   | Read-only access - can view and download Puls backups      |
| **miljoe_dataexport_vanda_laes** | Vanda  | Read-only access - can view and download Vanda backups     |

---

## User Permissions

| Operation                   | Access     |
| --------------------------- | ---------- |
| View backup metadata        | ✅ Allowed |
| View backup versions        | ✅ Allowed |
| Download assigned backups   | ✅ Allowed |
| View backup status          | ✅ Allowed |

> **Note:** Users can only access backups for their assigned system based on their role.

---

## JWT Token Example

```json
{
  "sub": "dc9f2f12-f9d7-4f6b-80b6-360c08a81de2",
  "role": "miljoe_dataexport_natur_laes",
  "name": "NaturSystemUser",
  "client_id": "dmp-dataexport-test",
  "iss": "https://log-in.test.miljoeportal.dk/runtime/oauth2",
  "exp": 1736849600,
  "iat": 1736846000
}
```

---

## Required Claims

| Claim Type | Description                                                                    |
| ---------- | ------------------------------------------------------------------------------ |
| `sub`      | Subject identifier (unique user ID)                                            |
| `role`     | The user's role in the DataExport system (e.g., `miljoe_dataexport_natur_laes`)|
| `name`     | Name of user, used to identify user in DataExport system                       |
| `exp`      | Token expiration timestamp                                                     |
| `iat`      | Token issued at timestamp                                                      |

---

## Related Documentation

- [Home](Home) - System overview and endpoints
- [Public API Guideline](Public-API-Guideline) - API endpoints and usage
- [Swagger How-to](Swagger-‐-How-to) - Using Swagger UI
- [PostgreSQL and PostGIS](Postgresql-and-PostGIS) - PostgreSQL backup specifics