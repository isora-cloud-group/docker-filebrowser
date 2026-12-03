# Security Policy

**Repository:** `docker-filebrowser`  
**Security Operations:** security@isora.com.co  
**General Contact:** contact@isora.com.co  
**Revision:** 1.0.0  
**Status:** Production  

---

## 1. Supported Versions

| Component | Supported Revision | Status |
| :--- | :--- | :--- |
| `docker-filebrowser` | 1.0.x | :white_check_mark: Active / Supported |

---

## 2. Reporting a Vulnerability

**Do not report security vulnerabilities through public GitHub issues or discussions.**

To report a vulnerability, send an email to **security@isora.com.co** including:
1. **Type of vulnerability** (e.g., unintended port exposure, authentication bypass, path/volume misconfiguration).
2. **Affected component** (`docker-compose.yml`, `.env.example`, or upstream `filebrowser/filebrowser` tag).
3. **Description, reproduction steps, and impact assessment.**

---

## 3. Operational Security Guidelines

- **Loopback Binding (`FB_BIND_IP=127.0.0.1`):** Keep the default loopback binding whenever placing File Browser behind a reverse proxy.
- **`FB_NOAUTH=true` Warning:** Never enable `FB_NOAUTH=true` on a host exposed directly to the public internet (`0.0.0.0`) without an upstream authentication layer.
- **Upstream Maintenance Notice:** Upstream `filebrowser/filebrowser` (`v2.63.23`) was archived on `2026-09-01` and receives no further security fixes. Do not expose it directly to the public internet; front it with an authenticated reverse proxy or VPN/tunnel.
- **Secret Hygiene:** Never commit `.env` or `database/filebrowser.db` to version control (enforced via `.gitignore`).
