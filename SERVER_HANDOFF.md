# ThinkClock Server — Configuration Handoff Document

**Prepared:** 2026-04-30  
**Author:** Priyanka  
**Server:** `api.thinkclock.com`  
**Public IP:** `150.242.200.77`

---

## 1. SSH Access

```bash
ssh -i thinkclock-server.pem root@api.thinkclock.com -p 17822
```

- **Port:** 17822 (non-standard — firewall must allow this port)
- **Key file:** `thinkclock-server.pem` (keep this secure, never commit to git)
- **User:** `root`

---

## 2. Server Specs

| Property | Value |
|---|---|
| OS | Ubuntu 22.04.1 LTS (Jammy Jellyfish) |
| Hostname | 2uo7eg8s04 |
| CPU | AMD EPYC 7K62 — 8 vCPUs allocated |
| RAM | 15 GB total (~3.7 GB used, 11 GB available) |
| Swap | 2 GB file (`/swap.img`) — currently 88% used |
| Disk | 394 GB total, 195 GB used (52%) at `/dev/sda2` |
| Uptime | ~69 days at time of writing |
| Virtualisation | VMware (open-vm-tools running) |

> **Warning:** Swap is almost full (88%). If the server starts behaving slowly or OOM-killing processes, this is the first thing to check. Consider adding more RAM or reducing memory pressure.

---

## 3. Core Services

All services are managed by `systemd`. Use `systemctl status <service>` to check any of them.

| Service | Purpose | Port(s) |
|---|---|---|
| `nginx` | Web server / reverse proxy | 80, 443 |
| `docker` | Container runtime | — |
| `pm2-root` | Node.js process manager | — |
| `mongod` | MongoDB database | 8707 (localhost + public IP) |
| `mysql` | MySQL database | 3306 (localhost only) |
| `minio` | S3-compatible object storage | 9000 (API), 9001 (admin console) |
| `php8.1-fpm` | PHP FastCGI | (unix socket) |
| `ssh` | Remote access | 17822 |

### Common systemctl commands

```bash
systemctl status nginx
systemctl reload nginx        # reload config without dropping connections
systemctl restart docker
journalctl -u mongod -n 100   # view last 100 log lines for a service
```

---

## 4. Docker Containers

### Running Containers

| Container Name | Image | Host Port | Internal Port | Purpose |
|---|---|---|---|---|
| `celloop_v2.01.01` | celloop_service_v2.01.01 | 3011 | 8000 | Celloop API v2 |
| `lico_v2.01.01` | lico_service_v2.01.01 | 3012 | 8000 | Lico API v2 |
| `minimines_v1.2.03` | minimines_service_v1.2.03 | 3013 | 8000 | Minimines API |
| `temp_v1.1.03` | temp_service_v1.1.02 | 3009 | 8000 | Temp/opt API |
| `nginx-admin-nginx-admin-1` | nginx-admin-nginx-admin | 9080 | 9080 | Nginx admin panel |
| `soh-api-lico` | soh-api-service:lico | 3008 | 8000 | SOH API (Lico) |
| `soh-api` | soh-api-service:latest | 3007 | 8000 | SOH API (main) |
| `ecm-dashboard` | ecm-dashboard | 8070 | 8070 | ECM Streamlit dashboard |
| `busy_germain` | battery-dashboard | 8050, 8060 | 8050, 8060 | Battery analysis dashboard |
| `dashboardforica-container` | dashboardforica-image | 9105 | 8080 | Forica dashboard |
| `flask-container` | flask-backend | 8000 | 5000 | Main Flask backend API |

### Stopped/Exited Containers

| Container Name | Last Status |
|---|---|
| `celloop_v1.2.03` | Exited 10 days ago |
| `api-servicev1` | Exited 7 weeks ago |

### Common Docker Commands

```bash
docker ps                          # list running containers
docker ps -a                       # list all containers including stopped
docker logs -f celloop_v2.01.01    # follow logs for a container
docker restart soh-api             # restart a container
docker exec -it soh-api bash       # open shell inside container
docker images                      # list all images
docker system prune                # clean up unused images/containers (careful!)
```

### Docker Compose Files (Source)

Service source directories are under `/root/server/` and `/var/www/html/shubhi/`:

```
/root/server/backend/               ← main backend (Flask)
/root/server/flashtest-backend/
/root/nginx-admin/                  ← nginx admin panel (Python)
/var/www/html/shubhi/              ← service versions managed by Shubhi
```

Each service directory contains a `docker-compose.yml`. To redeploy a service:

```bash
cd /root/server/backend
docker-compose down
docker-compose up -d --build
```

---

## 5. PM2 (Node.js Process Manager)

One Node.js process is managed via PM2:

| PM2 ID | Name | Port | Status |
|---|---|---|---|
| 0 | index | 3976 | online |

This process powers `api.batteryhealthcheck.thinkclock.com`.

```bash
pm2 list                   # list all processes
pm2 logs index             # stream logs
pm2 restart index          # restart
pm2 save                   # save current process list (survives reboot)
pm2 startup                # print command to enable autostart
```

The PM2 service is registered as `pm2-root.service` in systemd, so it auto-starts on boot.

---

## 6. Nginx — Virtual Hosts & Routing

Nginx config lives in `/etc/nginx/sites-enabled/`. All sites use HTTPS (443) with Let's Encrypt certificates. HTTP (80) redirects to HTTPS automatically.

### Domain → Backend Mapping

| Domain | Backend / Path | Notes |
|---|---|---|
| `scope.thinkclock.com` | Static: `/var/www/html/thinkClockFrontend/dist` | Production frontend |
| `api.thinkclock.com` | `localhost:8000` (flask-container) | Main API, 300s timeouts |
| `dev1.thinkclock.com` | `localhost:3008` (soh-api-lico) | Dev environment 1 |
| `dev2.thinkclock.com` | Multi-path (see below) | Dev environment 2 |
| `dev1.scope.thinkclock.com` | Static: `/var/www/html/priya` | Priya's frontend dev |
| `dev2.scope.thinkclock.com` | Static: `/var/www/html/shubhi/thinkClockFrontend/dist` | Shubhi's frontend dev |
| `analysis-x.thinkclock.com` | `localhost:8050` (battery dashboard) | Analysis dashboard |
| `analysis.thinkclock.com` | `localhost:9105` (forica dashboard) | Forica dashboard |
| `api.batteryhealthcheck.thinkclock.com` | `localhost:3976` (PM2 Node app) | Battery health API |
| `dev3x89c.thinkclock.com` | `localhost:9080` (nginx-admin) | Nginx admin tool |
| `s3.thinkclock.com` | `localhost:9000` (MinIO) | S3 object storage API |
| `s3admin.thinkclock.com` | `localhost:9001` (MinIO admin) | MinIO web console |
| `apidev.thinkclock.com` | `localhost:8000` | Dev API (same as api) |

### dev2.thinkclock.com — Multi-Path Routing

| Path | Backend |
|---|---|
| `/` | `localhost:3007` — soh-api (main) |
| `/new1/` | `localhost:3008` — soh-api-lico |
| `/optv1/` | `localhost:3009` — temp API |
| `/celloop/` | `localhost:3011` — celloop v2 |
| `/lico/` | `localhost:3012` — lico v2 |
| `/minimines/` | `localhost:3013` — minimines |

### analysis-x.thinkclock.com — Sub-path Routing

| Path | Backend |
|---|---|
| `/` | `localhost:8050` — main battery dashboard |
| `/thermal/` | `localhost:8060` — thermal dashboard |
| `/ecm/` | `localhost:8070` — ECM dashboard |

### Nginx Admin Commands

```bash
nginx -t                    # test config for syntax errors (always run before reload)
systemctl reload nginx      # apply config changes without downtime
systemctl restart nginx     # full restart (brief downtime)
cat /var/log/nginx/access.log
cat /var/log/nginx/error.log
```

Config files: `/etc/nginx/sites-enabled/`  
To add a new site: create config in `/etc/nginx/sites-available/`, symlink to `sites-enabled/`, then `nginx -t && systemctl reload nginx`.

---

## 7. SSL Certificates (Let's Encrypt)

Certificates are managed by Certbot and auto-renewed via cron.

```bash
ls /etc/letsencrypt/live/          # list all domains with certs
certbot renew --dry-run            # test renewal without actually renewing
certbot certificates               # show cert status and expiry dates
```

**Domains with certificates:**

- `scope.thinkclock.com` (also covers `api.thinkclock.com`, `api.batteryhealthcheck.thinkclock.com`, `s3.thinkclock.com`, `s3admin.thinkclock.com`, `apidev.thinkclock.com`)
- `thinkclock.com`
- `analysis.thinkclock.com`
- `analysis-x.thinkclock.com`
- `dev1.scope.thinkclock.com`
- `dev1.thinkclock.com`
- `dev2.scope.thinkclock.com`
- `dev2.thinkclock.com`
- `dev3x89c.thinkclock.com`

> If a certificate expires, Nginx will serve errors on HTTPS. Run `certbot renew` to fix it.

---

## 8. Databases

### MongoDB

- **Port:** 8707
- **Bind:** localhost (`127.0.0.1`) and public IP (`150.242.200.77`)
- **Data directory:** `/var/lib/mongodb`
- **Config:** `/etc/mongod.conf`

```bash
mongosh --port 8707           # connect to MongoDB shell
systemctl status mongod
journalctl -u mongod -n 50
```

> MongoDB is accessible externally on port 8707 (firewall-permitting). Ensure proper auth is configured.

### MySQL

- **Port:** 3306 (localhost only), 33060 (MySQL X Protocol)
- **Config:** `/etc/mysql/`

```bash
mysql -u root -p              # connect
systemctl status mysql
```

---

## 9. MinIO (Object Storage)

MinIO provides S3-compatible storage.

- **S3 API:** `https://s3.thinkclock.com` → `localhost:9000`
- **Admin Console:** `https://s3admin.thinkclock.com` → `localhost:9001`
- **Config file:** `/etc/default/minio`
- **Binary:** `/usr/local/bin/minio`

```bash
systemctl status minio
journalctl -u minio -n 50
```

---

## 10. Web Root Directories

| Path | Used For |
|---|---|
| `/var/www/html/thinkClockFrontend/dist` | Production frontend (`scope.thinkclock.com`) |
| `/var/www/html/priya` | Priya's dev frontend (`dev1.scope.thinkclock.com`) |
| `/var/www/html/shubhi/thinkClockFrontend/dist` | Shubhi's dev frontend (`dev2.scope.thinkclock.com`) |
| `/var/www/html/shubhi/` | Shubhi's service version directories |

---

## 11. Port Reference

| Port | Process | Accessible From |
|---|---|---|
| 80 | Nginx (HTTP → redirect to HTTPS) | Public |
| 443 | Nginx (HTTPS) | Public |
| 3007 | Docker: soh-api | Nginx proxy |
| 3008 | Docker: soh-api-lico | Nginx proxy |
| 3009 | Docker: temp API | Nginx proxy |
| 3011 | Docker: celloop v2 | Nginx proxy |
| 3012 | Docker: lico v2 | Nginx proxy |
| 3013 | Docker: minimines | Nginx proxy |
| 3306 | MySQL | Localhost only |
| 3976 | Node.js (PM2: index) | Nginx proxy |
| 8000 | Docker: flask-backend | Nginx proxy |
| 8050 | Docker: battery-dashboard (main) | Nginx proxy |
| 8060 | Docker: battery-dashboard (thermal) | Nginx proxy |
| 8070 | Docker: ecm-dashboard | Nginx proxy |
| 8707 | MongoDB | Localhost + public IP |
| 9000 | MinIO S3 API | Nginx proxy |
| 9001 | MinIO Admin | Nginx proxy |
| 9080 | Docker: nginx-admin | Nginx proxy |
| 9105 | Docker: dashboardforica | Nginx proxy |
| 17822 | SSH | Public |
| 33060 | MySQL X Protocol | Localhost only |

---

## 12. Things to Watch Out For

1. **Swap is nearly full (88%).** The server may be memory-constrained. Monitor with `free -h` and `htop`.

2. **Lots of dangling Docker images.** Over 40 untagged images consuming significant disk space. Run `docker image prune` periodically (verify no needed images are untagged first).

3. **MongoDB is externally accessible** on port 8707 at the public IP. Ensure authentication is enforced.

4. **SSH is on port 17822** — not 22. Don't forget this when configuring firewall rules or providing access to others.

5. **Two users logged in** at time of writing — check with `who` or `w` if you notice unexpected activity.

6. **`scope.thinkclock.com` SSL cert is a wildcard/SAN** used by multiple domains. If it expires, several domains go down at once.

7. **Disk at 52% used.** Docker images and logs can grow. Monitor with `df -h` and run `docker system prune` when safe.

---

## 13. Quick Troubleshooting

### A domain returns 502 Bad Gateway
The backend container or process for that domain is down.
1. Find which port it uses from the table in section 6.
2. `docker ps` — check if the container is running.
3. If stopped: `docker start <container-name>` or `docker-compose up -d` from the service directory.

### Nginx config change not taking effect
```bash
nginx -t              # always test first
systemctl reload nginx
```

### A Docker container keeps crashing
```bash
docker logs --tail 100 <container-name>
docker inspect <container-name>
```

### Server is slow
```bash
htop                  # CPU and memory usage
free -h               # check swap
df -h                 # check disk
docker stats          # container resource usage
```

### SSL certificate expired
```bash
certbot renew
systemctl reload nginx
```

---

## 14. Key File Locations Summary

| File / Directory | Purpose |
|---|---|
| `/etc/nginx/sites-enabled/` | Nginx virtual host configs |
| `/etc/nginx/nginx.conf` | Nginx main config |
| `/var/log/nginx/` | Nginx access and error logs |
| `/etc/letsencrypt/live/` | SSL certificates |
| `/etc/mongod.conf` | MongoDB config |
| `/etc/default/minio` | MinIO environment config |
| `/root/server/` | Application source/deploy directories |
| `/root/nginx-admin/` | Nginx admin panel app |
| `/var/www/html/` | Frontend static files |
| `/var/lib/mongodb/` | MongoDB data |
| `/swap.img` | Swap file |
