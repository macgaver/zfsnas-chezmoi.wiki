> **We are evaluating alternatives to MinIO.** MinIO has been steadily less cooperative with the open-source community: its open-source server and client are now archived and their binaries are no longer published. Existing S3 installations keep working as described on this page, but **the S3 server can no longer be installed on a new system**, so its row in **Requisites → Optional Features** only appears where MinIO is already installed. We are assessing S3-compatible replacements and will document the chosen one here.

## Overview

ZNAS includes an optional S3-compatible object server backed by **MinIO**. When enabled, the portal manages the MinIO installation, configuration, IAM users, and buckets entirely from the web UI.

The **S3 Buckets** nav item appears once MinIO is installed. The nav dot turns:
- **Green** — service is active and buckets exist
- **Red** — service is down but buckets exist

---

## Prerequisites

MinIO must already be installed (see the note above). On such a system the feature shows as installed in **Requisites → Optional Features**, and the **S3 Buckets** page is available. The [USB Appliance](USB-Appliance) image ships with MinIO included.

---

## Setup

### Step 1 — Open the S3 Buckets page

Go to **Sharing → S3 Buckets** and click **Configure**.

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
| **TLS** | Enable/disable TLS for MinIO |

Click **Apply** to write the configuration and start the service.

### Step 3 — Create S3 users and buckets

After the service starts, use the **S3 Users** and **S3 Buckets** buttons to manage access.

---

## S3 Users

S3 users are MinIO IAM users, separate from portal users.

| Operation | Description |
|---|---|
| **Create** | Create a new MinIO IAM user with an access key and secret |
| **Delete** | Remove a user and all their access keys |
| **Enable / Disable** | Toggle a user's access without deleting them |
| **Change password** | Update the user's secret key |

---

## S3 Buckets

When creating a bucket, you can configure:

| Field | Description |
|---|---|
| **Name** | Bucket name (must be a valid DNS label) |
| **Comment** | Optional description |
| **Versioning** | Keep previous versions of objects |
| **Object lock** | Prevent deletion or modification (WORM) |
| **Quota** | Maximum bucket size |
| **Anonymous access** | Allow public unauthenticated read/list |
| **Per-user access** | Grant specific IAM users read or read+write access |

---

## Service management

Use the **Start**, **Stop**, and **Restart** buttons in the S3 Buckets tab to control the MinIO service.

To remove MinIO entirely, click **Uninstall** in the Configure popup. This stops the service and removes the binaries and configuration. **This cannot be undone:** since MinIO no longer publishes its binaries, the S3 server cannot be installed again afterwards.

If you want to hide the S3 nav item without uninstalling, use the **Hide nav item** toggle in the Configure popup.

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
| Service fails to start | Check system logs (`sudo journalctl -u minio`); verify the dataset is mounted and has enough free space |
| Bucket access denied | Verify the IAM user is enabled and the correct policy is attached |
| TLS certificate errors | If TLS is enabled, use `https://` in client URLs and accept/trust the self-signed cert |
| Data directory permission errors | `sudo chown -R minio-user:minio-user <data-dir>` |
