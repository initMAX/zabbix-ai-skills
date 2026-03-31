---
name: zabbix-audit-security
description: Security audit of Zabbix configuration - users, permissions, encryption, macros, scripts
user_invocable: true
---

# Zabbix Security Audit

Comprehensive security review of the Zabbix instance configuration.

## Steps

### 1. Authentication settings

Use `mcp__zabbix__authentication_get` to check:
- Is MFA enabled? (flag if disabled)
- Password complexity requirements (min length, must contain uppercase/numbers/special chars)
- Login attempt limits and lockout duration
- LDAP/SAML configuration (if used)
- Is internal authentication allowed alongside external? (potential bypass)

### 2. User accounts

Use `mcp__zabbix__user_get` with `selectMedias: "extend"`, `selectUsrgrps: "extend"`, `selectRole: "extend"`, `output: "extend"`.

Check for:
- **Super Admin accounts**: list all — are there too many? (flag if > 3)
- **Default admin user**: is the default "Admin" account still active with username "Admin"?
- **Users without MFA**: flag users who haven't enrolled TOTP
- **Users who never logged in**: `attempt_clock = 0` — orphaned accounts?
- **Blocked users**: list users currently blocked from failed login attempts
- **Users with autologin enabled**: flag as security risk
- **Guest access**: is the guest group enabled? (should be disabled in production)

### 3. User groups & permissions

Use `mcp__zabbix__usergroup_get` with `selectRights: "extend"`, `selectTagBasedPermissions: "extend"`, `selectUsers: ["username"]`.

Check for:
- Groups with **read-write access to all host groups** — overly permissive?
- Groups with **no members** — orphaned groups
- **Disabled groups**: list them
- Users in multiple groups with conflicting permission levels
- Frontend access settings per group (default, internal, LDAP, disabled)

### 4. Macros with secrets

Use `mcp__zabbix__usermacro_get` with `globalmacro: true` for global macros.
Use `mcp__zabbix__usermacro_get` without globalmacro for host-level macros.

Check for:
- Macros that look like they contain secrets (passwords, tokens, keys) but are **NOT** of type "Secret" (type 1) or "Vault" (type 2) — they're stored in plaintext!
- Pattern match macro names: `*PASS*`, `*TOKEN*`, `*KEY*`, `*SECRET*`, `*AUTH*`, `*CREDENTIAL*`, `*API*`
- Flag any match where `type != 1 AND type != 2`

### 5. Global scripts

Use `mcp__zabbix__script_get` with `output: "extend"`.

Check for:
- Scripts running as **root** (`execute_on: 1` with no user restriction)
- Scripts with `enableConfirmation: false` — can be executed without user confirmation
- Scripts accessible to all user groups (`groupid: 0`)
- Script content containing dangerous commands (rm, dd, shutdown, reboot, curl|bash, wget|sh)
- Custom scripts vs built-in — flag custom ones for review

### 6. Media types & notification security

Use `mcp__zabbix__mediatype_get` with `output: "extend"`.

Check for:
- Webhook media types with hardcoded credentials in parameters
- SMTP without TLS/SSL (`smtp_security: 0`)
- SMTP with authentication but password visible
- Media types that send data to external URLs — review endpoints

### 7. Autoregistration

Use `mcp__zabbix__autoregistration_get`.

Check for:
- Is autoregistration enabled? If yes:
  - Is a PSK key configured for autoregistration? (flag if no encryption)
  - What TLS accept settings are configured?
- Autoregistration without encryption = any agent can register itself

### 8. Network discovery rules

Use `mcp__zabbix__drule_get` with `selectDChecks: "extend"`.

Check for:
- Discovery rules scanning wide IP ranges (large subnets)
- Discovery without any action filter — auto-adding everything found?
- SNMP checks using community string "public" (default, insecure)

### 9. API tokens

Use `mcp__zabbix__token_get` with `output: "extend"`, `selectUser: ["username"]`.

Check for:
- Tokens with no expiry (`expires_at: 0`) — should have expiration
- Tokens for Super Admin users — high privilege tokens
- Tokens that haven't been used recently but are still active
- High number of active tokens per user

### 10. Proxy security

Use `mcp__zabbix__proxy_get` with `output: "extend"`.

Check for:
- Proxies without encryption (`tls_connect: 1` = unencrypted)
- Proxies without PSK or certificate configured
- Proxies with outdated versions compared to server

### 11. Connector / External integrations

Use `mcp__zabbix__connector_get` with `output: "extend"`.

Check for:
- Connectors sending data to external URLs — review destinations
- Connectors without TLS verification
- Credentials exposed in connector configuration

## Report

Present findings grouped by risk level:

### CRITICAL
Issues that should be fixed immediately (e.g., default admin account, plaintext passwords, no auth on autoregistration, guest access enabled).

### HIGH
Issues that pose significant risk (e.g., too many super admins, scripts running as root, no MFA, tokens without expiry).

### MEDIUM
Issues worth addressing (e.g., wide discovery rules, SMTP without TLS, unused accounts).

### LOW / INFO
Recommendations for hardening (e.g., enable stricter password policy, review macro types, audit external integrations).

### Summary table

| Category | Critical | High | Medium | Low |
|----------|----------|------|--------|-----|
| Authentication | | | | |
| Users & Permissions | | | | |
| Secrets & Macros | | | | |
| Scripts | | | | |
| Network & Proxies | | | | |
| API & Integrations | | | | |
| **Total** | | | | |

End with top 5 recommended actions ordered by risk reduction impact.
