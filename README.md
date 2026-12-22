# JinjaFx Vault

JinjaFx Vault is a Secrets Manager written in Go. It was written to accompany [JinjaFx](https://github.com/cmason3/jinjafx) to provide the ability to store credentials in a secure encrypted vault, with more granular access controls than Ansible Vault. It takes its inspiration from HasiCorp Vault, but with a much reduced feature set. The vault itself is encrypted using XChaCha20-Poly1305 with a cryptographically secure 32 byte random key, which provides 256-bit encryption (post-quantum secure). User credentials are stored within the vault using the Argon2id password hashing function where `t=8`, `m=32768` and `p=4`. Alongside standard user/password credentials it also supports secure LDAP to authenticate users.

JinjaFx Vault uses the concept of namespaces, which contain variables that can hold arbituary data (i.e. strings, numbers, arrays, lists, etc). Users are granted read/write or read-only access to namespaces to provide granular role based access control. All access to the vault is via a HTTP REST API, with the preference being via TLS (1.2 and 1.3 are supported with PQC algorithms) unless you are placing a TLS based proxy in front of it (e.g. `haproxy` or `nginx`).

### Usage

```
jinjafx_vault <action> [options]

Actions:
  -i[nit] <jinjafx.vault>       Initialise New Vault
  -r[eset] <jinjafx.vault>      Reset Vault Credentials
  -s[erve] <jinjafx.vault>      Start Vault Server

Options:
  -l[isten] <address>           Listen Address (default is 127.0.0.1)
  -p[ort] <port>                Listen Port (default is http/8080 or https/8443)
  -idle <n(mn|hr)>              Change User Idle Timeout (default is 15mn)
  -rlimit <n/n(mn|hr)>          Change Login Rate Limit (default is 3/15mn)
  -tls                          Enable Transport Layer Security
   -tls.crt <vault.crt>         TLS Certificate Chain
   -tls.key <vault.crt>         TLS Private Key
   -hsts                        Enable HSTS for Web Interface
  -webui                        Enable Web Interface
  -xff                          Use X-Forwarded-For in Logs
  -v                            Enable Verbose Logging
  -k                            Ignore Certificate Validation for LDAPS

Environment Variables:
  JFX_VAULT_KEY                 JinjaFx Vault Key
```

### Installation as a Service

The following commands will install JinjaFx Vault as a system service listening on `https://localhost:8443`.

```
jinjafx_vault -init <jinjafx.vault>
```

```ini
sudo tee /etc/systemd/system/jinjafx_vault.service >/dev/null <<-EOF
[Unit]
Description=JinjaFx Vault

[Service]
Environment="JFX_VAULT_KEY=<KEY>"
ExecStart=/usr/local/bin/jinjafx_vault -serve <jinjafx.vault> \
  -tls -tls.crt <vault.crt> -tls.key <vault.key> -webui -hsts
Restart=on-success

[Install]
WantedBy=default.target
EOF
```

```
sudo systemctl daemon-reload
sudo systemctl enable --now jinjafx_vault.service
sudo systemctl status jinjafx_vault.service
```

### User Roles

JinjaFx uses roles when defining users - the "admin" role is used to add/delete users, add/delete namespaces and other admin type functions, but it isn't allowed to add, modify or delete variables from within namespaces (it isn't even allowed to view them). The "user" role provides the opposite capabilities - it can't perform any of the admin functions, but it can get, add, update or delete variables within namespaces. The "root" user is the default admin user that is created when you initialise your vault - this account is used to add users and namespaces and then assign "rw" or "ro" permissions to namespaces on a per user basis. You can't assign the "root" user the "user" role, but you can assign the "admin" role to a normal user.


### Getting Started

Once you have initialised a new vault and are serving it over HTTP or HTTPS, you can access it via the `/v1/login` method of the REST API using the "root" account.

#### Login as "root"

```bash
export TOKEN=$(curl -sS -X POST \
  -d '{ "user": "root", "password": "<password>" }' \
  https://localhost:8443/v1/login | jq -r '.token')
```

This will result in a JSON response with a token that can be used for subsequent requests using the `X-Vault-Token` header. Using the root account we can now create a regular user "user1", a namespace "default" and then give the new user read/write access to it before logging out of the root account.

#### Create UserPass User "user1"

```bash
curl -sS -X POST -H "X-Vault-Token: $TOKEN" \
  -d '{ "description": "<description>", "password": "<password>" }' \
  https://localhost:8443/v1/user/user1/userpass
```

#### Create Namespace "default"

```bash
curl -sS -X POST -H "X-Vault-Token: $TOKEN" \
  https://localhost:8443/v1/namespace/default
```

#### Assign User "user1" to Namespace "default" with Read/Write Permissions

```bash
curl -sS -X POST -H "X-Vault-Token: $TOKEN" \
  -d '{ "user1": "rw" }' \
  https://localhost:8443/v1/namespace/default/users
```

The new "user1" account can now be used to add variable "var1" to the "default" namespace and then retrieve it.

#### Login as "user1"

```bash
export TOKEN=$(curl -sS -X POST \
  -d '{ "user": "user1", "password": "<password>" }' \
  https://localhost:8443/v1/login | jq -r '.token')
```

#### Create Variable "var1" to Namespace "default"

```bash
curl -sS -X POST -H "X-Vault-Token: $TOKEN" \
  -d '{ "data": "value" }' \
  https://localhost:8443/v1/data/default/var1
```

#### Get Variable "var1" from Namespace "default"

```bash
curl -sS -X GET -H "X-Vault-Token: $TOKEN" \
  https://localhost:8443/v1/data/default/var1
```

If you are accessing JinjaFx Vault from a JinjaFx template then you can use the `lookup("jinjafx_vault", ...)` lookup function to access namespace variables - details are located at https://github.com/cmason3/jinjafx/tree/main#jinjafx-vault

There is also a JinjaFx Vault Ansible role that provides a similar `jinjafx_vault` lookup to access namespace variables - details, as well as the Ansible role are located in the `ansible/` directory of this repository.

### REST API Methods

The REST API isn't currently considered stable, so there might be changes to the public API whilst new features are added. This message will be removed once it is considered stable and no further changes are expected to the API.

- <a href="#login">Login to Vault</a>
- <a href="#logout">Logout from Vault</a>
- <a href="#whoami">Who Am I?</a>
- <a href="#get_audit">Get Audit Log</a>
- <a href="#get_profiles">Get User Profiles</a>
- <a href="#create_ldap_profile">Create LDAP User Profile</a>
- <a href="#update_ldap_profile">Update LDAP User Profile</a>
- <a href="#delete_profile">Delete User Profile</a>

<hr>

<a name="login"></a>
:large_orange_diamond: **Login to Vault** `POST /v1/login`

**Required Roles:**
- Admin
- User

**Request Body:**
```json
{
  "user": "<user>",
  "password": "<password>"
}
```

**Response Body (200 OK):**
```json
{
  "token": "6b5ee43f-8b0f-4189-9d65-d7e9bf4534da"
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK (Logged In) |
| 400 | Bad Request |
| 401 | User Authentication Failed<br />User Disabled |
| 429 | Too Many Failed Attempts |

<hr>

<a name="logout"></a>
:large_orange_diamond: **Logout from Vault** `POST /v1/logout`

**Required Roles:**
- Admin
- User

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK (Logged Out) |
| 401 | Not Logged In |

<hr>

<a name="whoami"></a>
:large_orange_diamond: **Who Am I?** `GET /v1/whoami`

**Required Roles:**
- Admin
- User

**Response Body (200 OK):**
```json
{
  "user": "root",
  "roles": ["admin"]
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 401 | Not Logged In |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="get_audit"></a>
:large_orange_diamond: **Get Audit Log** `GET /v1/audit`

**Required Roles:**
- Admin

**Response Body (200 OK):**
```json
{
  "2026-08-24T12:44:00.925439627Z": {
    "user": "system",
    "address": "local",
    "message": "Vault Initialised"
  },
  "2026-08-24T12:46:33.183923586Z": {
    "user": "root",
    "address": "127.0.0.1",
    "message": "Created UserPass User '<user>'"
  },
  "2026-08-24T14:09:39.32707299Z": {
    "user": "root",
    "address": "127.0.0.1",
    "message": "Created Namespace '<namespace>'"
  },
  "2026-08-24T14:10:57.545217863Z": {
    "user": "root",
    "address": "127.0.0.1",
    "message": "Assigned User '<user>' to Namespace '<namespace>' as 'rw'"
  }
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="get_profiles"></a>
:large_orange_diamond: **Get User Profiles** `GET /v1/profiles`

**Required Roles:**
- Admin

**Response Body (200 OK):**
```json
{
  "<profile>": {
    "profile_type": "ldap",
    "ldap_server": "<ldap_server>",
    "ldap_domain": "<ldap_domain>"
  }
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="create_ldap_profile"></a>
:large_orange_diamond: **Create LDAP User Profile** `POST /v1/profile/<profile>/ldap`

**Required Roles:**
- Admin

**Request Body:**
```json
{
  "ldap_server": "<ldap_server>",
  "ldap_domain": "<ldap_domain>"
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | Bad Request<br />Invalid User Profile Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges<br />Permission Denied |
| 409 | User Profile Already Exists |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="update_ldap_profile"></a>
:large_orange_diamond: **Update LDAP User Profile** `POST /v1/profile/<profile>`

**Required Roles:**
- Admin

**Request Body:**
```json
{
  "ldap_server": "<ldap_server>",
  "ldap_domain": "<ldap_domain>"
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 304 | User Profile Not Modified |
| 400 | Bad Request<br />Invalid User Profile Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges<br />Permission Denied |
| 404 | User Profile Not Found |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="delete_profile"></a>
:large_orange_diamond: **Delete User Profile** `DELETE /v1/profile/<profile>`

**Required Roles:**
- Admin

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | User Profile In Use<br />Invalid User Profile Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges<br />Permission Denied |
| 404 | User Profile Not Found |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="get_users"></a>
:large_orange_diamond: **Get Users** `GET /v1/users`

**Required Roles:**
- Admin

**Response Body (200 OK):**
```json
{
  "root": {
    "roles": [
      "admin"
    ],
    "description": "Default Admin User",
    "password": "<password hash>",
    "last_changed": "2026-12-21T13:55:55.343373Z",
    "expires": "never",
    "profile": "userpass",
    "disabled": false
  }
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="create_ldap_user"></a>
:large_orange_diamond: **Create LDAP User** `POST /v1/user/<user>/<profile>`

**Required Roles:**
- Admin

**Request Body:**
```json
{
  "description": "<description>",
  "roles": ["admin", "user"]
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | Bad Request<br />Invalid User Name<br />Invalid User Profile Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 404 | User Profile Not Found |
| 409 | User Already Exists |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="create_userpass_user"></a>
:large_orange_diamond: **Create UserPass User** `POST /v1/user/<user>/userpass`

**Required Roles:**
- Admin

**Request Body:**
```json
{
  "description": "<description>",
  "roles": ["admin", "user"],
  "password": "<password>",
  "expires": "<duration>|never",
  "expired": true
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | Bad Request<br />Invalid User Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 409 | User Already Exists |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="update_ldap_user"></a>
:large_orange_diamond: **Update LDAP User** `POST /v1/user/<user>`

**Required Roles:**
- Admin

**Request Body:**
```json
{
  "description": "<description>",
  "roles": ["admin", "user"],
  "profile": "<profile>",
  "disabled": <true|false>
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 304 | Not Modified |
| 400 | Bad Request<br />Invalid User Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 404 | User Not Found |
| 418 | User Password Expired - Password Change Required |

<hr>



















<details>
 <summary><b>Get User Profiles</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>GET</code> <code><b>/v1/profiles</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 200 | OK |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X GET -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/profiles
 ```

 #### Example Response
 ```json
 {
   "<profile>": {
     "profile_type": "ldap",
     "ldap_server": "<ldap_server>",
     "ldap_domain": "<ldap_domain>"
   }
 }
 ```
 <hr>

</details>

<details>
 <summary><b>Get Users</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>GET</code> <code><b>/v1/users</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 200 | OK |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X GET -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/users
 ```

 #### Example Response
 ```json
 {
   "root": {
     "roles": [
       "admin"
     ],
     "password": "<password hash>",
     "namespaces": null
   },
   "<user>": {
     "roles": [
       "user"
     ],
     "password": "<password hash>",
     "namespaces": {
       "default": "rw"
     }
   }
 }
 ```
 <hr>

</details>

<details>
 <summary><b>Get Namespaces</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>GET</code> <code><b>/v1/namespaces</b></code></summary>

 #### Required Roles
 - admin (All Namespaces)
 - user (User Assigned Namespaces)

 #### Required Headers
 - X-Vault-Token

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 200 | OK |
 | 401 | Not Logged In |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X GET -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/namespaces
 ```

 #### Example Response (Permissions: "na" = No Access, "ro" = Read-Only, "rw" = Read/Write)
 ```json
 {
   "<namespace1>": "<permission>",
   "<namespace2>": "<permission>",
   ...
 }
 ```
 <hr>

</details>

<details>
 <summary><b>Get Namespace Variable(s)</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>GET</code> <code><b>/v1/data/&lt;namespace&gt;[/&lt;variable&gt;]</b></code>   </summary>

 #### Required Roles
 - user

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - namespace - `^[a-z][a-z0-9_:-]*$`
 - variable - `^[a-z][a-z0-9_]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 200 | OK |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges |
 | 404 | Variable Not Found |
 | 418 | User Password Expired |

 #### Example Request (Single Variable)
 ```
 curl -sS -X GET -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/data/<namespace>/<variable>
 ```

 #### Example Response (Single Variable)
 ```json
 {
   "data": <value>
 }
 ```

 #### Example Request (All Variables)
 ```
 curl -sS -X GET -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/data/<namespace>
 ```

 #### Example Response (All Variables)
 ```json
 {
   "<variable1>": {
     "data": <value>
   },
   "<variable2>": {
     "data": <value>
   },
   ...
 }
 ```

</details>

<hr>

<details>
 <summary><b>Login to Vault</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/login</b></code></summary>

 #### Required Roles
 - admin
 - user

 #### Required Data
 ```json
 {
   "user": "<user>",
   "password": "<password>"
 }
 ```

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 200 | Logged In |
 | 400 | Bad Request |
 | 401 | User Authentication Failed / User Disabled |
 | 429 | Too Many Failed Attempts (3 in 15m) |

 #### Example Request
 ```
 curl -sS -X POST -d '{ "user": "<user>", "password": "<password>" }' https://localhost:8443/v1/login
 ```

 #### Example Response
 ```json
 {
   "token": "6b5ee43f-8b0f-4189-9d65-d7e9bf4534da"
 }
 ```
 <hr>

</details>

<details>
 <summary><b>Logout from Vault</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/logout</b></code></summary>

 #### Required Roles
 - admin
 - user

 #### Required Headers
 - X-Vault-Token

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | Logged Out |
 | 401 | Not Logged In |

 #### Example Request
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/logout
 ```
 <hr>

</details>

<details>
 <summary><b>Change Password for UserPass User</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/chpass</b></code></summary>

 #### Required Roles
 - admin
 - user

 #### Required Headers
 - X-Vault-Token

 #### Required Data
 ```json
 {
   "old_password": "<old password>"
   "password": "<new password>"
 }
 ```

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | Password Updated |
 | 400 | Bad Request / Password Verification Failed |
 | 401 | Not Logged In / User Authentication Failed |

 #### Example Request
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" -d '{ "old_password": "<old password>", "password": "<password>" }' https://localhost:8443/v1/chpass
 ```
 <hr>

</details>

<details>
 <summary><b>Create or Update LDAP Profile</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/profile/&lt;profile&gt;/ldap</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - profile - `^[a-z][a-z0-9_]*$`

 #### Required Data
 ```json
 {
   "ldap_server": "<ldap_server>",
   "ldap_domain": "<ldap_domain>"
 }
 ```

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 201 | User Profile Created |
 | 204 | User Profile Modified |
 | 304 | User Profile Not Modified |
 | 400 | Bad Request / Invalid Profile Name |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" -d '{ "ldap_server": "<ldap_server>", "ldap_domain": "<ldap_domain>" }' https://localhost:8443/v1/profile/<profile>/ldap
 ```
 <hr>

</details>

<details>
 <summary><b>Create or Update UserPass User</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/user/&lt;user&gt;/userpass</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - user - `^[a-z][a-z0-9_]*$`

 #### Required Data
 ```json
 {
   "description": "<description>",
   "password": "<password>"
 }
 ```

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 201 | User Created |
 | 204 | User Modified |
 | 304 | User Not Modified |
 | 400 | Bad Request / User Profile Mismatch |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" -d '{ "description": "<description>", "password": "<password>" }' https://localhost:8443/v1/user/<user>/userpass
 ```
 <hr>

</details>

<details>
 <summary><b>Create or Update LDAP User</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/user/&lt;user&gt;/&lt;profile&gt;</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - user - `^[a-z][a-z0-9_]*$`
 - profile - `^[a-z][a-z0-9_]*$`

 #### Required Data
 ```json
 {
   "description": "<description>"
 }
 ```

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 201 | User Created |
 | 204 | User Modified |
 | 304 | User Not Modified |
 | 400 | Bad Request / User Profile Mismatch |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges |
 | 404 | User Profile Not Found |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" -d '{ "description": "<description>" }' https://localhost:8443/v1/user/<user>/<profile>
 ```
 <hr>

</details>

<details>
 <summary><b>Set Expiration for UserPass User</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/user/&lt;user&gt;/chage/&lt;duration&gt;</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - user - `^[a-z][a-z0-9_]*$`
 - duration - `^[1-9][0-9]*(hr|dy|wk|mh|yr)$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | User Expiry Information Updated |
 | 304 | User Not Modified |
 | 400 | Not UserPass User |
 | 403 | Insufficient Privileges |
 | 404 | User Not Found |
 | 418 | User Password Expired |

 #### Example Request (Password Expires in 3 Months)
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/user/<user>/chage/3mh
 ```
 <hr>

</details>

<details>
 <summary><b>Force Password Change for UserPass User</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/user/&lt;user&gt;/expired</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - user - `^[a-z][a-z0-9_]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | OK |
 | 304 | User Not Modified |
 | 400 | Not UserPass User |
 | 401 | Not Logged In |
 | 403 | Permission Denied / Insufficient Privileges |
 | 404 | User Not Found |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/user/<user>/expired
 ```
 <hr>

</details>

<details>
 <summary><b>Disable User</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/user/&lt;user&gt;/disabled</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - user - `^[a-z][a-z0-9_]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | User Disabled |
 | 304 | User Not Modified |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges |
 | 404 | User Not Found |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/user/<user>/disabled
 ```
 <hr>

</details>

<details>
 <summary><b>Assign Role to User</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/user/&lt;user&gt;/roles/(admin|user)</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - user - `^[a-z][a-z0-9_]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | Role Assigned |
 | 304 | User Not Modified |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges / Permission Denied |
 | 404 | User Not Found |
 | 418 | User Password Expired |

 #### Example Request (Assign Admin Role)
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/user/<user>/roles/admin
 ```
 <hr>

</details>

<details>
 <summary><b>Create Namespace</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/namespace/&lt;namespace&gt;</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - namespace - `^[a-z][a-z0-9_:-]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 201 | Namespace Created |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges |
 | 409 | Namespace Already Exists |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/namespaces/<namespace>
 ```
 <hr>

</details>

<details>
 <summary><b>Assign User to Namespace</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/user/&lt;user&gt;/namespaces/&lt;namespace&gt;/(ro|rw)</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - namespace - `^[a-z][a-z0-9_:-]*$`
 - user - `^[a-z][a-z0-9_]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | Namespace Assigned |
 | 304 | User Not Modified |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges / Permission Denied |
 | 404 | User Not Found / Namespace Not Found |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/user/<user>/namespaces/<namespace>/rw
 ```
 <hr>

</details>

<details>
 <summary><b>Create or Update Namespace Variable(s)</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>POST</code> <code><b>/v1/data/&lt;namespace&gt;[/&lt;variable&gt;]</b></code></summary>

 #### Required Roles
 - user

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - namespace - `^[a-z][a-z0-9_:-]*$`
 - variable - `^[a-z][a-z0-9_]*$`

 #### Required Data (Single Variable)
 ```json
 {
   "data": <value>
 }
 ```

 #### Required Data (Multiple Variables)
 ```json
 {
   "<variable1>": {
     "data": <value>
   },
   "<variable2>": {
     "data": <value>
   },
   ...
 }
 ```

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | Variable(s) Updated |
 | 400 | Bad Request |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges |
 | 418 | User Password Expired |

 #### Example Request (Single Variable)
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" -d '{ "data": "<value>" }' https://localhost:8443/v1/data/<namespace>/<variable>
 ```

 #### Example Request (Multiple Variables)
 ```
 curl -sS -X POST -H "X-Vault-Token: $TOKEN" -d '{ "<variable1>": { "data": "<value>" }}' https://localhost:8443/v1/data/<namespace>
 ```

</details>

<hr>

<details>
 <summary><b>Delete User</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>DELETE</code> <code><b>/v1/user/&lt;user&gt;</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - user - `^[a-z][a-z0-9_]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | User Deleted |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges / Permission Denied |
 | 404 | User Not Found |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X DELETE -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/user/<user>
 ```
 <hr>

</details>

<details>
 <summary><b>Delete User Profile</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>DELETE</code> <code><b>/v1/profile/&lt;profile&gt;</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - profile - `^[a-z][a-z0-9_]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | User Profile Deleted |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges / Permission Denied |
 | 404 | User Profile Not Found / User Profile In Use |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X DELETE -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/profile/<profile>
 ```
 <hr>

</details>

<details>
 <summary><b>Clear Expiration for UserPass User</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>DELETE</code> <code><b>/v1/user/&lt;user&gt;/chage</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - user - `^[a-z][a-z0-9_]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | User Expiry Information Updated |
 | 304 | User Not Modified |
 | 400 | Not UserPass User |
 | 403 | Insufficient Privileges |
 | 404 | User Not Found |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X DELETE -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/user/<user>/chage
 ```
 <hr>

</details>

<details>
 <summary><b>Enable User</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>DELETE</code> <code><b>/v1/user/&lt;user&gt;/disabled</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - user - `^[a-z][a-z0-9_]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | User Enanbled |
 | 304 | User Not Modified |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges |
 | 404 | User Not Found |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X DELETE -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/user/<user>/disabled
 ```
 <hr>

</details>

<details>
 <summary><b>Remove Role from User</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>DELETE</code> <code><b>/v1/user/&lt;user&gt;/roles/(admin|user)</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - user - `^[a-z][a-z0-9_]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | Role Removed |
 | 400 | Not Enough Roles Left |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges / Permission Denied |
 | 404 | User Not Found / Role Not Found |
 | 418 | User Password Expired |

 #### Example Request (Remove Admin Role)
 ```
 curl -sS -X DELETE -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/user/<user>/roles/admin
 ```
 <hr>

</details>

<details>
 <summary><b>Delete Namespace</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>DELETE</code> <code><b>/v1/namespace/&lt;namespace&gt;</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - namespace - `^[a-z][a-z0-9_:-]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | Namespace Deleted |
 | 400 | Namespace Not Empty |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges |
 | 404 | Namespace Not Found |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X DELETE -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/namespace/<namespace>
 ```
 <hr>

</details>

<details>
 <summary><b>Remove User from Namespace</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>DELETE</code> <code><b>/v1/user/&lt;user&gt;/namespaces/&lt;namespace&gt;</b></code></summary>

 #### Required Roles
 - admin

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - namespace - `^[a-z][a-z0-9_:-]*$`
 - user - `^[a-z][a-z0-9_]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | Namespace Removed |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges / Permission Denied |
 | 404 | User Not Found / Namespace Not Found |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X DELETE -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/user/<user>/namespaces/<namespace>
 ```
 <hr>

</details>

<details>
 <summary><b>Delete Namespace Variable</b><br />&nbsp;&nbsp;&nbsp;&nbsp;<code>DELETE</code> <code><b>/v1/data/&lt;namespace&gt;/&lt;variable&gt;</b></code></summary>

 #### Required Roles
 - user

 #### Required Headers
 - X-Vault-Token

 #### Valid Keys
 - namespace - `^[a-z][a-z0-9_:-]*$`
 - variable - `^[a-z][a-z0-9_]*$`

 #### Response Codes
 | Code | Response |
 | :-: | :-- |
 | 204 | Variable Deleted |
 | 401 | Not Logged In |
 | 403 | Insufficient Privileges |
 | 404 | Variable Not Found |
 | 418 | User Password Expired |

 #### Example Request
 ```
 curl -sS -X DELETE -H "X-Vault-Token: $TOKEN" https://localhost:8443/v1/data/<namespace>/<variable>
 ```

</details>

<hr>

> [!CAUTION]
> There are no guarantees the code in any branch will compile or work successfully at any given time - only release tags are guaranteed to successfully compile.
