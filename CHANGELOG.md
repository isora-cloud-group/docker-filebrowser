# Changelog — Docker-Filebrowser

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.0] - 2026-12-03

### Added
- **Parameterized Compose Stack (`docker-compose.yml`):** Pinned `filebrowser/filebrowser:v2.63.23`, added `restart: unless-stopped`, native `/healthcheck.sh`, and `json-file` log rotation (`LOG_MAX_SIZE`, `LOG_MAX_FILE`).
- **Environment Contract (`.env.example` & `.gitignore`):** Added predefined defaults (`TZ=UTC`, `FB_BIND_IP=127.0.0.1`, empty `FB_PORT` defaulting to `8080`, `FB_BASE_URL`, `FB_NOAUTH=false`).
- **ICG Documentation Suite:** Added `README.md`, `docs/MANUAL_DE_USO.md`, `SECURITY.md`, `CHANGELOG.md`, and Apache-2.0 `LICENSE`.

### Fixed
- **Port Collision Prevention:** Removed blind `env_file: .env` injection so host `FB_PORT` no longer overrides File Browser's internal port `80`.
- **Database Mount Safety:** Changed database volume from single-file mount to directory mount (`FB_DB_DIR=./database:/database`) to prevent Docker from creating an empty `filebrowser.db/` directory on first startup.
- **Removed Non-Functional Env Vars:** Removed `FB_USERNAME` and `FB_PASSWORD` placeholders that are ignored by `filebrowser/filebrowser`.
