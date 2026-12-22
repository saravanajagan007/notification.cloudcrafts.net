# notification.cloudcrafts.net Workspace Rules & Guidelines

> [!IMPORTANT]
> **Mandatory Rule Compliance Directives**:
> 1. **Project Rules**: This `rules.md` file is located inside this project root (`/Users/saravanajagan/Projects/notification.cloudcrafts.net/rules.md`) and **MUST BE FOLLOWED AT ALL COSTS** by all AI assistants and developers during every session.
> 2. **Global Rules**: The master global rules file is located on pCloud Drive at `/Users/saravanajagan/global-rules.md`. Those global rules **MUST BE FOLLOWED TOO AT ALL COSTS** for UI design standards, quality assurance, security, rate limiting, remote server/database credentials, and Git sync workflows.

---

## 🚀 Project Overview & Architecture
* **Live Service**: `https://notification.cloudcrafts.net` (`go-whatsapp-web-multidevice`, Go Fiber `v3.8.0`) — migrated from `support.cloudcrafts.net` (old DNS, Nginx redirect, and SSL cert retired Dec 22, 2026).
* **Upstream Source**: [`https://github.com/aldinokemal/go-whatsapp-web-multidevice`](https://github.com/aldinokemal/go-whatsapp-web-multidevice.git) (deployed at commit `4745abe`)
* **Replaced Stack**: Chatwoot CRM and Evolution API v2 (`wa.cloudcrafts.net`) have been intentionally retired and removed from the VPS.
* **This Local Repo**: Contains the archived `wacrm` template and legacy Compose files (`docker-compose.chatwoot.yml`, `docker-compose.evolution.yml`) — do not deploy those over `/srv/apps/notification.cloudcrafts.net`.

---

## 🖥️ Server & Deployment Configuration
* **VPS Host**: `172.93.49.117`
* **SSH User**: `root`
* **App Path**: `/srv/apps/notification.cloudcrafts.net` (Docker Compose, network `srv_default`)
* **Container**: `notification-whatsapp` (service: `notification_whatsapp`, image: `notificationcloudcraftsnet-notification_whatsapp:latest`)
  * Built from `./docker/golang.Dockerfile`
  * Listens on internal port `3000`
  * Restart policy: `unless-stopped`
  * Log rotation: `json-file` (`max-size: 10m`, `max-file: 3`)
* **Environment File**: `/srv/apps/notification.cloudcrafts.net/src/.env`
* **Persistent Volumes**:
  * `./storages:/app/storages` (`whatsapp.db`, `chatstorage.db`, `ui/index.html`) — owned by `20001:20000`
  * `./statics:/app/statics` (`media/`, `qrcode/`, `senditems/`) — owned by `20001:20000`
* **Nginx Configuration**: `/srv/docker/nginx/conf.d/notification.cloudcrafts.net.conf` (old `support.cloudcrafts.net.conf` archived under `/srv/apps/nginx-backups/`)
  * Proxies `/` and `/ws` (WebSocket for live events/QR stream/call audio) to `http://notification-whatsapp:3000`
  * `client_max_body_size 100M`, `proxy_buffer_size 128k`, `proxy_buffers 8 128k`, `proxy_busy_buffers_size 256k`
* **SSL Certificate**: `/etc/letsencrypt/live/notification.cloudcrafts.net/` (valid until Mar 21, 2027)
  * Auto-renewal via `certbot.timer` with deploy hook `/etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh`
* **Daily Hot SQLite Backups**: `/usr/local/sbin/backup-notification-whatsapp.sh` → `/srv/backups/notification-whatsapp/` (14-day retention, `0600` files, `03:30 UTC` / `09:00 IST` daily via root crontab, logs at `/var/log/notification-whatsapp-backup.log`)
* **Legacy Backup**: `/srv/apps/support.cloudcrafts.net.bak` (removed Dec 19, 2026)
* **VPS Rename Completed**: Dec 22, 2026 (app dir, Compose service/container, Nginx upstream, backup script/dir/log, and crontab migrated from `support.cloudcrafts.net` / `support-whatsapp` to `notification.cloudcrafts.net` / `notification-whatsapp`)

### Key Runtime Settings (`src/.env`)
* `APP_TIMEZONE=Asia/Kolkata`
* `APP_TRUSTED_ORIGINS=https://notification.cloudcrafts.net`
* `APP_CORS_ALLOWED_ORIGINS=https://notification.cloudcrafts.net`
* `APP_UI_ENABLED=true` / `APP_UI_AUTO_UPDATE=false`
* `APP_STATICS_REQUIRE_AUTH=true` / `APP_ALLOW_UNAUTHENTICATED=false`
* `MCP_ENABLED=true` / `MCP_OAUTH_ENABLED=false`
* `CHATWOOT_ENABLED=false`
* `WHATSAPP_WEBHOOK` (currently unset)

---

## 🔑 Credentials & Access Details
* **Web Dashboard URL**: [`https://notification.cloudcrafts.net`](https://notification.cloudcrafts.net)
* **Authentication**: HTTP Basic Auth (`APP_BASIC_AUTH` in `/srv/apps/notification.cloudcrafts.net/src/.env` on the VPS — **do not commit credentials to Git**).
* **Lookup Command** (via SSH):
  ```bash
  ssh root@172.93.49.117 "grep '^APP_BASIC_AUTH=' /srv/apps/notification.cloudcrafts.net/src/.env"
  ```

---

## 🔄 Operations Quick Reference
* **Check container status**:
  ```bash
  ssh root@172.93.49.117 "docker ps --filter name=notification-whatsapp"
  ```
* **Tail logs**:
  ```bash
  ssh root@172.93.49.117 "docker logs -f --tail 100 notification-whatsapp"
  ```
* **Restart service**:
  ```bash
  ssh root@172.93.49.117 "cd /srv/apps/notification.cloudcrafts.net && docker compose restart notification_whatsapp"
  ```
* **Validate Nginx config**:
  ```bash
  ssh root@172.93.49.117 "docker exec nginx nginx -t"
  ```

---

## 🔄 Mandatory Access & Git Pull Directive
* **Automatic Git Pull On Access**: Whenever this project workspace directory is accessed by an AI assistant CLI or model, `git pull` MUST be executed immediately to fetch and integrate the latest remote changes from GitHub before performing any reads, edits, or builds.

---

## 🎨 Quality & Security Rules
* Never commit secrets, Basic Auth passwords, API keys, or webhook secrets into Git (keep them in `/srv/apps/notification.cloudcrafts.net/src/.env` on the VPS).
* Keep `APP_ALLOW_UNAUTHENTICATED=false` and `APP_STATICS_REQUIRE_AUTH=true` enabled in production.
* Scope `APP_TRUSTED_ORIGINS` and `APP_CORS_ALLOWED_ORIGINS` to `https://notification.cloudcrafts.net`.
* Test Nginx changes with `docker exec nginx nginx -t` before reloading.
