# Proxy PDV Plasticauchos

Proxy en Express que consulta los puntos de venta y guarda el token fuera de la web.

| Ruta | Descripción |
|---|---|
| `GET /` | Healthcheck |
| `GET /api/plastico/pdv` | Puntos de venta. Reenvía los parámetros de query al backend |

## Railway

1. Crear un servicio desde este repositorio y elegir la rama `Proxy`.
2. Agregar las variables `API_TOKEN` y `ALLOWED_ORIGINS` (ver `.env.example`).
3. Generar un dominio público en Settings → Networking.
