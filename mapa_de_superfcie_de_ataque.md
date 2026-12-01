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
| Node.js | v22.23.5 | `docker compose exec lab-app node --version` |
| npm | v10.9.9 | `docker compose exec lab-app npm --version` |
| Dependencias | Express v4.21.2 | Ver package.json |

## Rutas verificadas
| Ruta | Método | Requiere auth | Nota |
|---|---|---|---|
| /health | GET | No | Health Check, JSON |

## Roles/usuarios
| Usuario | Rol | Credenciales | Notas |
|---|---|---|---|
| Alice Demo | user | alice / alice123 | Cuenta demo |
| Bob Demo | user | bob / bob123 | Cuenta demo |
| Admin Demo | user | admin / admin123 | Cuenta demo |

## Controles observados

## Activos de datos