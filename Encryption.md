# Encryption

## ZFS Native Encryption

ZFS NAS Portal supports ZFS native AES-256-GCM encryption for pools and datasets. Encryption is handled entirely by the ZFS kernel module — the portal only manages the key lifecycle.

### How it works

- Each encrypted pool or dataset has an associated **raw key file** stored in `config/keys/`
- At startup, the portal automatically loads keys for all encrypted pools and datasets — encrypted volumes mount without manual intervention after a reboot
- The ZFS kernel module handles all encryption/decryption transparently

### Creating an encrypted pool

1. Go to **Pool** tab → **Create Pool**
2. Enable the **Encryption** toggle in the Create Pool modal
3. Choose or generate a key

### Creating an encrypted dataset

1. Go to **Datasets** → **Create Dataset**
2. Expand the **Advanced Security** section
3. Enable **Encryption** and select or generate a key

### Lock icons

Throughout the UI, a padlock icon identifies encrypted pools and datasets:
- Pool tab: pool header shows a lock
- Dataset list: lock icon next to encrypted dataset names

### Locking and unlocking datasets

Click the **⋮** (three dots) menu on any encrypted dataset to access:

| Action | Description |
|---|---|
| 🔒 **Lock Dataset** | Unmounts the dataset and unloads its key. All data becomes inaccessible until unlocked. |
| 🔓 **Unlock Dataset** | Loads the key and mounts the dataset, making data accessible again. |

**Locking notes:**
- The portal checks for active SMB/NFS clients before locking. If connections are open, you are warned and can choose to force-disconnect clients.
- Locking a dataset that has child datasets will lock those too.

**Unlocking notes:**
- If the dataset uses a **stored key** (managed by the portal), unlocking is one click — the portal loads the key automatically.
- If the dataset uses a **passphrase** (`keylocation=prompt`), a prompt appears to enter the passphrase.

---

## Key Management

Go to **Settings → Key Management** to manage encryption keys.

### Operations

| Operation | Description |
|---|---|
| **Generate** | Creates a new random key file |
| **Import** | Upload a key file from your local machine (supports TrueNAS export format) |
| **Export** | Download a key file to your local machine (keep this safe!) |
| **Delete** | Remove a key file (only if no pool/dataset is currently using it) |

### Key usage

The key list shows a badge next to each key indicating which pool or dataset it is assigned to.

### TrueNAS compatibility

Key files are compatible with TrueNAS:
- Export a key from TrueNAS and import it here to migrate an encrypted pool
- Export a key from here and import it into TrueNAS

---

## Two-Factor Authentication (TOTP)

The portal supports time-based one-time passwords (TOTP / RFC 6238) for all user accounts. The QR code is rendered in the browser — the TOTP secret never leaves your server.

### Enabling 2FA

1. Go to your **Profile** (user menu) → **Two-Factor Authentication**
2. Click **Enable 2FA**
3. A QR code is displayed — scan it with an authenticator app (Google Authenticator, Authy, Bitwarden, etc.)
4. Enter the 6-digit code from your app to confirm enrollment
5. 2FA is now active for your account

### Login flow with 2FA

When 2FA is enabled on your account:
1. Enter your username and password as usual
2. A second screen asks for your 6-digit TOTP code
3. Enter the current code from your authenticator app

The code prompt expires after 5 minutes — if it expires, start login again from step 1.

### Disabling 2FA

- **Own account:** Profile → Two-Factor Authentication → Disable
- **Another user (admin only):** Users tab → **⋮** menu → Edit user → Disable 2FA

---

## Security considerations

| Aspect | Detail |
|---|---|
| Key storage | Key files in `config/keys/`; readable only by the `zfsnas` OS user |
| Key format | Raw 256-bit binary (compatible with ZFS `keyformat=raw`) |
| Key in transit | Keys are never sent to the browser; only metadata (name, usage) is shown |
| TOTP secret | Stored in the portal's user database; accessible only to the service user |
| Downgrade | ZFS encryption cannot be disabled on an existing dataset; create a new unencrypted dataset and copy the data |
