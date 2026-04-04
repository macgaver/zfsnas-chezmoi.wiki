# User Management

## Roles

The portal has four user roles:

| Role | Access |
|---|---|
| **admin** | Full access to all features including destructive operations |
| **standard** | Configurable access controlled by 11 individual permission flags (v6.4.4+) |
| **read-only** | Can view all data but cannot create, modify, or delete anything |
| **smb-only** | SMB authentication only; cannot log into the portal web UI |

`smb-only` users exist as OS accounts for Samba authentication but have no portal access.

---

## Standard role permissions

When creating or editing a **standard** user, you can toggle each permission individually:

| Permission | What it grants |
|---|---|
| Terminal | Access to the web terminal |
| Review sudoers | View the Sudoers Hardening diff page |
| Browse files | Use the File Browser on datasets and shares |
| Manage pools & datasets | Create, edit, and delete pools and datasets |
| Manage SMB | Create and manage SMB shares |
| Manage NFS | Create and manage NFS exports |
| Manage iSCSI | Create and manage iSCSI targets |
| Manage protection | Configure encryption and key management |
| Manage snapshots | Create, restore, clone, and delete snapshots |
| Edit settings | Change portal settings (alerts, certificates, etc.) |
| Manage InterLink | Configure InterLink replication peers |

The Users table shows a capability badge listing the enabled permissions for each standard user.

---

## Creating users

Go to **Users** tab → **+ New User** (admin only):

| Field | Description |
|---|---|
| Username | Login name (also used as the OS username for SMB) |
| Password | Portal login password |
| Email | Optional; used for notifications |
| Role | `admin`, `standard`, `read-only`, or `smb-only` |
| SMB Home Folder | If checked, creates a personal SMB home directory for this user |
| Permissions | (Standard role only) Enable the permissions you want to grant |

When a user is created:
- Their portal account is saved to `config/users.json`
- An OS user account is created
- They are added to the `sambashare` group
- Their SMB password is set automatically

---

## Editing users

Click the **⋮** (three dots) menu next to any user and select **Edit**:

- Change email, role, or password
- Enable or disable 2FA (TOTP)
- Toggle SMB Home Folder
- Adjust standard role permissions

Changing a user's password updates both the portal login and the Samba password.

---

## Deleting users

Click the **⋮** menu and select **Delete** (admin only). The user is removed from the portal and their Samba access is revoked.

---

## Sessions

### Viewing active sessions

Go to **Users → Active Sessions** (admin only) to see all currently logged-in users:

- Username
- Session creation time

### Ending a session

Click the ✕ next to any session to immediately invalidate it. The affected user will be redirected to the login page on their next request.

---

## API Keys

API keys provide read-only bearer token access to the integration endpoints used by tools like the [Homepage widget](Administration#homepagedev-integration).

### Creating an API key

1. Go to **Settings → API Keys** (admin only)
2. Click **+ New API Key**
3. Enter a name (e.g. "Homepage widget", "Monitoring script")
4. The full key is shown **once** — copy it immediately

Key values are stored hashed and are never shown again after creation.

### Using an API key

Include this header in every request:

```
Authorization: Bearer <your-api-key>
```

### Revoking an API key

Click the delete icon next to any key in the list. The key is immediately invalidated.

---

## Two-Factor Authentication (TOTP)

See [Encryption → Two-Factor Authentication](Encryption#two-factor-authentication-totp) for setup and usage.

---

## Security notes

- Passwords are hashed with **bcrypt**
- Session cookies are `HttpOnly` and `Secure` (HTTPS only)
- All login attempts (success and failure) are written to the audit log with the client IP
- Failed login attempts are rate-limited per IP
