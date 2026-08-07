# Mejoras y Roadmap

Este fork ([TomasPosada0626/cucu](https://github.com/TomasPosada0626/cucu)) continúa el desarrollo de CUCU a partir del trabajo en equipo original. Esta página documenta el trabajo de endurecimiento y mejora en curso. El detalle y seguimiento de cada ítem vive en los [Issues](https://github.com/TomasPosada0626/cucu/issues) del repo.

## Fase 0 — Seguridad

**Hecho:**
- `SECRET_KEY` ya no está hardcodeada en `config/settings.py`; se lee de entorno y falla explícitamente si falta.
- `.env` y `db.sqlite3` dejaron de estar versionados en git; `.gitignore` corregido.
- RabbitMQ y `AUTH_JWT_SECRET` ya no tienen credenciales/defaults inseguros hardcodeados en `docker-compose.yml` ni en los Dockerfiles.
- Los 7 contenedores (monolito + 6 microservicios) corren con usuario no-root.
- El proxy `ConsumeExternalJsonAPIView` ahora bloquea rangos de IP privados/loopback/link-local (incluida la IP de metadata de nube), no solo un listado de strings.

**Pendiente:**
- Cambiar la contraseña real del usuario `admin` — hoy `admin123` está hardcodeada en `set_admin_pass.py` y comiteada en el repo.
- Invalidar los 2 tokens de autenticación (`authtoken_token`) que quedaron expuestos en el historial de `db.sqlite3`.
- Regenerar `GOOGLE_MAPS_API_KEY` real en Google Cloud Console antes de usar el feature de mapas en producción.
- Unificar la IP/dominio real de producción: hoy hay tres valores distintos en el repo (`98.90.207.183` en el README, `54.242.226.154` en `.env`, `54.173.64.109` en `docker-compose.yml`) y rotar credenciales en el servidor que esté realmente activo.
- Auditar `DEFAULT_PERMISSION_CLASSES = AllowAny` (global en `settings.py`) vista por vista.

## Fase 1 — Higiene de repositorio

- Dejar de versionar `staticfiles/` (artefacto de `collectstatic`, 175 archivos) y `media/` (contenido subido por usuarios).
- Sacar `check_admin.py` / `set_admin_pass.py` de la raíz del repo — convertirlos en management commands o eliminarlos.
- Borrar las carpetas muertas `market/infra/`, `payments/infra/`, `transactions/infra/` (resto de un rename a `infrastructure/`).

## Fase 2 — Arquitectura limpia

- Sacar el ORM de Django de `domain/` en `market`, `payments` y `notifications` (hoy importan modelos/ORM directamente, invirtiendo la regla de dependencia). `accounts` ya lo hace bien con `Protocol` — usarla como referencia.
- Completar `ratings` y `trust` (hoy son cascarones sin `domain/`/`application/`/`interfaces/`, ni enrutados) o retirarlas del proyecto.
- Decidir el destino de `geo_microservice` y `notifications_microservice`: son casi duplicados byte a byte de `geo/` y `notifications/`, y el monolito nunca los invoca — o se conectan de verdad (`GEO_SERVICE_URL`/`NOTIFICATIONS_SERVICE_URL` ya existen sin uso) o se eliminan.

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
