# Encryption

## ZFS Native Encryption

ZFS NAS Portal supports ZFS native AES-256-GCM encryption for pools and datasets. Encryption is handled entirely by the ZFS kernel module — the portal only manages the key lifecycle.

### How it works

- Each encrypted pool or dataset has an associated **raw key file** (256-bit random bytes)
- Key files are stored in `config/keys/` with restricted permissions
- At startup, the portal automatically calls `zfs load-key` for every encrypted pool/dataset whose key is present in the keystore — encrypted volumes mount without manual intervention
- The ZFS kernel module handles all encryption/decryption transparently

### Creating an encrypted pool

1. Go to **Pool** tab → **Create Pool**
2. Enable the **Encryption** toggle in the Create Pool modal
3. Choose or generate a key

The portal calls `zpool create -O encryption=aes-256-gcm -O keyformat=raw -O keylocation=file:///... <name> <vdev>`.

### Creating an encrypted dataset

1. Go to **Datasets** → **Create Dataset**
2. Expand the **Advanced Security** section
3. Enable **Encryption** and select or generate a key

### Lock icons

Throughout the UI, a padlock icon (🔒) identifies encrypted pools and datasets:
- Pool tab: pool header shows a lock
- Dataset list: lock icon next to encrypted dataset names
- Snapshot list: inherited encryption is indicated

### Key auto-load at startup

When the portal starts, it iterates over all pools and datasets and calls `zfs load-key` for any that are:
1. Encrypted (`encryption != off`)
2. Have a key file in `config/keys/`
3. Are not already unlocked (`keystatus == unavailable`)

This means encrypted volumes are always available after a server reboot without manual intervention.

### Manually loading/unloading keys

| Operation | API endpoint | Description |
|---|---|---|
| Load key | `POST /api/pool/load-key` | Mount an encrypted pool/dataset |
| Unload key | `POST /api/pool/unload-key` | Unmount and lock an encrypted pool/dataset |

---

## Key Management

Go to **Settings → Key Management** to manage encryption keys.

### Operations

| Operation | Description |
|---|---|
| **Generate** | Creates a new 256-bit random key file in `config/keys/` |
| **Import** | Upload a key file from your local machine (supports TrueNAS export format) |
| **Export** | Download a key file to your local machine |
| **Delete** | Remove a key file from the keystore (only if no pool/dataset is using it) |

### Key usage

`GET /api/encryption/keys/usage` returns a mapping of which key is assigned to which pool or dataset. The UI shows this as a badge next to each key in the list.

### TrueNAS compatibility

The key export format is compatible with TrueNAS key exports. You can:
- Export a key from TrueNAS and import it here to migrate an encrypted pool
- Export a key from here and import it into TrueNAS

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/encryption/keys` | List all keys in the keystore |
| `POST` | `/api/encryption/keys` | Generate a new random key |
| `POST` | `/api/encryption/keys/import` | Import a key file |
| `GET` | `/api/encryption/keys/usage` | Map keys to their pools/datasets |
| `GET` | `/api/encryption/keys/{id}/export` | Export/download a key |
| `DELETE` | `/api/encryption/keys/{id}` | Delete a key |

---

## Two-Factor Authentication (TOTP)

The portal supports RFC 6238 time-based one-time passwords (TOTP) for admin and regular user accounts. The TOTP implementation is pure Go stdlib — no external library is required.

### Enabling 2FA

1. Go to your **Profile** (user menu) → **Two-Factor Authentication**
2. Click **Enable 2FA**
3. A QR code is displayed — scan it with an authenticator app (Google Authenticator, Authy, Bitwarden, etc.)
4. Enter the 6-digit code from your app to confirm enrollment
5. 2FA is now active for your account

### Login flow with 2FA

```
1. Enter username + password → POST /api/auth/login
   Server returns: { "totp_required": true, "totp_token": "<short-lived token>" }

2. Enter 6-digit TOTP code → POST /api/auth/totp
   Body: { "totp_token": "<token from step 1>", "code": "123456" }
   Server sets the session cookie
```

The short-lived half-auth token expires after 5 minutes. If it expires, the user must start from step 1.

### Disabling 2FA

- **Own account:** Profile → Two-Factor Authentication → Disable
- **Another user (admin):** Users tab → edit user → Disable 2FA

API: `DELETE /api/users/{id}/totp` (admins can reset another user's TOTP; own-account reset is also allowed via `DELETE /api/auth/totp/setup`)

### QR code

The QR code is rendered client-side using the embedded `qrcode-generator` library — no external service is called, and the TOTP secret never leaves your server.

### TOTP setup API

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/auth/totp/setup` | Generate a new TOTP secret; returns provisioning URI and QR data |
| `POST` | `/api/auth/totp/confirm` | Confirm enrollment with a valid TOTP code |
| `POST` | `/api/auth/totp` | Submit TOTP code during login (second step) |
| `DELETE` | `/api/users/{id}/totp` | Disable TOTP for a user |

---

## Security considerations

| Aspect | Detail |
|---|---|
| Key storage | Key files in `config/keys/`; readable only by the `zfsnas` OS user |
| Key format | Raw 256-bit binary (compatible with ZFS `keyformat=raw`) |
| Key in transit | Keys are never transmitted to the browser; only metadata (name, usage) is exposed via API |
| TOTP secret storage | TOTP secrets stored as Base32 strings in `config/users.json`; file is owned by `zfsnas` user |
| Downgrade | ZFS encryption cannot be disabled on an existing dataset; you must create a new unencrypted dataset and copy the data |
