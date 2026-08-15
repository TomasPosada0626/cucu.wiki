# Arquitectura

Referencia técnica de cómo está construido CUCU hoy. Para el porqué de la migración a microservicios ver [Migración a Microservicios (Strangler Pattern)](Migracion-a-Microservicios-(Strangler-Pattern)); para el trabajo de limpieza en curso ver [Mejoras y Roadmap](Mejoras-y-Roadmap).

## Visión general

CUCU es un sistema híbrido: un monolito Django que originalmente contenía todas las apps del dominio, del cual se han ido extrayendo funcionalidades hacia microservicios en Flask siguiendo el patrón Strangler. Ambos mundos coexisten hoy detrás de un único gateway Nginx.

```mermaid
graph TB
    Cliente["Cliente"] -->|HTTP :80| Nginx["Nginx (gateway)"]

    Nginx -->|"/  y  /api/v1/*"| Django["Monolito Django :8000"]
    Nginx -->|/api/v2/payments| Payment["payment-service :8080"]
    Nginx -->|"/api/v2/geocode, /api/v2/route"| Geo["geo-service :8081"]
    Nginx -->|/api/v3/notifications| Notif["notifications-service :8082"]
    Nginx -->|/api/v3/auth| Auth["auth-service :8083"]
    Nginx -->|"/api/v3/publications, /api/v3/orders"| Market["market-service :8084"]
    Nginx -->|"/api/v3/ratings, /api/v3/trust, /api/v3/transactions"| Support["support-service :8085"]

    Django --> DBDjango[("db.sqlite3")]
    Payment --> DBPayment[("payments.db")]
    Notif --> DBNotif[("notifications.db")]
    Auth --> DBAuth[("auth.db")]
    Market --> DBMarket[("market.db")]
    Support --> DBSupport[("support.db")]

    Payment -.->|eventos| RabbitMQ[("RabbitMQ")]
    Notif -.->|eventos| RabbitMQ
    Django -.->|tareas async| Redis[("Redis + Celery")]
```

**Importante:** cada microservicio Flask tiene su propia base SQLite, aislada del monolito. No hay una base de datos compartida entre servicios.

## Ruteo real (`nginx.conf`)

Nginx es el único punto de entrada (puerto 80). El prefijo de la ruta decide si el tráfico va al monolito o a un microservicio:

| Ruta | Destino | Nota |
|---|---|---|
| `/` , `/static/`, `/media/` | Django | UI, estáticos y media |
| `/api/v1/*` | Django | se reescribe a `/api/*`; API legacy del monolito |
| `/api/v2/payments` | payment-service | módulo migrado con Strangler Pattern |
| `/api/v2/geocode`, `/api/v2/route` | geo-service | |
| `/api/v3/notifications` | notifications-service | |
| `/api/v3/auth` | auth-service | |
| `/api/v3/publications`, `/api/v3/orders` | market-service | |
| `/api/v3/ratings`, `/api/v3/trust/`, `/api/v3/transactions` | support-service | |
| `/health` | Nginx | healthcheck sintético, no llega a ningún backend |
| `/api/health/` | Django | healthcheck real: valida conectividad a la base de datos y a Redis, no solo que el proceso responda |

**Nota de arquitectura:** el monolito Django todavía conserva sus propias apps `geo` y `notifications` con lógica muy similar a la de `geo_microservice`/`notifications_microservice`. Es el estado esperado de una migración Strangler a mitad de camino: la ruta `/api/v1/*` sigue sirviendo la implementación vieja dentro de Django mientras `/api/v2/*` y `/api/v3/*` sirven la nueva implementación en Flask. El siguiente paso de la migración es mover los últimos consumidores de `/api/v1/*` a las rutas nuevas y retirar la lógica duplicada del monolito — ver [Mejoras y Roadmap](Mejoras-y-Roadmap).

## El monolito Django

`config/` contiene la configuración global (`settings.py`, `urls.py`, `asgi.py`, `wsgi.py`, `celery.py`). Cada dominio de negocio es una app de Django independiente:

`accounts`, `common`, `delivery`, `geo`, `market`, `notifications`, `payments`, `transactions`.

`delivery` es la app del sistema real de repartidores (perfil de repartidor + máquina de estados de la entrega) — ver [Mejoras y Roadmap](Mejoras-y-Roadmap) para el detalle de los 5 estados.

(`ratings` y `trust` existieron como cascarones vacíos y se eliminaron del monolito — esa funcionalidad ya vive en `support_microservice`. Ver [Mejoras y Roadmap](Mejoras-y-Roadmap).)

El patrón buscado en cada app (arquitectura hexagonal / clean architecture) es:

```
app/
├── domain/          # entidades y reglas de negocio, no depende de Django
│   └── repositories.py   # contratos (Protocol) que infrastructure/ implementa
├── application/      # casos de uso, orquesta domain + infrastructure
├── infrastructure/    # modelos de Django (ORM) y repositorios concretos
└── interfaces/        # views/serializers DRF, entrada HTTP
```

`accounts` fue la referencia original (`accounts/domain/repositories.py` define contratos con `Protocol`, e `infrastructure/repositories_impl.py` los implementa), y ese mismo patrón ya se replicó en `market`, `payments` y `notifications`: cada una tiene su propio `domain/repositories.py` + `infrastructure/repositories_impl.py`, y `domain/` quedó libre de imports de Django/ORM. En `market` la pieza más delicada — crear un pedido validando stock/estado/máximo por venta dentro de una transacción atómica con locking — se resolvió separando la **regla** (`market/domain/order_rules.py`, función pura sin ORM) de la **mecánica de persistencia** (`DjangoPedidoRepository.create_order`, que abre la transacción, bloquea las filas y llama a la regla de dominio en medio).

| App | domain/ libre de ORM | application/ real (no passthrough) | interfaces/ enrutada |
|---|---|---|---|
| `accounts` | ✅ | ✅ | ✅ |
| `market` | ✅ | ⚠️ passthrough | ✅ |
| `payments` | ✅ | ⚠️ passthrough | ✅ |
| `notifications` | ✅ | ⚠️ passthrough | ✅ |
| `geo` | ⚠️ | ✅ | ✅ |
| `delivery` | ✅ | ✅ | ✅ |
| `transactions` | — | — | ❌ (usada internamente por `payments`, sin API propia en Django) |

`domain/` y `application/` de cada app pasan `mypy` en CI — es justamente porque son Python puro, sin Django/DRF, que se puede type-checkear sin necesitar `django-stubs`. `transactions` no tiene `application/` ni `interfaces/` a propósito: es un ledger interno invocado directo desde otras apps, no expone su propia API HTTP. `common/` (no listada arriba) agrupa infraestructura cross-cutting — logging estructurado, cliente HTTP con pinning de IP, middleware — que no pertenece a ningún módulo de negocio.

## Documentación de API y observabilidad

- **OpenAPI real** vía `drf-spectacular`: Swagger UI (`/api/docs/`), Redoc (`/api/redoc/`) y schema crudo (`/api/schema/`), generados desde las 36 vistas DRF del monolito, no escritos a mano. Los microservicios Flask todavía no tienen spec propio.
- **Logging estructurado**: una línea JSON por log record (`common/infrastructure/logging.py`) con un `request_id` corto de correlación por petición, inyectado vía `RequestIDMiddleware` + `contextvars`. Reemplaza el log de texto libre por defecto de Django.
- **Healthcheck real** (`/api/health/`, ver tabla de ruteo arriba): valida DB y Redis, no solo que el proceso responda.

## Patrones de diseño

CUCU usa varios patrones clásicos con implementaciones reales verificadas en el código (no solo documentadas): **Builder** (`PedidoBuilder`, `TransaccionBuilder`), **Factory** (`PaymentGatewayFactory`, `NotificacionFactory`), **Adapter** sobre puertos (`ThirdPartyExchangeRateAdapter`, `HttpAllyServiceAdapter`) y **Repository vía Protocol** (`UserRepository` en `accounts`). Detalle completo, con archivo y clase exacta, en [Patrones de diseño en CUCU](Implementación-del-patron-creacional).

## Microservicios (Flask)

| Servicio | Puerto | Responsabilidad | Base de datos |
|---|---|---|---|
| `auth_microservice` | 8083 | Emisión/validación de JWT | `auth.db` |
| `geo_microservice` | 8081 | Geocodificación y cálculo de rutas | (sin persistencia propia) |
| `market_microservice` | 8084 | Publicaciones y pedidos (nueva implementación) | `market.db` |
| `notifications_microservice` | 8082 | Envío y consulta de notificaciones | `notifications.db` |
| `payment_microservice` | 8080 | Registro y consulta de pagos (el primero migrado, ver Strangler Pattern) | `payments.db` |
| `support_microservice` | 8085 | Ratings, certificados de confianza y transacciones | `support.db` |

Todos son Flask + Gunicorn, imagen `python:3.12-slim`, corren con usuario no-root y exponen su puerto solo dentro de la red de Docker Compose (no publicado al host salvo a través de Nginx).

## Mensajería e infraestructura de soporte

- **RabbitMQ**: bus de eventos entre `payment_microservice` y `notifications_microservice` (cola `payments.events`). Panel de administración accesible solo desde `127.0.0.1:15672` del host.
- **Redis + Celery**: cola de tareas asíncronas del monolito Django (ej. generación de reportes, envío de correo).
- **Docker Compose**: orquesta 12 servicios — nginx, django, 6 microservicios, celery-worker, notifications-worker, rabbitmq y redis. Cada servicio tiene healthcheck y `restart: unless-stopped`.

## Deuda técnica conocida

Ver [Mejoras y Roadmap](Mejoras-y-Roadmap) para el detalle completo y su tracking activo. Resumen (actualizado, la mayoría de la deuda técnica original ya se resolvió — ver Fases 0-3 y 6 del roadmap):

- Lógica duplicada entre las apps Django `geo`/`notifications` y sus microservicios equivalentes, pendiente de retirar una vez se complete la migración de `/api/v1/*`.
- Reorganización opcional de carpetas (`backend/`, `services/`, `infra/`) — ver roadmap, Fase 4.
- Los microservicios Flask todavía no tienen su propio spec OpenAPI (el monolito sí, ver `/api/docs/`).

Ya no aplica, resuelto: tests reales en las 6 apps del monolito y en los 6 microservicios (99%+ de cobertura), CI en GitHub Actions (lint + tests + auditoría de dependencias), healthcheck real de Django y logging estructurado.
