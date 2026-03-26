# S3 Object Storage

## Overview

ZFS NAS Portal includes an optional S3-compatible object server backed by **MinIO**. When enabled, the portal manages the MinIO installation, configuration, IAM users, and buckets entirely from the web UI.

The S3 Buckets nav item in the Sharing section is greyed out until MinIO is installed. Once enabled, it turns green when the service is active and buckets exist, or red when the service is down but buckets exist.

---

## Prerequisites

MinIO requires two binaries:
- `minio` — the server binary (downloaded from `dl.min.io`)
- `mc` — the MinIO client CLI used for all IAM and bucket operations

The portal downloads and installs both automatically when you click **Install** in the S3 configuration popup.

> **Note:** The download requires `sudo wget` access. See [Security](Security) for the sudoers whitelist entries.

### System account

MinIO runs as a dedicated `minio-user` system account (no login shell, home at `/var/lib/minio`). The portal creates this account automatically during installation.

### Systemd service

The portal writes and enables `/etc/systemd/system/minio.service`. The service environment is read from `/etc/default/minio`.

---

## Setup

### Step 1 — Install MinIO

1. Go to **Sharing → S3 Buckets**
2. Click **Configure**
3. Click **Install MinIO** (downloads `minio` and `mc` to `/usr/local/bin/`)

### Step 2 — Configure

In the Configure popup:

| Field | Description |
|---|---|
| **Dataset** | ZFS dataset used as the MinIO data directory |
| **API port** | Port for S3 API access (default: 9000) |
| **Console port** | Port for MinIO web console (default: 9001) |
| **Root user** | Administrator username |
| **Root password** | Administrator password |
| **Region** | AWS-compatible region name (e.g. `us-east-1`) |
| **Site name** | Human-readable site name |
| **Server URL** | External URL for MinIO (used in client configurations) |
| **TLS** | Enable/disable self-signed TLS for MinIO |

Click **Apply** to write the configuration and start the service.

### Step 3 — Create S3 users and buckets

After the service starts, use the **S3 Users** and **S3 Buckets** buttons to manage access.

---

## S3 Users

S3 users are MinIO IAM users, separate from portal users.

| Operation | Description |
|---|---|
| **Create** | Create a new MinIO IAM user with an access key and secret |
| **Delete** | Remove a user (and all their access keys) |
| **Enable / Disable** | Toggle a user's access without deleting them |
| **Change password** | Update the user's secret key |

All user operations use the `mc` CLI under the `minio-user` system account.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/s3/users` | List MinIO IAM users |
| `POST` | `/api/s3/users` | Create a user |
| `DELETE` | `/api/s3/users/{name}` | Delete a user |
| `POST` | `/api/s3/users/{name}/enable` | Enable a user |
| `POST` | `/api/s3/users/{name}/disable` | Disable a user |
| `PUT` | `/api/s3/users/{name}/password` | Change a user's secret key |

---

## S3 Buckets

| Field | Description |
|---|---|
| **Name** | Bucket name (must be valid DNS label) |
| **Comment** | Optional description |
| **Versioning** | Keep previous versions of objects |
| **Object lock** | Prevent deletion or modification (WORM) |
| **Quota** | Maximum bucket size |
| **Anonymous access** | Allow public unauthenticated read/list |
| **Per-user access** | Grant specific IAM users read or read+write access via IAM policy |

### Per-user IAM policies

When you assign users to a bucket, the portal writes an IAM policy granting that user access to only that bucket. This is applied via `mc admin policy attach`.

### API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/s3/buckets` | List all S3 buckets |
| `POST` | `/api/s3/buckets` | Create a bucket |
| `PUT` | `/api/s3/buckets/{name}` | Update bucket settings |
| `DELETE` | `/api/s3/buckets/{name}` | Delete a bucket |

---

## Service management

| Operation | API |
|---|---|
| Start MinIO | `POST /api/s3/service {"action":"start"}` |
| Stop MinIO | `POST /api/s3/service {"action":"stop"}` |
| Restart MinIO | `POST /api/s3/service {"action":"restart"}` |
| Get status | `GET /api/s3/status` |
| Uninstall MinIO | `POST /api/s3/uninstall` |

### Hiding the nav item

If you install MinIO but later decide not to use it, you can hide the S3 nav item without uninstalling via the `HideNav` toggle in the Configure popup.

---

## TLS for MinIO

The portal can enable self-signed TLS for the MinIO API and console:

- Copies the portal's existing self-signed cert to `/var/lib/minio/.minio/certs/`
- MinIO serves HTTPS on the configured API and console ports
- Toggle with `EnableMinIOTLS` / `DisableMinIOTLS` actions

---

## Connecting clients

### AWS CLI

```bash
aws configure set aws_access_key_id <access-key>
aws configure set aws_secret_access_key <secret-key>

# List buckets
aws s3 ls --endpoint-url http://<server-ip>:9000

# Upload a file
aws s3 cp myfile.txt s3://my-bucket/ --endpoint-url http://<server-ip>:9000
```

### s3cmd

```ini
# ~/.s3cfg
host_base = <server-ip>:9000
host_bucket = <server-ip>:9000/%(bucket)s
access_key = <access-key>
secret_key = <secret-key>
use_https = False
```

### rclone

```ini
[myznas]
type = s3
provider = Minio
access_key_id = <access-key>
secret_access_key = <secret-key>
endpoint = http://<server-ip>:9000
```

### MinIO Client (mc)

```bash
mc alias set myznas http://<server-ip>:9000 <access-key> <secret-key>
mc ls myznas
mc cp myfile.txt myznas/my-bucket/
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| Service fails to start | Check `/var/log/syslog` for MinIO errors; verify the dataset is mounted |
| `mc` commands fail | Ensure the `minio` service is running; check the server URL in Configure |
| TLS errors | If MinIO TLS is enabled, use `https://` in client URLs and accept/trust the self-signed cert |
| Bucket access denied | Verify the IAM user is enabled and the correct policy is attached |
| Data directory permission errors | Run `sudo chown -R minio-user:minio-user <data-dir>` |
