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

**Pendiente:**
- El proyecto se va a desplegar en una instancia propia de Tomas en AWS Academy. Ya se le asignó una IP elástica fija: **`100.50.163.254`** (no rota entre sesiones de lab). Cuando la instancia esté arriba y asociada a esa IP:
  - En el `.env` del servidor: `ALLOWED_HOSTS=localhost,127.0.0.1,100.50.163.254` (no hardcodear en el repo).
  - Rotar `SECRET_KEY`/`AUTH_JWT_SECRET`/credenciales de RabbitMQ ahí antes de exponerla públicamente (no reusar los valores de `.env.example` ni los del entorno local).
- Regenerar `GOOGLE_MAPS_API_KEY` real en Google Cloud Console antes de usar el feature de mapas en producción.
- Auditar `DEFAULT_PERMISSION_CLASSES = AllowAny` (global en `settings.py`) vista por vista.

## Fase 1 — Higiene de repositorio

- Dejar de versionar `staticfiles/` (artefacto de `collectstatic`, 175 archivos) y `media/` (contenido subido por usuarios).
- Borrar las carpetas muertas `market/infra/`, `payments/infra/`, `transactions/infra/` (resto de un rename a `infrastructure/`).

## Fase 2 — Arquitectura limpia

- Sacar el ORM de Django de `domain/` en `market`, `payments` y `notifications` (hoy importan modelos/ORM directamente, invirtiendo la regla de dependencia). `accounts` ya lo hace bien con `Protocol` — usarla como referencia.
- Completar `ratings` y `trust` (hoy son cascarones sin `domain/`/`application/`/`interfaces/`, ni enrutados) o retirarlas del proyecto.
- **Corrección sobre un hallazgo anterior:** se dijo que `geo_microservice`/`notifications_microservice` eran código muerto porque el monolito no los invoca. Es cierto que Django no los llama, pero **sí reciben tráfico real** — Nginx enruta `/api/v2/geocode`, `/api/v2/route` y `/api/v3/notifications` directamente hacia ellos (ver [Arquitectura](Arquitectura) y [Migración a Microservicios](Migracion-a-Microservicios-(Strangler-Pattern))). El problema real es que la implementación vieja sigue viva dentro del monolito sirviendo `/api/v1/*` casi duplicada. Pendiente: confirmar consumidores de v1, migrarlos a v2/v3, y recién ahí retirar el código de `geo/domain/` y `notifications/domain/`.
- Borrar `market/api/api_views.py` (181 líneas): es una versión anterior de las vistas de `market`, reemplazada por `market/interfaces/api/views.py` pero nunca eliminada. No está enrutada en `config/urls.py` — confirmar que nada la importa y borrarla.
- Quitar los includes duplicados en `config/urls.py` (`accounts`, `market` y `payments` están incluidos dos veces: con y sin prefijo `/api/`).

## Fase 3 — Tests y calidad

- Tests unitarios reales para las apps sin cobertura (`geo`, `notifications`, `ratings`, `transactions`, `trust`), empezando por `domain/`/`application/` que no requieren base de datos.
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

## Fase 5 — Feature: repartidor real

Todo el seguimiento en `templates/seguimiento.html` es una simulación 100% en el navegador: nombre de repartidor aleatorio, tiempos de asignación/recogida/entrega con temporizadores locales, y el pedido se marca "entregado" cuando el timer termina. Para que sea real hace falta:

- Modelo `Repartidor` en el backend (estado, ubicación, pedidos asignados).
- Endpoint para que el repartidor reporte su ubicación real.
- Push real hacia el frontend (WebSockets/Django Channels o polling a un endpoint real) en vez de temporizadores en JS.
- Lógica de asignación de pedidos a repartidores disponibles.
