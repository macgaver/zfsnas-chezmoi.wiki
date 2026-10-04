The **Settings** page groups portal configuration into tabs: **General**, **Users** (see [User Management](User-Management)), **Notifications**, **Security**, and **Virtualization** (see [Virtualization Overview](Virtualization-Overview)).

## General

![Settings — General](images/settings.png)

| Setting | Description |
|---|---|
| **Port** | HTTPS port (default 8443); requires a portal restart |
| **Storage unit** | `GB` (SI, base 1000) or `GiB` (binary, base 1024) |
| **Server Timezone** | System timezone |
| **Server Name** | The machine's hostname (also updates `/etc/hosts`). On hardened sudoers, re-apply the hardening once after upgrading so the portal is allowed to write the new name |
| **SSH access** | *USB appliance only:* set the root password and/or an authorized public key; root SSH is locked until you do |
| **InterLink** | Accept incoming connections / manage peers — see [InterLink](InterLink) |
| **Key Management** | ZFS encryption keys — see [Encryption](Encryption) |
| **Certificates** | TLS certificate management (below) |
| **API Keys** | Bearer tokens for integrations — see [User Management](User-Management#api-keys) |

## Themes

The theme picker (sun/moon icon, top-right) offers Dark, Light, Auto, and several personality themes (Tron, Matrix, Ghost in the Shell, Dusk, Dawn, …). Your choice is stored per user and follows you across [InterLink](InterLink) servers.

## Notifications (alerts)

![Settings — Notifications](images/settings-notifications.png)

Six independent alert targets, each with its own event subscriptions — enable any combination:

| Target | Protocol | Key settings |
|---|---|---|
| **Email** | SMTP | Host, port, credentials, from/to, TLS mode |
| **ntfy** | HTTP push | Server URL, topic, optional token |
| **Gotify** | HTTP push | Server URL, app token |
| **Pushover** | HTTP push | API token, user key |
| **Syslog** | RFC 5424 | Network or local syslog daemon |
| **In-portal** | WebSocket | Toast notifications in the browser, no config |

Events include pool problems/recoveries, disk problems, failed logins, snapshot/backup schedule failures, scrub results, UPS events, and more. Each target has a **Test** button.

### Configuring a target

1. **Settings → Notifications** → select the target tab
2. Toggle **Enabled**, fill in connection details
3. Tick the events you want, **Save**, then **Test**

## Certificates

**Settings → Certificates** manages TLS:

| Operation | Description |
|---|---|
| Upload | Import a cert/key pair (PEM) |
| Activate | Switch the active certificate (restart banner shown) |
| Export / Delete | Download or remove stored certs (the built-in self-signed cert can't be deleted) |

To use Let's Encrypt: copy `fullchain.pem`/`privkey.pem` into `config/certs/`, then **Activate** and restart. See [Security](Security#tls--https).

## Power menu

The **Power** button on the **Platform** page offers **Restart Portal**, **Reboot Server** and **Shutdown** — admin-only, audit-logged. On the [USB Appliance](USB-Appliance), reboot and shutdown are refused while an appliance image is being written.

## Audit log

Every significant action — logins, storage changes, share changes, user changes, power actions, file-browser chown/chmod — is written to `config/audit.log` (append-only JSON lines). The Audit view supports filtering by user, action, and date range. The portal never truncates it; back it up separately for long-term retention.
