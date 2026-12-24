# TPX Server

*Leer en [Español](README.md).*

Lightweight, self-hosted sync server for **TPX Notes** collaborative spaces (real-time WebSocket + CRDT sync backed by local SQLite storage).

## Download

Grab the build for your platform from **[Releases](../../releases/latest)**:

- **Windows (64-bit):** `tpx-server-v1.0.0-win64.zip`
- **Linux (x86_64):** `tpx-server-v1.0.0-linux-x86_64.tar.gz`
- **Checksums:** `SHA256SUMS-server.txt`

---

## Quick Start

### Windows
1. Extract the `.zip` archive to any folder.
2. Run `iniciar-servidor.bat` (or launch `tpx-server.exe` from PowerShell).
3. The server will listen on `http://127.0.0.1:7420` and store its database in `tpx_server_data/`.

### Linux (local or VPS)
```bash
tar -xzf tpx-server-v1.0.0-linux-x86_64.tar.gz
cd tpx-server-v1.0.0-linux-x86_64
./start-server.sh
```
For 24/7 hosting on a VPS, the archive includes a ready-to-use `tpx-server.service` (systemd unit) and `tpx-server.env.example` with setup notes at the top of the file.

Press `Ctrl+C` at any time for a clean shutdown.

---

## Remote Access (HTTPS Required)

For security, **TPX Notes** only allows plain `http://` on loopback (`127.0.0.1` / `localhost`). To connect over the Internet:

1. Keep `TPX_SERVER_BIND=127.0.0.1:7420`.
2. Place it behind an HTTPS reverse proxy (**Caddy**, **Nginx + Certbot**, **Cloudflare Tunnel**, or **Tailscale Funnel**).
3. Set `TPX_TRUST_PROXY=true`.
4. In **TPX Notes**, open **Collaboration → Self-Hosted Server** and enter your `https://your-domain.com` URL.

Minimal **Caddy** example:
```caddyfile
notes.your-domain.com {
    reverse_proxy 127.0.0.1:7420
}
```

---

## Basic Configuration (Environment Variables)

| Variable | Default | Description |
| :--- | :--- | :--- |
| `TPX_SERVER_BIND` | `127.0.0.1:7420` | Listen address and port |
| `TPX_SERVER_DATA_DIR` | `tpx_server_data` | Directory for SQLite data |
| `TPX_TRUST_PROXY` | `false` | Set to `true` when running behind a local HTTPS proxy |
| `TPX_CREATE_SPACE_KEY` | *(empty)* | Optional secret key to restrict new space creation |

*(See `README_EN.txt` inside the package for the full list of quota and connection limit variables).*