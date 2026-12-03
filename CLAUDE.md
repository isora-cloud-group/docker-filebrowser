# CLAUDE.md — Docker-Filebrowser Guidelines & Architecture Directives

> **«Despliegue simple por diseño, sin fragilidad operativa»** — *(“Simple deployment by design, without operational fragility”)*

## Repository Overview
`docker-filebrowser` provides a hardened, parameterized Docker Compose deployment (`v1.0.0`) for **File Browser** (`filebrowser/filebrowser:v2.63.23`), designed for fast provisioning without fragile defaults.

## Architectural Constraints (Strict Invariants)
1. **No `env_file` Blind Injection:**
   - Never pass `.env` via `env_file:` in `docker-compose.yml`. File Browser reads `FB_*` environment variables directly, so injecting `FB_PORT` into the container would override its internal port `80` and break the `ports:` mapping.
   - Pass only explicit `environment:` keys (`TZ`, `FB_DATABASE`, `FB_BASEURL`, `FB_NOAUTH`).
2. **Directory-Mounted Database (Never Single-File Mount):**
   - Always mount `${FB_DB_DIR:-./database}:/database` (a directory) and set `FB_DATABASE: /database/filebrowser.db`. Never mount a host `.db` file directly, or Docker will create an empty directory named `filebrowser.db/` when the file does not exist yet.
3. **Pinned Image Version & 1:1 `.env.example` Parity:**
   - Never use `:latest` in `docker-compose.yml`. Pin `FB_IMAGE_TAG=v2.63.23` in `.env.example`.
   - Every `${VAR}` interpolated in `docker-compose.yml` MUST exist in `.env.example`.
   - Keep `FB_PORT=` empty by default in `.env.example` (Compose falls back to `8080`) and `TZ=UTC`.
4. **Safe Bind Default & `FB_NOAUTH` Guardrail:**
   - Default `FB_BIND_IP=127.0.0.1` for reverse-proxy deployments.
   - Never recommend or configure `FB_NOAUTH=true` together with `FB_BIND_IP=0.0.0.0` without an upstream authentication layer.
5. **Healthcheck, Restart Policy & Log Rotation:**
   - Keep `restart: ${RESTART_POLICY:-unless-stopped}`, native `healthcheck` (`["CMD", "/healthcheck.sh"]`), and `json-file` log rotation (`LOG_MAX_SIZE`, `LOG_MAX_FILE`).
   - Do not reintroduce `FB_USERNAME` or `FB_PASSWORD` placeholders; `filebrowser/filebrowser` ignores them at startup.

## Validation Commands
```bash
docker compose --env-file .env.example config --quiet
```

## Attribution & Legal
- **Architect, Designer & Project Owner:** Sandra Gabriela Puerto Torres (SGPT) / Isora Cloud Group *(architect and designer; not the code creator)*
- **Code Generation & AI Engineering:** Google Antigravity AI
- **License:** Apache License, Version 2.0 (Apache-2.0)
- **Version:** 1.0.0
