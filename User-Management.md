# User Management

## Roles

The portal has three user roles:

| Role | Access |
|---|---|
| **admin** | Full access to all features including destructive operations |
| **read-only** | Can view all data but cannot create, modify, or delete anything |
| **smb-only** | Can only access SMB shares; no portal UI access |

`smb-only` users exist as OS accounts for Samba authentication but cannot log into the portal web UI.

---

## Creating users

Go to **Users** tab → **+ New User** (admin only):

| Field | Description |
|---|---|
| Username | Login name (also used as the OS username for SMB) |
| Password | Portal login password (bcrypt-hashed in `config/users.json`) |
| Email | Optional; used for notifications |
| Role | `admin`, `read-only`, or `smb-only` |
| SMB Home Folder | If checked, creates a personal SMB home directory for this user |

When a user is created:
- Their portal account is saved to `config/users.json`
- An OS user account is created (`useradd -M -s /usr/sbin/nologin`)
- They are added to the `sambashare` group
- Their SMB password is set via `smbpasswd -s -a`

---

## Editing users

Click the edit icon next to any user:

- Change email, role, or password
- Enable or disable 2FA (TOTP)
- Toggle SMB Home Folder

Changing a user's password updates both the portal bcrypt hash and the Samba password.

---

## Deleting users

Click the delete icon (admin only). Deleting a user:
- Removes them from `config/users.json`
- Does **not** automatically remove the OS user account or their files

---

## User preferences

Each user's UI preferences are stored server-side in their user record:

| Preference | Description |
|---|---|
| `SelectedPool` | Last selected pool in the Pool tab |
| `SelectedTopBarPool` | Last selected pool in the capacity bar |
| `SidebarOpen` | Whether the sidebar is expanded or collapsed |

Preferences are saved via `PUT /api/prefs` and are restored across sessions and devices.

---

## Sessions

### Viewing active sessions

Go to **Users → Active Sessions** (admin only) to see all currently logged-in users:

- Username
- Session creation time
- Session token (masked)

### Killing a session

Click the ✕ next to any session to immediately invalidate it. The affected user will be redirected to the login page on their next request.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/auth/sessions` | List all active sessions |
| `DELETE` | `/api/auth/sessions/{token}` | Revoke a session |

---

## API Keys

API keys provide read-only bearer token access to the `/api/v2.0/` integration endpoints. They do not grant access to the internal `/api/` admin endpoints.

### Creating an API key

1. Go to **Settings → API Keys** (admin only)
2. Click **+ New API Key**
3. Enter a name (e.g. "Homepage widget", "Monitoring script")
4. The full key is shown **once** — copy it immediately

Key values are stored hashed in `config/config.json` and are never shown again after creation.

### Using an API key

```
Authorization: Bearer <your-api-key>
```

Include this header in every request. Keys work on all `/api/v2.0/` endpoints.

### Revoking an API key

Click the delete icon next to any key in the list. The key is immediately invalidated.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/settings/api-keys` | List all API keys (values are masked) |
| `POST` | `/api/settings/api-keys` | Generate a new key |
| `DELETE` | `/api/settings/api-keys/{id}` | Revoke a key |

---

## Two-Factor Authentication (TOTP)

See [Encryption → Two-Factor Authentication](Encryption#two-factor-authentication-totp) for setup and usage.

---

## Authentication flow

```
POST /api/auth/login
  → bcrypt password check
  → if TOTP enabled: return { totp_required: true, totp_token: "..." }
  → else: set zfsnas_session cookie

POST /api/auth/totp (if TOTP step required)
  → validate 6-digit code against TOTP secret
  → set zfsnas_session cookie
```

Sessions are stored in memory (no database). A session cleanup goroutine removes expired sessions every 15 minutes.

---

## Security notes

- Passwords are hashed with **bcrypt** (cost factor 12)
- Session cookies are `HttpOnly` and `Secure` (HTTPS only)
- All login attempts (success and failure) are written to the audit log with the client IP
- `X-Forwarded-For` and `X-Real-IP` headers are honored for client IP detection (for reverse proxy deployments)
- Failed login attempts are rate-limited per IP

---

## User API reference

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/users` | List all users |
| `POST` | `/api/users` | Create a user |
| `PUT` | `/api/users/{id}` | Update a user |
| `DELETE` | `/api/users/{id}` | Delete a user |
| `DELETE` | `/api/users/{id}/totp` | Disable TOTP for a user |
| `GET` | `/api/auth/me` | Current session info |
| `PUT` | `/api/prefs` | Save UI preferences |
| `POST` | `/api/auth/logout` | Invalidate current session |
