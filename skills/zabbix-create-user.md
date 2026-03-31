---
name: zabbix-create-user
description: Interactive wizard to create a Zabbix user with role, groups, and media
user_invocable: true
---

# Create Zabbix User

Interactive wizard for creating a new Zabbix user account.

## Steps

1. **Gather basic info** — ask the user:
   - **Username** (login name)
   - **Name** and **Surname**
   - **Password** (or generate a random secure one)
   - **Auto-login** (yes/no, default: no)

2. **Role**: Use `mcp__zabbix__role_get` with `output: ["roleid", "name", "type"]` to list available roles. Show them:

   | Role | Type |
   |------|------|
   | ... | Super admin / Admin / User / Guest |

   Ask which role to assign.

3. **User groups**: Use `mcp__zabbix__usergroup_get` with `output: ["usrgrpid", "name"]` to list groups. Let the user pick one or more. User must be in at least one group (this controls host permissions).

4. **Media (notifications)** — ask if they want to set up notification media:
   - If yes, use `mcp__zabbix__mediatype_get` to list available media types (Email, Slack, SMS, etc.)
   - Ask for the recipient address (email, phone, etc.)
   - Ask for severity filter (default: all severities)
   - Ask for active hours (default: 1-7,00:00-24:00 = always)

5. **Create the user**: Use `mcp__zabbix__user_create` with:
   - `username`, `name`, `surname`
   - `passwd`
   - `roleid`
   - `usrgrps`: array of `{"usrgrpid": "..."}`
   - `medias`: array with `mediatypeid`, `sendto`, `active`, `severity`, `period` (if configured)
   - `autologin`: 0 or 1

6. **Verify**: Use `mcp__zabbix__user_get` with the new userid to confirm creation.

7. **Present summary**:
   ```
   User created:
     Username:  jnovak
     Name:      Jan Novak
     Role:      Admin
     Groups:    Zabbix administrators, Linux team
     Media:     Email -> jan.novak@company.cz (all severities)
   ```

   If password was generated, show it once and remind the user to share it securely.
