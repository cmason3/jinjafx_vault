# CHANGELOG

### [v0.5.1] - In Development
- Removed `/whoami` public API method

### [v0.5.0] - December 22, 2026
- Major changes to the REST API to try and simplify it

### [v0.4.0] - December 17, 2026
- Updated minimum Go version to 1.27
- Migrated from `encoding/json` to `encoding/json/v2`
- Migrated from `github.com/akamensky/base58` to `internal/base58`
- Migrated from `github.com/google/uuid` to stdlib `uuid`
- Added Profiles so you don't need to define `ldap_server` and `ldap_domain` per user
- Added command line argument `-v` to enable verbose logging for TLS handshake errors
- Added command line argument `-hsts` to enable HSTS with TLS for WebUI
- Added a `version` field to the Vault to ensure backwards compatibility
- Added Hybrid PQC TLS Curve SecP384r1MLKEM1024 to TLS Curve options
- Removed old DHE based ciphers from TLS 1.2
- Changed `/expire` to `/expired` to Expire User
- We now hide "TLS handshake error" messages unless verbose logging is enabled
- We no longer allow invalid keys in JSON request payloads
- Further cosmetic enhancements to the web interface
- Upgraded golang.org/x/crypto v0.60.0 => v0.62.0
- Upgraded golang.org/x/sys v0.50.0 => v0.51.0
- Upgraded golang.org/x/term v0.48.0 => v0.49.0

### [v0.3.8] - December 9, 2026
- Upgraded bootstrap from v5.3.8 to v5.3.9
- Upgraded golang.org/x/crypto v0.58.0 => v0.60.0
- Upgraded golang.org/x/sys v0.49.0 => v0.50.0
- Upgraded golang.org/x/term v0.47.0 => v0.48.0

### [v0.3.7] - November 2, 2026
- Fixed an issue where user expiry via chage wasn't working
- Further cosmetic enhancements to the web interface
- Resetting the Vault now re-enables a disabled root account
- Added "Description" field to user struct.

### [v0.3.6] - October 29, 2026
- Updated layout of "Admin" view to use tables
- Updated layout of "User" view to use grid as opposed to flex
- Added "Logout" button to change password dialog
- Default view is now the "User" view

### [v0.3.5] - October 27, 2026
- Added a copy to clipboard button to the web interface
- Upgraded github.com/go-ldap/ldap/v3 v3.4.14 => v3.4.15
- Upgraded golang.org/x/crypto v0.57.0 => v0.58.0
- Upgraded golang.org/x/sys v0.48.0 => v0.49.0
- Upgraded golang.org/x/term v0.46.0 => v0.47.0

### [v0.3.4] - September 30, 2026
- Rewrote vault write function as it was causing vault corruption if the size of the vault decreased 
- Improved error handling of JSON errors in POST requests
- Further cosmetic enhancements to the web interface

### [v0.3.3] - September 21, 2026
- Improvements to the API Request dialogue
- Further cosmetic enhancements to the web interface

### [v0.3.2] - September 18, 2026
- Various cosmetic enhancements to the web interface
- Updated the Ansible Role with some improvements

### [v0.3.1] - September 17, 2026
- Fixed an issue where error messages were blank in the web interface
- Differentiated between Authentication Failed and Verification Failed
- Improvements to the web interface to make it usable.

### [v0.3.0] - September 16, 2026
- Removed `expires` on login response as it was pointless being an idle timeout
- Added initial support (read-only) for a web interface to manage JinjaFx Vault
- Login rate limit now applies to remote host regardless of user
- Added `debug.go` to enable debug builds to assist in development
- You can no longer remove all roles from a user
- Added support for `/v1/whoami` to API

### [v0.2.3] - September 10, 2026
- You can no longer delete a namespace unless it is empty

### [v0.2.2] - September 10, 2026
- Removed historic rate limits after successfully logging in
- Upgraded golang.org/x/crypto v0.56.0 => v0.57.0
- Upgraded golang.org/x/sys v0.47.0 => v0.48.0
- Upgraded golang.org/x/term v0.45.0 => v0.46.0

### [v0.2.1] - September 3, 2026
- Fixed an issue if `<jinjafx.vault>` doesn't exist
- Fixed a segmentation violation when calling `/v1/logout` due to a race condition

### [v0.2.0] - September 3, 2026
- Session timeout has been changed to an idle timeout (default is 15mn)
- Added command line option `-idle` to change idle timeout
- Added command line option `-rlimit` to change login rate limit (default is 3/15mn)
- Changed `/v1/chage` duration values to `hr`, `dy`, `wk`, `mh`, `yr`
- Added API method `/v1/<user>/expire` to force user password change

### v0.1.0 - September 2, 2026
- Initial release


[v0.5.1]: https://github.com/cmason3/jinjafx_vault/compare/v0.5.0...v0.5.1
[v0.5.0]: https://github.com/cmason3/jinjafx_vault/compare/v0.4.0...v0.5.0
[v0.4.0]: https://github.com/cmason3/jinjafx_vault/compare/v0.3.8...v0.4.0
[v0.3.8]: https://github.com/cmason3/jinjafx_vault/compare/v0.3.7...v0.3.8
[v0.3.7]: https://github.com/cmason3/jinjafx_vault/compare/v0.3.6...v0.3.7
[v0.3.6]: https://github.com/cmason3/jinjafx_vault/compare/v0.3.5...v0.3.6
[v0.3.5]: https://github.com/cmason3/jinjafx_vault/compare/v0.3.4...v0.3.5
[v0.3.4]: https://github.com/cmason3/jinjafx_vault/compare/v0.3.3...v0.3.4
[v0.3.3]: https://github.com/cmason3/jinjafx_vault/compare/v0.3.2...v0.3.3
[v0.3.2]: https://github.com/cmason3/jinjafx_vault/compare/v0.3.1...v0.3.2
[v0.3.1]: https://github.com/cmason3/jinjafx_vault/compare/v0.3.0...v0.3.1
[v0.3.0]: https://github.com/cmason3/jinjafx_vault/compare/v0.2.3...v0.3.0
[v0.2.3]: https://github.com/cmason3/jinjafx_vault/compare/v0.2.2...v0.2.3
[v0.2.2]: https://github.com/cmason3/jinjafx_vault/compare/v0.2.1...v0.2.2
[v0.2.1]: https://github.com/cmason3/jinjafx_vault/compare/v0.2.0...v0.2.1
[v0.2.0]: https://github.com/cmason3/jinjafx_vault/compare/v0.1.0...v0.2.0
