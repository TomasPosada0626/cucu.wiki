# Mejoras y Roadmap

Este fork ([TomasPosada0626/cucu](https://github.com/TomasPosada0626/cucu)) continúa el desarrollo de CUCU a partir del trabajo en equipo original. Esta página es el tracking activo del trabajo de endurecimiento y mejora en curso — los [Issues](https://github.com/TomasPosada0626/cucu/issues) del repo son los 12 entregables cerrados del curso original (H1–H12), no reflejan este roadmap.

## Estado general

| Frente | Estado | Resumen |
|---|---|---|
| **Fase 0 — Seguridad** | ✅ Completa | Secrets rotados, SSRF cerrado, rate-limiting, XSS vía upload de imagen, CVEs parcheados |
| **Legal y documentación** | ✅ Completa | Términos/Privacidad reales, LICENSE, CONTRIBUTING/CODE_OF_CONDUCT, OpenAPI del monolito |
| **Migración de mapas** | ✅ Completa | Nominatim/Leaflet → Google Maps Platform |
| **Fase 1 — Higiene de repositorio** | ✅ Completa | Scaffolding muerto y snippets desactualizados eliminados |
| **Fase 2 — Arquitectura limpia** | 🔶 Parcial | ORM fuera de `domain/` en 4 apps; falta terminar el Strangler de `geo`/`notifications` |
| **Fase 3 — Tests y calidad** | ✅ Completa | 99%+ cobertura, CI con lint + mypy + tests + auditoría de dependencias |
| **Fase 4 — Reorganización de carpetas** | ⏳ Opcional, sin iniciar | Alto impacto en rutas de build, bajo valor mientras el resto no esté estable |
| **Fase 5 — Repartidor real** | ✅ Completa | Feature end-to-end verificada; mejoras menores pendientes |
| **Fase 6 — Observabilidad** | ✅ Completa | Healthcheck real (DB + Redis) y logging estructurado con correlación |

El detalle de cada frente está más abajo, en el mismo orden de esta tabla.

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

- Auditadas las 36 `APIView` del proyecto (common/accounts/geo/delivery/market/payments/notifications): todas ya declaraban `permission_classes` explícito, así que el `AllowAny` global nunca se usó en la práctica — pero igual se cambió el default de `DEFAULT_PERMISSION_CLASSES` a `IsAuthenticated` para que una vista futura que olvide declararlo falle cerrada en vez de quedar pública por accidente.
- `/admin/login/` (vista de Django, no de DRF, así que no heredaba los throttle scopes de la API) ahora tiene rate-limit propio: `AdminLoginRateLimitMiddleware`, 10/min por IP, mismo presupuesto que el scope `auth` de la API.
- `auth_microservice` (`/api/v3/auth/login`, `register`, `refresh`, `password-reset`, expuesto públicamente vía nginx) no tenía ningún rate-limit, a diferencia del monolito. Confirmado en vivo: 11 intentos de login seguidos contra un deploy limpio devolvían 401 sin ninguna desaceleración. Ahora tiene un rate-limiter propio en proceso (el servicio corre gunicorn con un solo worker + threads, así que un contador compartido en memoria es seguro), mismo presupuesto de 10/min por cliente.
- Cerrado un bypass real de SSRF por DNS-rebinding en `ConsumeExternalJsonAPIView`: `_validate_url` resolvía el hostname una vez para rechazar IPs privadas/internas, pero `urlopen` volvía a resolverlo al conectar — un dominio controlado por el atacante podía pasar la validación con una IP pública y luego re-apuntar a una IP interna (p. ej. el endpoint de metadata de la nube) para la petición real. `common/infrastructure/safe_http.py` agrega un opener de `urllib` fijado a la IP ya validada, manteniendo el `Host` y el SNI/hostname de TLS correctos para que la verificación del certificado siga funcionando.
- `RegisterUserUseCase` y `ResetPasswordUseCase` llamaban al `validate_password` de Django, que lanza `django.core.exceptions.ValidationError` — una clase distinta a la `common.exceptions.ValidationError` que las vistas realmente capturan. Una contraseña débil pero válida para el serializer (p. ej. solo números) tumbaba ambos endpoints con un 500 sin manejar en vez de un 400 limpio. Ambos casos de uso ahora traducen la excepción correctamente.
- `Publicacion.imagen` aceptaba cualquier archivo sin chequear extensión, MIME type ni tamaño; como nginx sirve `/media/` directo sin hardening de `Content-Type`, un SVG con `<script>` subido como "foto" se ejecutaba en el navegador de quien lo abriera (XSS almacenado vía subida de archivo). `validate_publicacion_imagen` ahora exige jpeg/png/webp/gif, tope de 5MB, y usa Pillow para decodificar el archivo como imagen de verdad (el `content_type` del cliente se puede falsear, así que no basta con confiar en él) — aplicado en el serializer de creación y en el propio campo del modelo como defensa en profundidad para la subida vía admin de Django.
- `pip-audit` sobre los 7 `requirements.txt` encontró Pillow 10.4.0 con ~17 CVEs conocidos (justo la librería detrás de la validación de imágenes de arriba) y pytest 8.4.2 con 1 CVE en los 6 microservicios. Pillow subido a 12.3.0 (API usada — `Image.open`/`.verify()` — sin cambios entre versiones; 87 tests de `market` reverificados), pytest a 9.x en los 6 servicios (313 tests reverificados). `pip-audit` ahora reporta cero vulnerabilidades conocidas.
- Agregado `SECURITY.md` con proceso de reporte de vulnerabilidades, y habilitado *private vulnerability reporting* de GitHub en el repo (estaba apagado).

**Pendiente:**
- Ninguno por ahora — la auditoría de `AllowAny` (arriba) fue el único ítem pendiente de esta fase.

## Legal y documentación

**Hecho:**
- `registro.html` le hacía aceptar al usuario "Términos y Condiciones" con un link a `href="#"`; el mismo patrón (Términos/Privacidad/Soporte/Contacto/Contrato apuntando a `#`) se repetía en `login.html`, `index.html`, `pedido.html` y `publicar.html`. Creadas 3 páginas reales (`/ui/terminos/`, `/ui/privacidad/`, `/ui/soporte/`) con contenido honesto sobre qué es CUCU (proyecto académico/portafolio, no una empresa registrada), qué datos se recolectan y para qué, que los pagos son simulados, y dónde reportar bugs de verdad — y los 12 links muertos ahora apuntan ahí.
- `SECURITY.md` (ver Fase 0 arriba).
- **LICENSE:** decisión de Tomas — este repositorio (el fork activo) queda licenciado bajo Apache License 2.0, copyright Tomas Posada Suárez como mantenedor actual. No reemplaza ni reinterpreta la autoría original del proyecto en equipo (Laura Indaburu, Athina Cappelletti, Tomas Posada, ya creditados en el README) — solo resuelve quién licencia el código de este repositorio hacia adelante. `Terminos`/`Soporte` ahora lo nombran explícitamente en vez de "desarrollador independiente" genérico.
- `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` y plantillas de Issue/PR agregados en `.github/`.
- `CHANGELOG.md` separado de esta página: mira hacia atrás (qué ya se envió, por fecha), esta página mira hacia adelante (qué falta).
- Documentación de API real vía `drf-spectacular`: Swagger UI (`/api/docs/`), Redoc (`/api/redoc/`) y schema crudo (`/api/schema/`) del monolito, generados desde el código (no a mano) y validados en CI en cada push.

**Pendiente:**
- Procedencia de las imágenes de muestra en `static/images/` (pizza.png, ramen.png, bowl.png, escenas del landing) sin confirmar — vale la pena verificar licencia de uso.
- Los microservicios Flask (`/api/v2/`, `/api/v3/`) todavía no tienen su propio spec OpenAPI.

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
- Borrados `notifications/api/`, `payments/api/`, `transactions/api/` (paquetes `__init__.py` vacíos, sobrantes de antes de que estas apps adoptaran el layout `interfaces/api/`; nada los importaba) y los `views.py` de scaffolding sin usar en `geo`, `notifications`, `transactions` (el de `notifications/views.py` incluso apuntaba en su docstring a un archivo que nunca existió). Borrado también `docker-compose.nginx.snippet.yml`, un fragmento desactualizado del servicio nginx que ya estaba definido completo en `docker-compose.yml` — le faltaba el puerto HTTPS, varios `depends_on` y los volúmenes de certbot/letsencrypt, así que como referencia para copiar era activamente engañoso.

## Fase 2 — Arquitectura limpia

**Hecho:**
- Sacado el ORM de Django de `domain/` en `market`, `payments` y `notifications`: cada una tiene ahora su `domain/repositories.py` (contratos `Protocol`) + `infrastructure/repositories_impl.py` (implementación), siguiendo el mismo patrón que `accounts`. En `market`, la creación de pedidos (validación de stock/estado/máximo por venta dentro de una transacción atómica con locking) se separó en `domain/order_rules.py` (regla pura, sin ORM) + `DjangoPedidoRepository.create_order` (mecánica de persistencia). Suite completa verificada en 23/23 antes y después.
- `ratings` y `trust` eliminadas del monolito (cascarones sin uso real, esa funcionalidad ya vive en `support_microservice`).

**Pendiente:**
- **Migración Strangler de geo/notifications sin terminar:** el monolito Django todavía sirve `/api/v1/*` con lógica casi duplicada a la de `geo_microservice`/`notifications_microservice` (que sí reciben tráfico real vía `/api/v2/*` y `/api/v3/*`, ver [Arquitectura](Arquitectura)). Falta confirmar qué consumidores quedan en v1, migrarlos, y recién ahí retirar `geo/domain/` y `notifications/domain/`.
- `application/` en market/payments/notifications sigue siendo un passthrough delgado hacia domain — no es incorrecto, pero podría enriquecerse si empiezan a aparecer casos de uso que orquesten más de un servicio.

## Fase 3 — Tests y calidad ✅

**Hecho:**
- Monolito Django: suites nuevas para las apps sin cobertura (`delivery` 0→41 tests, `geo` 0→62, `notifications` 0→17, `transactions` 0→7) más ampliaciones sustanciales en `accounts`, `common`, `market` y `payments` (rutas de permiso denegado, throttling, direcciones guardadas, y el endurecimiento de seguridad de la Fase 0: guard de SSRF, escape de XSS, CSP/adapters). Total: 2782 statements, 283 tests, **99.6%** de cobertura, con `.coveragerc` configurado.
- Los 6 microservicios Flask (`auth`, `geo`, `market`, `notifications`, `payment`, `support`) pasaron de **0% a 97–100%** de cobertura: `pytest` + `pytest-cov` en cada `requirements.txt`, suites cubriendo rutas, servicios/validadores, repositorios SQLite (incluida la compatibilidad de esquema migrado desde Django) y manejo de errores. El consumer de RabbitMQ de `notifications_microservice` se testea capturando el callback real `on_message` vía un `pika.BlockingConnection` mockeado, sin necesitar un broker vivo.
- Cobertura medida por rama (`branch = True` / `--cov-branch`), no solo por sentencia, en monolito y microservicios — evita el falso 100% de un `if/else` que en los tests solo toma un lado.
- Bug real encontrado escribiendo estas suites: `auth_microservice` fallaba con "no such column: nombre" en cualquier registro/login/refresh/me contra una base de datos recién creada, porque `_ensure_schema_compatibility` solo agregaba esa columna a tablas migradas desde Django, no a un `auth.db` nuevo. Corregido.
- `pyproject.toml` con configuración de `ruff` (reglas de corrección real — `E`/`F`/`W`/`B` — no de estilo, dado que el repo mezcla convenciones de indentación entre apps). Aplicados los fixes que encontró: imports sin usar, un import fuera de lugar, un `assertRaises(Exception)` demasiado amplio en un test, y newlines finales faltantes en ~70 archivos. Repo pasa limpio; suite completa reverificada después (305 tests Django + 313 de los 6 microservicios, todo verde).
- `.pre-commit-config.yaml` con el hook `ruff-check` (solo lint, sin `ruff-format` — no tiene sentido reformatear en cada commit cuando el propio `pyproject.toml` ya decidió no hacer un reformateo masivo).
- CI en GitHub Actions (`.github/workflows/ci.yml`): 4 jobs en cada push/PR a `main` — lint (ruff + mypy), suite del monolito Django (`manage.py test` + validación del schema OpenAPI), matriz con la suite pytest de cada uno de los 6 microservicios, y auditoría de dependencias (`pip-audit`) sobre los 7 `requirements.txt`.
- `mypy` sobre `domain/`/`application/` de cada app (alcance angosto a propósito: son las únicas capas ya libres de Django/DRF, así que no necesitan `django-stubs` para type-checkear). Pase limpio desde el primer commit — 54 archivos, 0 errores. Wireado al mismo hook de pre-commit que ruff.

**Pendiente:**
- Ninguno por ahora.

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

## Fase 6 — Observabilidad: healthcheck real y logging estructurado ✅

El healthcheck de `docker-compose.yml` para el servicio `django` era un socket TCP-connect: solo confirmaba que el puerto respondía, no que Django pudiera realmente atender una petición (un proceso vivo con la base de datos caída seguía reportándose `healthy`). Los adaptadores de servicios externos (`common/infrastructure/adapters.py`) también se tragaban sus excepciones en silencio (`# TODO: Logging could be added here`), y el logging del proyecto era el texto libre por defecto de Django — sin forma de correlacionar las líneas de log de una misma petición.

- **`/api/health/`** (`common/interfaces/api/views.py`): valida conectividad real a la base de datos (`SELECT 1`) y a Redis (roundtrip de cache), devuelve 503 si alguna falla. Sin autenticación (`AllowAny`), excluido del schema de OpenAPI (es infraestructura, no contrato público). El healthcheck de `docker-compose.yml` ahora pega contra este endpoint en vez de hacer un connect crudo.
- **Logging estructurado** (`common/infrastructure/logging.py`, `common.middleware.RequestIDMiddleware`): un `JsonFormatter` sin dependencias nuevas (una línea JSON por log record) más un `request_id` corto generado por petición (o propagado desde `X-Request-ID` si el cliente lo manda) e inyectado en cada log line vía `logging.Filter` + `contextvars`. Configurado en `LOGGING` en `settings.py`.
- Los dos `except Exception` silenciosos de `common/infrastructure/adapters.py` ahora quedan logueados (`logger.warning(..., exc_info=True)`) en vez de desaparecer.

**Pendiente:** nada crítico — esto es deliberadamente liviano (sin ELK/Loki/APM) porque hoy es un solo proceso en una sola instancia EC2; si el proyecto alguna vez corre en más de una instancia, ahí sí valdría centralizar los logs en vez de solo tenerlos estructurados en stdout.
