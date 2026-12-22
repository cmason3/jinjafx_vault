# JinjaFx Vault

JinjaFx Vault is a Secrets Manager written in Go. It was written to accompany [JinjaFx](https://github.com/cmason3/jinjafx) to provide the ability to store credentials in a secure encrypted vault, with more granular access controls than Ansible Vault. It takes its inspiration from HasiCorp Vault, but with a much reduced feature set. The vault itself is encrypted using XChaCha20-Poly1305 with a cryptographically secure 32 byte random key, which provides 256-bit encryption (post-quantum secure). User credentials are stored within the vault using the Argon2id password hashing function where `t=8`, `m=32768` and `p=4`. Alongside standard user/password credentials it also supports secure LDAP to authenticate users.

JinjaFx Vault uses the concept of namespaces, which contain variables that can hold arbituary data (i.e. strings, numbers, arrays, lists, etc). Users are granted read/write or read-only access to namespaces to provide granular role based access control. All access to the vault is via a HTTP REST API, with the preference being via TLS unless you are placing a TLS based proxy in front of it (e.g. `haproxy` or `nginx`).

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

#### Create Variable "var1" in Namespace "default"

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

<table>
<tr><td><a href="#login">Login to Vault</a></td><td align="right"><code>POST /v1/login</code></td></tr>
<tr><td><a href="#login">Logout from Vault</a></td><td align="right"><code>POST /v1/logout</code></td></tr>

<tr><td><a href="#whoami">Who Am I?</a></td><td align="right"><code>GET /v1/whoami</code></td></tr>
<tr><td><a href="#get_audit">Get Audit Log</a></td><td align="right"><code>GET /v1/audit</code></td></tr>

<tr><td><a href="#get_profiles">Get User Profiles</a></td><td align="right"><code>GET /v1/profiles</code></td></tr>
<tr><td><a href="#create_ldap_profile">Create LDAP User Profile</a></td><td align="right"><code>POST /v1/profile/&lt;profile&gt;/ldap</code></td></tr>
<tr><td><a href="#update_ldap_profile">Update LDAP User Profile</a></td><td align="right"><code>POST /v1/profile/&lt;profile&gt;</code></td></tr>
<tr><td><a href="#delete_profile">Delete User Profile</a></td><td align="right"><code>DELETE /v1/profile/&lt;profile&gt;</code></td></tr>

<tr><td><a href="#get_users">Get Users</a></td><td align="right"><code>GET /v1/users</code></td></tr>
<tr><td><a href="#create_ldap_user">Create LDAP User</a></td><td align="right"><code>POST /v1/user/&lt;user&gt;/&lt;profile&gt;</code></td></tr>
<tr><td><a href="#create_userpass_user">Create UserPass User</a></td><td align="right"><code>POST /v1/user/&lt;user&gt;/userpass</code></td></tr>
<tr><td><a href="#update_ldap_user">Update LDAP User</a></td><td align="right"><code>POST /v1/user/&lt;user&gt;</code></td></tr>
<tr><td><a href="#update_userpass_user">Update UserPass User</a></td><td align="right"><code>POST /v1/user/&lt;user&gt;</code></td></tr>
<tr><td><a href="#change_userpass_password">Change UserPass Password</a></td><td align="right"><code>POST /v1/chpass</code></td></tr>
<tr><td><a href="#delete_user">Delete User</a></td><td align="right"><code>DELETE /v1/user/&lt;user&gt;</code></td></tr>

<tr><td><a href="#get_namespaces">Get Namespaces</a></td><td align="right"><code>GET /v1/namespaces</code></td></tr>
<tr><td><a href="#create_namespace">Create Namespace</a></td><td align="right"><code>POST /v1/namespace/&lt;namespace&gt;</code></td></tr>
<tr><td><a href="#assign_user_namespace">Assign/Remove User to/from Namespace</a></td><td align="right"><code>POST /v1/namespace/&lt;namespace&gt;/users</code></td></tr>
<tr><td><a href="#delete_namespace">Delete Namespace</a></td><td align="right"><code>DELETE /v1/namespace/&lt;namespace&gt;</code></td></tr>

<tr><td><a href="#get_namespace_variable">Get Namespace Variable</a></td><td align="right"><code>GET /v1/data/&lt;namespace&gt;/&lt;variable&gt;</code></td></tr>
<tr><td><a href="#get_namespace_variables">Get Namespace Variables</a></td><td align="right"><code>GET /v1/data/&lt;namespace&gt;</code></td></tr>
<tr><td><a href="#create_namespace_variable">Create/Update Namespace Variable</a></td><td align="right"><code>POST /v1/data/&lt;namespace&gt;/&lt;variable&gt;</code></td></tr>
<tr><td><a href="#create_namespace_variables">Create/Update Namespace Variables</a></td><td align="right"><code>POST /v1/data/&lt;namespace&gt;</code></td></tr>
<tr><td><a href="#delete_namespace_variable">Delete Namespace Variable</a></td><td align="right"><code>DELETE /v1/data/&lt;namespace&gt;/&lt;variable&gt;</code></td></tr>
</table>

<hr>

<a name="login"></a>
:large_orange_diamond: **Login to Vault** `POST /v1/login`

**Required Roles:**
- Admin
- User

**Request Schema:**
```json
{
  "required": ["user", "password"],
  "properties": {
    "user": { "type": "string" },
    "password": { "type": "string" }
  }
}
```

**Example Response (200 OK):**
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

**Example Response (200 OK):**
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

**Example Response (200 OK):**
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

**Example Response (200 OK):**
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

**Request Schema:**
```json
{
  "required": ["ldap_server", "ldap_domain"],
  "properties": {
    "ldap_server": { "type": "string" },
    "ldap_domain": { "type": "string" }
  }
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

**Request Schema:**
```json
{
  "minProperties": 1,
  "properties": {
    "ldap_server": { "type": "string" },
    "ldap_domain": { "type": "string" }
  }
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

**Example Response (200 OK):**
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

**Request Schema:**
```json
{
  "required": ["description", "roles"],
  "properties": {
    "description": { "type": "string" },
    "roles": { "type": "array", "items": { "type": "string", "enum": ["admin", "user"] }, "minItems": 1 }
  }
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

**Request Schema:**
```json
{
  "required": ["description", "roles", "password"],
  "properties": {
    "description": { "type": "string" },
    "roles": { "type": "array", "items": { "type": "string", "enum": ["admin", "user"] }, "minItems": 1 },
    "password": { "type": "string" },
    "expires": { "type": "string", "pattern": "^(?:[1-9][0-9]*(?:hr|dy|wk|mh|yr)|never)$" },
    "expired": { "const": true }
  }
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

**Request Schema:**
```json
{
  "minProperties": 1,
  "properties": {
    "description": { "type": "string" },
    "roles": { "type": "array", "items": { "type": "string", "enum": ["admin", "user"] }, "minItems": 1 },
    "profile": { "type": "string" },
    "disabled": { "type": "boolean" }
  }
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

<a name="update_userpass_user"></a>
:large_orange_diamond: **Update UserPass User** `POST /v1/user/<user>`

**Required Roles:**
- Admin

**Request Schema:**
```json
{
  "minProperties": 1,
  "properties": {
    "description": { "type": "string" },
    "roles": { "type": "array", "items": { "type": "string", "enum": ["admin", "user"] }, "minItems": 1 },
    "password": { "type": "string" },
    "expires": { "type": "string", "pattern": "^(?:[1-9][0-9]*(?:hr|dy|wk|mh|yr)|never)$" },
    "disabled": { "type": "boolean" },
    "expired": { "const": true }
  }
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

<a name="change_userpass_password"></a>
:large_orange_diamond: **Change UserPass Password** `POST /v1/chpass`

**Required Roles:**
- Admin
- User

**Request Schema:**
```json
{
  "required": ["old_password", "password"],
  "properties": {
    "old_password": { "type": "string" },
    "password": { "type": "string" }
  }
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | Bad Request<br />Password Verification Failed |
| 401 | Not Logged In |

<hr>

<a name="delete_user"></a>
:large_orange_diamond: **Delete User** `DELETE /v1/user/<user>`

**Required Roles:**
- Admin

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | Invalid User Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges<br />Permission Denied |
| 404 | User Not Found |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="get_namespaces"></a>
:large_orange_diamond: **Get Namespaces** `GET /v1/namespaces`

**Required Roles:**
- Admin

**Example Response (200 OK):**
```json
{
  "<namespace1>": "<permission>",
  "<namespace2>": "<permission>"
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

<a name="create_namespace"></a>
:large_orange_diamond: **Create Namespace** `POST /v1/namespace/<namespace>`

**Required Roles:**
- Admin

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | Invalid Namespace Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 409 | Namespace Already Exists |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="assign_user_namespace"></a>
:large_orange_diamond: **Assign/Remove User to/from Namespace** `POST /v1/namespace/<namespace>/users`

**Required Roles:**
- Admin

**Request Schema:**
```json
{
  "minProperties": 1,
  "properties": {
    "<user>": { "type": "string", "enum": ["rw", "ro", "none"] }
  }
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 304 | Not Modified |
| 400 | Bad Request<br />Invalid Namespace Name<br />User Not Found<br />User Not in Namespace |
| 401 | Not Logged In |
| 403 | Insufficient Privileges<br />Permission Denied |
| 404 | Namespace Not Found |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="delete_namespace"></a>
:large_orange_diamond: **Delete Namespace** `DELETE /v1/namespace/<namespace>`

**Required Roles:**
- Admin

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | Invalid Namespace Name<br />Namespace Not Empty |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 404 | Namespace Not Found |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="get_namespace_variable"></a>
:large_orange_diamond: **Get Namespace Variable** `GET /v1/data/<namespace>/<variable>`

**Required Roles:**
- User

**Example Response (200 OK):**
```json
{
  "data": <value>
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | Invalid Namespace Name<br />Invalid Namespace Variable Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 404 | Namespace Variable Not Found |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="get_namespace_variables"></a>
:large_orange_diamond: **Get Namespace Variables** `GET /v1/data/<namespace>`

**Required Roles:**
- User

**Example Response (200 OK):**
```json
{
  "<variable1>": {
    "data": <value>
  },
  "<variable2>": {
    "data": <value>
  }
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | Invalid Namespace Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="create_namespace_variable"></a>
:large_orange_diamond: **Create/Update Namespace Variable** `POST /v1/data/<namespace>/<variable>`

**Required Roles:**
- User

**Request Schema:**
```json
{
  "required": ["data"],
  "properties": {
    "data": { "type": ["string", "boolean", "number", "integer", "array", "object"] }
  }
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | Bad Request<br />Invalid Namespace Name<br />Invalid Namespace Variable Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="create_namespace_variables"></a>
:large_orange_diamond: **Create/Update Namespace Variables** `POST /v1/data/<namespace>`

**Required Roles:**
- User

**Request Schema:**
```json
{
  "minProperties": 1,
  "properties": {
    "<variable>": {
      "data": { "type": ["string", "boolean", "number", "integer", "array", "object"] }
    }
  }
}
```

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | Bad Request<br />Invalid Namespace Name<br />Invalid Namespace Variable Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 418 | User Password Expired - Password Change Required |

<hr>

<a name="delete_namespace_variable"></a>
:large_orange_diamond: **Delete Namespace Variable** `DELETE /v1/data/<namespace>/<variable>`

**Required Roles:**
- User

**Response Codes:**
| Code | Response |
| :-: | :-- |
| 200 | OK |
| 400 | Invalid Namespace Name<br />Invalid Namespace Variable Name |
| 401 | Not Logged In |
| 403 | Insufficient Privileges |
| 404 | Namespace Variable Not Found |
| 418 | User Password Expired - Password Change Required |

<hr>

> [!CAUTION]
> There are no guarantees the code in any branch will compile or work successfully at any given time - only release tags are guaranteed to successfully compile.
