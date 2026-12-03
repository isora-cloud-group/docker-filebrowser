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
- **Upstream Maintenance & End-of-Life Notice:** Upstream `filebrowser/filebrowser` (`v2.63.23`) was **archived on 2026-09-01** and receives no further updates or security fixes.
- **Recommended Usage:** Deploy strictly on **internal/private networks, over a VPN/tunnel, or behind an authenticated reverse proxy** with `FB_BIND_IP=127.0.0.1`. Do not expose it directly to the public internet.
- **Disclaimer of Liability:** This repository provides only the Docker Compose orchestration template **"AS IS"** under Apache-2.0. **Isora Cloud Group** and the project authors assume **no responsibility or liability** for security risks, unpatched upstream vulnerabilities, or damages resulting from running File Browser.
- **Secret Hygiene:** Never commit `.env` or `database/filebrowser.db` to version control (enforced via `.gitignore`).
