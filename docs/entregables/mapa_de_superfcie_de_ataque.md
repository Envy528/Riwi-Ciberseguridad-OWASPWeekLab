# Mapa de superficie de ataque — Día 1

## Servicios y puertos

| Servicio | Puerto host | Puerto contenedor | Exposición |
|---|---|---|---|
| lab-app | 127.0.0.1:8080 | 8080 | Host (localhost) |
| mock-internal | (ninguno) | 8090 | Solo red Docker lab-net |

## Tecnologías / versiones

| Elemento | Valor | Comando de obtención |
|---|---|---|
| Protocolo HTTP | HTTP/1.1 | `curl -sI http://localhost:8080/health` |
| Framework | Express | `curl -sI ...` (X-Powered-By) |
| Node.js | (pendiente) | `docker compose exec lab-app node --version` |
| npm | (pendiente) | `docker compose exec lab-app npm --version` |
| Dependencias | (pendiente) | `cat app/package.json` |
