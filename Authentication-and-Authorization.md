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

https://log-in.test.miljoeportal.dk/runtime/oauth2/.well-known/openid-configuration

https://log-in.miljoeportal.dk/runtime/oauth2/.well-known/openid-configuration

The identity provider supports the OAuth 2.0 / OpenID Connect flow Authorization code. The Authorization Code grant type is used by confidential and public clients to exchange an authorization code for an access token.

When the user returns to the client via the redirect URL, the application will get the authorization code from the URL that can be used to request an access token (and refresh token if needed).

---

## Functional Access Control

The system implements **Role-Based Access Control (RBAC)** with multiple roles:

| Role                             | Who                    | Description                                                                                                         |
| -------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **miljoe_dataexport_admin**      | Central administrators | Full access - can create, update, delete data sources and export jobs. Can view all export jobs across all systems. |
| **miljoe_dataexport_natur_laes** | Natur system users     | Read-only access - can view and download export jobs for Natur system only.                                         |
| **miljoe_dataexport_jord_laes**  | Jord system users      | Read-only access - can view and download export jobs for Jord system only.                                          |
| **miljoe_dataexport_jxl_laes**   | JXL system users       | Read-only access - can view and download export jobs for JXL system only.                                           |
| **miljoe_dataexport_puls_laes**  | Puls system users      | Read-only access - can view and download export jobs for Puls system only.                                          |
| **miljoe_dataexport_vanda_laes** | Vanda system users     | Read-only access - can view and download export jobs for Vanda system only.                                         |

---

## Permission Summary

| Operation                         | Admin | Regular User |
| --------------------------------- | ----- | ------------ |
| Create/Update/Delete Data Sources | ✅    | ❌           |
| Create/Update/Delete Export Jobs  | ✅    | ❌           |
| View All Export Jobs              | ✅    | ❌           |
| View Own Export Jobs              | ✅    | ✅           |
| Download Own Backup Files         | ✅    | ✅           |
| Trigger Manual Backup             | ✅    | ❌           |

---

## Data Restrictions

- **Admin Role (`miljoe_dataexport_admin`):** Can view and manage all export jobs across all users
- **Regular Users:** Can only view export jobs created for their role
- **Backup Files:** Users can only download backup files for their assigned systems

---

## JWT Token Example

```json
{
  "sub": "dc9f2f12-f9d7-4f6b-80b6-360c08a81de2",
  "role": "miljoe_dataexport_admin",
  "name": "USa_DMP_DataExport_Admin",
  "client_id": "dmp-dataexport-test",
  "iss": "https://log-in.test.miljoeportal.dk/runtime/oauth2"
}
```

---

## Required Claims

| Claim Type | Description                                                                |
| ---------- | -------------------------------------------------------------------------- |
| `role`     | The user's role in the DataExport system (e.g., `miljoe_dataexport_admin`) |
| `name`     | Name of user, used to identify user in DataExport system                   |
| `sub`      | Subject identifier (unique user ID)                                        |

---