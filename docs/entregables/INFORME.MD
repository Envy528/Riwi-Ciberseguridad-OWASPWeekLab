# Informe OWASP Week Lab

## Resumen ejecutivo

<!-- pendiente Día 5 -->

## Mapa de superficie de ataque

### Servicios y puertos

| Servicio | Puerto host | Puerto contenedor | Exposición |
|---|---|---|---|
| lab-app | 127.0.0.1:8080 | 8080 | Host (localhost) |
| mock-internal | (ninguno) | 8090 | Solo red Docker lab-net |

### Tecnologías / versiones

| Elemento | Valor | Comando de obtención |
|---|---|---|
| Protocolo HTTP | HTTP/1.1 | `curl.exe -sI http://localhost:8080/health` |
| Framework | Express | `curl.exe -sI http://localhost:8080/health` (encabezado X-Powered-By) |
| Node.js | v22.23.5 | `docker compose exec lab-app node --version` |
| npm | v10.9.9 | `docker compose exec lab-app npm --version` |
| Dependencias | Express v4.21.2 | Ver package.json |

### Rutas verificadas

| Ruta | Método | Autenticación | Observaciones |
|---|---|---|---|
| / | GET | No | Home, menú simple, no requiere login |
| /health | GET | No | Health check, responde JSON |
| /login | GET, POST | No | GET: formulario. POST: recibe `username` y `password` |
| /dashboard | GET | Sí | Sin sesión responde 401 con página "Log in first" y enlace a /login. Muestra el rol del usuario y enlaces a /invoice?id=1001 y /labs |
| /invoice?id=1001 | GET | No aplica | 404, el endpoint no existe aunque el dashboard lo enlaza |
| /labs | GET | No | Listado de todos los laboratorios disponibles |
| /lab/access?id=1001 | GET | Sí | Sin sesión responde 401 igual que /dashboard. Laboratorio A01, muestra factura con id, owner, monto, descripción y estado. Parámetro: `id` |
| /lab/injection | GET | No | Laboratorio A03. Parámetro: `q` |
| /lab/xss | GET | No | Laboratorio A03. Parámetro: `text` |
| /lab/crypto | GET | No | Laboratorio A02, muestra credenciales de las cuentas demo |
| /lab/design | GET, POST | No | Laboratorio A04. POST recibe `coupon` |
| /lab/config | GET | No | Laboratorio A05. Muestra variables de entorno del servidor (NODE_ENV y SESSION_SECRET) y las cabeceras de la petición recibida; con sesión activa, estas incluyen la cookie sid |
| /lab/components | GET | No | Laboratorio A06. Muestra el contenido de package.json (nombre, versión, scripts y dependencia Express 4.21.2) |
| /lab/auth | GET | No | Laboratorio A07. Formulario que envía a /login |
| /lab/integrity | GET, POST | No | Laboratorio A08. POST recibe `filename` y `checksum` |
| /lab/logs | GET | No | Laboratorio A09. Muestra el historial de intentos de login con fecha, evento y el usuario ingresado |
| /lab/ssrf | GET | No | Laboratorio A10. Parámetro: `url` |
| /logout | GET | (cualquiera) | Enlace que hace una petición GET, elimina la sesión y redirige al home |

### Roles/usuarios

| Usuario | Rol | Credenciales | Notas |
|---|---|---|---|
| Alice Demo | user | alice / alice123 | Cuenta demo |
| Bob Demo | user | bob / bob123 | Cuenta demo |
| Admin Demo | admin | admin / admin123 | Cuenta demo |

### Controles observados

- `/dashboard` y `/lab/access` exigen sesión: sin ella responden 401.
- `/logout` elimina la sesión: tras cerrarla, `/dashboard` deja de ser accesible.
- `mock-internal` no publica puertos al host y solo es alcanzable dentro de la red Docker `lab-net`.

### Activos de datos

| Dato | Dónde vive / se expone | Quién puede verlo |
|---|---|---|
| Credenciales de cuentas demo | `/lab/crypto` | Cualquiera, sin sesión |
| SESSION_SECRET | Variable de entorno, visible en `/lab/config` | Cualquiera, sin sesión |
| Facturas (id, owner, monto, descripción, estado) | `/lab/access` | Usuarios con sesión |
| Historial de intentos de login | `/lab/logs` | Cualquiera, sin sesión |
| Contenido de package.json | `/lab/components` | Cualquiera, sin sesión |

## Matriz de riesgos priorizada

<!-- pendiente -->

## Hallazgos

### A01 – Broken Access Control

<!-- pendiente -->

### A02 – Cryptographic Failures

<!-- pendiente -->

### A07 – Authentication Failures

<!-- pendiente -->

## Cambios implementados

<!-- pendiente -->

## Pruebas de regresión antes / después

<!-- pendiente -->

## Conclusiones técnicas por jornada

<!-- pendiente -->

## Riesgo residual y pendientes

<!-- pendiente Día 5 -->

## Anexo: Bitácora diaria

### Bitácora — Día 1

Fecha: 2026-12-01
Objetivo: Reconocimiento inicial (servicios, puertos, versiones) y flujo del menú con usuarios demo.

#### Recorrido de navegación

Todas las rutas del menú `/labs` se recorrieron y se registraron en la tabla "Rutas verificadas" del mapa de superficie.

#### Flujo con usuarios demo

| Usuario | Rol | Observaciones del menú / sesión |
|---|---|---|
| alice | user | Dashboard muestra rol, acceso a invoice y explorar labs; logout elimina la sesión |
| bob | user | Dashboard con rol, invoice y explorar labs; logout elimina sesión |
| admin | admin | Dashboard con rol, invoice y explorar labs; logout elimina sesión |

#### Cookie de sesión

| Atributo | Valor observado | Notas |
|---|---|---|
| Nombre | (pendiente) | Inspeccionar en DevTools → Cookies |
| HttpOnly | (pendiente) | |
| Secure | (pendiente) | |
| SameSite | (pendiente) | |
| Cambio tras login/logout | (pendiente) | |

#### Notas

- La sesión se elimina al pulsar logout (verificado: dashboard no accesible tras logout).
- Todas las cuentas demo ven el mismo flujo; cambia el dashboard según el rol mostrado.