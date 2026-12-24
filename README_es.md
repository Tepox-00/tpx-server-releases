# TPX Server

*Read this in [English](README.en.md).*

Servidor dedicado y ligero para alojar tus propios espacios colaborativos de **TPX Notes** (sincronización en tiempo real por WebSocket + CRDT y almacenamiento local en SQLite).

## Descarga

Descarga el paquete correspondiente a tu sistema desde la sección **[Releases](../../releases/latest)**:

- **Windows (64-bit):** `tpx-server-v1.0.0-win64.zip`
- **Linux (x86_64):** `tpx-server-v1.0.0-linux-x86_64.tar.gz`
- **Integridad:** `SHA256SUMS-server.txt`

---

## Puesta en marcha rápida

### Windows
1. Descomprime el `.zip` en la carpeta que prefieras.
2. Ejecuta `iniciar-servidor.bat` (o corre `tpx-server.exe` desde PowerShell).
3. El servidor quedará escuchando en `http://127.0.0.1:7420` y guardará sus datos en `tpx_server_data/`.

### Linux (local o VPS)
```bash
tar -xzf tpx-server-v1.0.0-linux-x86_64.tar.gz
cd tpx-server-v1.0.0-linux-x86_64
./start-server.sh
```
Si lo vas a dejar corriendo 24/7 en un VPS, el paquete incluye `tpx-server.service` (systemd) y `tpx-server.env.example` con las instrucciones paso a paso en la cabecera del archivo.

Para detener el servidor de forma limpia en cualquier sistema, pulsa `Ctrl+C`.

---

## Acceso desde Internet (HTTPS)

Por seguridad, **TPX Notes** solo acepta `http://` en conexiones locales (`127.0.0.1` / `localhost`). Para conectar desde otros dispositivos:

1. Deja el servidor escuchando en `TPX_SERVER_BIND=127.0.0.1:7420`.
2. Ponlo detrás de un proxy inverso con HTTPS (**Caddy**, **Nginx + Certbot**, **Cloudflare Tunnel** o **Tailscale Funnel**).
3. Activa `TPX_TRUST_PROXY=true`.
4. En **TPX Notes**, ve a **Colaboración → Servidor propio** e introduce tu URL `https://tu-dominio.com`.

Ejemplo mínimo con **Caddy**:
```caddyfile
notas.tu-dominio.com {
    reverse_proxy 127.0.0.1:7420
}
```

---

## Configuración básica (variables de entorno)

| Variable | Defecto | Descripción |
| :--- | :--- | :--- |
| `TPX_SERVER_BIND` | `127.0.0.1:7420` | Dirección y puerto de escucha |
| `TPX_SERVER_DATA_DIR` | `tpx_server_data` | Carpeta donde se guarda la base SQLite |
| `TPX_TRUST_PROXY` | `false` | Activar (`true`) cuando se usa detrás de un proxy HTTPS local |
| `TPX_CREATE_SPACE_KEY` | *(vacía)* | Clave opcional para restringir quién puede crear nuevos espacios |

*(En el `README.txt` incluido dentro de cada paquete está la lista completa de límites y cuotas avanzadas).*