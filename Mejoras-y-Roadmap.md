# Mejoras y Roadmap

Este fork ([TomasPosada0626/cucu](https://github.com/TomasPosada0626/cucu)) continúa el desarrollo de CUCU a partir del trabajo en equipo original. Esta página documenta el trabajo de endurecimiento y mejora en curso. El detalle y seguimiento de cada ítem vive en los [Issues](https://github.com/TomasPosada0626/cucu/issues) del repo.

## Fase 0 — Seguridad

**Hecho:**
- `SECRET_KEY` ya no está hardcodeada en `config/settings.py`; se lee de entorno y falla explícitamente si falta.
- `.env` y `db.sqlite3` dejaron de estar versionados en git; `.gitignore` corregido.
- RabbitMQ y `AUTH_JWT_SECRET` ya no tienen credenciales/defaults inseguros hardcodeados en `docker-compose.yml` ni en los Dockerfiles.
- Los 7 contenedores (monolito + 6 microservicios) corren con usuario no-root.
- El proxy `ConsumeExternalJsonAPIView` ahora bloquea rangos de IP privados/loopback/link-local (incluida la IP de metadata de nube), no solo un listado de strings.

- `set_admin_pass.py` y `check_admin.py` eliminados (el primero hardcodeaba la contraseña del admin en texto plano).
- Rotada la contraseña del usuario `admin`; `admin` y `laura` ya no son superusuarios (era la cuenta de Athina); `tomas` es ahora el único superusuario. Esto aplica a la base local — falta replicarlo si llega a existir una base de producción con esos mismos datos.
- Borrados los 2 tokens de autenticación (`authtoken_token`) que habían quedado expuestos en el historial de `db.sqlite3`.
- Limpiadas las 3 IPs hardcodeadas (README, `.env`, `docker-compose.yml`) que pertenecían al servidor de Athina, ya no vigente. `ALLOWED_HOSTS` ahora usa `localhost,127.0.0.1` por defecto, parametrizable vía `${ALLOWED_HOSTS}`.

- Desplegado en una instancia propia de Tomas en AWS Academy, IP elástica fija **`100.50.163.254`**, con **HTTPS real** (Let's Encrypt vía `sslip.io`: `https://100-50-163-254.sslip.io`) — necesario porque la API de Geolocalización del navegador solo funciona en origenes seguros. `SECURE_PROXY_SSL_HEADER` y `CSRF_TRUSTED_ORIGINS` configurados en Django para funcionar correctamente detrás del proxy TLS de Nginx.
- `GOOGLE_MAPS_API_KEY` real creada y en uso (ver siguiente sección).

**Pendiente:**
- Auditar `DEFAULT_PERMISSION_CLASSES = AllowAny` (global en `settings.py`) vista por vista.

## Migración de mapas: Nominatim/Leaflet → Google Maps Platform ✅

Nominatim ubicaba mal direcciones colombianas exactas ("Carrera X #Y-Z"), al punto que `geo/domain/services.py` había acumulado ~800 líneas de workarounds (filtros de viewbox, variantes de numeración, fallback de POIs, backoff de rate-limit) solo para compensarlo.

- **Geocodificación** (`geo/domain/services.py`): ahora usa Geocoding API de Google. Todo el código compensatorio de Nominatim se eliminó.
- **Autocompletar direcciones**: ahora usa Places API (Text Search).
- **Cálculo de rutas** (`geo/infrastructure/routing.py`): ahora intenta Directions API de Google primero, con OSRM/Valhalla como fallback.
- **Mapa visual** (`publicar.html`, `seguimiento.html`): Leaflet + tiles de CartoDB reemplazados por Google Maps JavaScript API.
- **Colores de los marcadores en seguimiento** (estilo Rappi): tu ubicación de entrega en naranja (marca), el vendedor/punto de recogida en azul con la "C" del logo, el repartidor en marcador oscuro — los 3 se distinguen entre sí en pantalla al mismo tiempo.
- La key vive en `GOOGLE_MAPS_API_KEY` (`.env`), inyectada a los templates vía un context processor (`config/context_processors.py`) — no es secreta en el sentido estricto, es la key pública que carga el mapa en el navegador, pero sí debe restringirse por dominio/HTTP referrer en Google Cloud Console.

**Pendiente:**
- Restringir la key en Google Cloud Console al dominio real (`https://100-50-163-254.sslip.io/*`) una vez confirmado que todo funciona en producción.
- `geo_microservice` tiene su propia copia separada del geocodificador viejo basado en Nominatim (no la usa el frontend hoy, ver la migración Strangler pendiente) — no se tocó en este cambio.

## Fase 1 — Higiene de repositorio ✅

- `staticfiles/` y `media/` dejaron de versionarse.
- Borradas las carpetas muertas `market/infra/`, `payments/infra/`, `transactions/infra/`.
- Borrado `market/api/api_views.py` (código huérfano, no enrutado).
- Quitados los includes duplicados en `config/urls.py`.

## Fase 2 — Arquitectura limpia

**Hecho:**
- Sacado el ORM de Django de `domain/` en `market`, `payments` y `notifications`: cada una tiene ahora su `domain/repositories.py` (contratos `Protocol`) + `infrastructure/repositories_impl.py` (implementación), siguiendo el mismo patrón que `accounts`. En `market`, la creación de pedidos (validación de stock/estado/máximo por venta dentro de una transacción atómica con locking) se separó en `domain/order_rules.py` (regla pura, sin ORM) + `DjangoPedidoRepository.create_order` (mecánica de persistencia). Suite completa verificada en 23/23 antes y después.
- `ratings` y `trust` eliminadas del monolito (cascarones sin uso real, esa funcionalidad ya vive en `support_microservice`).

**Pendiente:**
- **Migración Strangler de geo/notifications sin terminar:** el monolito Django todavía sirve `/api/v1/*` con lógica casi duplicada a la de `geo_microservice`/`notifications_microservice` (que sí reciben tráfico real vía `/api/v2/*` y `/api/v3/*`, ver [Arquitectura](Arquitectura)). Falta confirmar qué consumidores quedan en v1, migrarlos, y recién ahí retirar `geo/domain/` y `notifications/domain/`.
- `application/` en market/payments/notifications sigue siendo un passthrough delgado hacia domain — no es incorrecto, pero podría enriquecerse si empiezan a aparecer casos de uso que orquesten más de un servicio.

## Fase 3 — Tests y calidad

- Tests unitarios reales para las apps sin cobertura (`geo`, `notifications`), empezando por `domain/`/`application/` que no requieren base de datos.
- Tests para los 6 microservicios (hoy ninguno tiene).
- Linter/formatter (flake8, black o ruff) + pre-commit.
- CI en GitHub Actions que corra lint y tests en cada PR.

## Fase 4 — Reorganización de carpetas (opcional)

Evaluar mover de la raíz plana actual a una estructura tipo:

```
backend/   # monolito Django
services/  # microservicios adoptados
infra/     # docker-compose, nginx, Dockerfiles
docs/      # guías de despliegue
```

Es un cambio de alto impacto en rutas de build; se recomienda hacerlo cuando el resto del roadmap esté más estable.

## Fase 5 — Feature: repartidor real ✅

Implementado. Nueva app `delivery` (mismo patrón de arquitectura limpia que el resto: `domain/application/infrastructure/interfaces`):

- **`RepartidorPerfil`**: cualquier usuario existente activa "Modo repartidor" desde su perfil (sin registro aparte, consistente con que en CUCU nadie tiene roles fijos). Guarda si está activo y su ubicación en vivo.
- **`Asignacion`**: una asignación activa por pedido, con la máquina de 5 estados exacta que se definió:

  | Estado | Disparador |
  |---|---|
  | `ASIGNADO` | Automático — al aceptar el pedido |
  | `LLEGO_RECOGIDA` | Automático — geocerca (120m) contra la ubicación del vendedor |
  | `EN_CAMINO_ENTREGA` | Manual — el repartidor toca "Salí con el pedido" |
  | `LLEGO_ENTREGA` | Automático — geocerca (120m) contra la dirección de entrega |
  | `FINALIZADO` | Manual — el repartidor toca "Finalizar pedido" |

- `delivery/domain/rules.py` es Python puro (haversine + geocerca + validación de transición), sin ORM, testeable sin base de datos.
- Dos vistas exclusivas del repartidor: `/ui/repartidor/` (pedidos `ACEPTADO` cercanos, aceptar/rechazar) y `/ui/repartidor/entrega/` (mapa + reporte continuo de ubicación vía `watchPosition` + botones manuales).
- `seguimiento.html` (comprador): con `SIMULATE_COURIER_TRACKING=False`, hace polling real a `/api/pedidos/<id>/estado-entrega` cada 4s y refleja el estado y la posición real del repartidor.

Verificado end-to-end con dos sesiones de navegador reales (repartidor + comprador) recorriendo los 5 estados en orden, incluyendo las transiciones automáticas por geolocalización simulada y las 2 acciones manuales. Suite completa: 23/23.

**Pendiente / mejoras futuras:** "Rechazar" en la lista del repartidor no se persiste (solo lo quita de su vista local, otro repartidor sí lo ve); no hay límite de radio configurable por el repartidor (fijo en 8km); no hay notificación push nativa, solo el modelo de notificaciones interno ya existente.
