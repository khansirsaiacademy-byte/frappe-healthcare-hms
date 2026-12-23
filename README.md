# Frappe Healthcare HMS — Coolify deployment

Self-hosted **Frappe Framework + ERPNext + Frappe Healthcare** (all `version-15`)
Hospital & Doctor Management System, packaged for a small Coolify VPS.

There is **no official pre-built `frappe/healthcare` Docker image**. This repo
builds a custom image the official way — `frappe/frappe_docker`
(`version-15` branch) `images/custom/Containerfile` with `apps.json`
(erpnext + healthcare) — but the build runs on **GitHub Actions**, not on the
VPS, and pushes to:

```
ghcr.io/khansirsaiacademy-byte/frappe-healthcare:v15
ghcr.io/khansirsaiacademy-byte/frappe-healthcare:latest
```

> Note: current `frappe_docker` takes `apps.json` as a BuildKit secret
> (`apps_json`), not the old `APPS_JSON_BASE64` build-arg. The workflow in
> `.github/workflows/build.yml` already does it the current official way.

## Stack (`docker-compose.yml`)

Adapted from official `frappe_docker` `pwd.yml` (version-15), tuned for low RAM:

| Service | Role |
|---|---|
| `configurator` | One-shot: writes `common_site_config.json` (db/redis hosts) |
| `create-site` | One-shot: creates site, installs `erpnext` then `healthcare` |
| `backend` | Gunicorn (1 worker × 2 threads) |
| `frontend` | nginx, **expose 8080** — attach the Coolify domain here |
| `websocket` | Socket.IO |
| `queue` | ONE combined worker `--queue long,default,short` |
| `scheduler` | `bench schedule` |
| `db` | MariaDB 10.6, utf8mb4, 256 MB buffer pool |
| `redis-cache` / `redis-queue` | Redis 6.2 Alpine, 96 MB maxmemory each |

Persistent volumes: `sites`, `logs`, `db-data`, `redis-cache-data`,
`redis-queue-data`. No host ports are published; only `frontend` exposes 8080
inside the Coolify network.

**RAM estimate:** ~1.8–2.8 GB steady-state with the included `mem_limit`s.
On a shared ~4 GB VPS with other apps running, check free RAM before deploy
and consider stopping unused services first. First `create-site` needs extra
temporary RAM/CPU.

## Coolify deploy steps

1. Create a **new** Coolify project, e.g. `Frappe-Healthcare-HMS`.
   Do not touch existing projects.
2. Add resource → **Docker Compose** → Public Repository:
   `https://github.com/khansirsaiacademy-byte/frappe-healthcare-hms`,
   branch `main`, compose file `/docker-compose.yml`.
3. Environment variables (see `.env.example`) — set **before first deploy**:
   - `SITE_NAME` — must exactly match the domain, e.g. `hms.khansirai.cloud`
   - `ADMIN_PASSWORD` — strong password for Frappe user `Administrator`
   - `DB_ROOT_PASSWORD` — strong MariaDB root password
4. Set the domain on the **`frontend`** service, port **8080**
   (add the DNS A record to the VPS first so Coolify shows "DNS matches").
5. Deploy and watch logs. **`create-site` takes 5–10 minutes** on first run
   (installing ERPNext + Healthcare). That is normal — do not restart it
   unless an actual traceback error appears.
6. Open `https://<SITE_NAME>` and log in as **`Administrator`** with
   `ADMIN_PASSWORD`. Complete the ERPNext setup wizard, then find Healthcare
   modules (Patient, Practitioner, Appointment, etc.) in the desk.

## Updating

Pushing a change to `apps.json` or the workflow rebuilds and republishes the
image. After a new image is published, redeploy in Coolify and run migrations
for the site (`bench --site <SITE_NAME> migrate`) before using new app code.

## Safety

- This repo is public and contains **no secrets** — only `change-me`
  placeholders. Real passwords live only in Coolify env vars.
- Back up the `sites` and `db-data` volumes before upgrades.
- Healthcare data is sensitive: keep the domain on HTTPS, use strong
  passwords, and restrict Administrator access.
