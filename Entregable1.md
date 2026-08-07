## 1) Justificación de la estructura de carpetas

El proyecto está organizado como un **monolito modular** en Django, separando el dominio por **bounded contexts** (apps). Cada app representa un subdominio del sistema y mantiene, en la medida de lo posible, una estructura consistente por capas para reducir acoplamiento y facilitar la evolución hacia microservicios (ver [Migración a Microservicios](Migracion-a-Microservicios-(Strangler-Pattern))).

### 1.1 Raíz del proyecto

- [manage.py](manage.py): punto de entrada para comandos de Django.
- [config/](config/): configuración del proyecto (`settings.py`, `urls.py`, `asgi.py`, `wsgi.py`, `celery.py`) y las vistas web que sirven el HTML (`web_views.py`).
- [common/](common/): utilidades y contratos compartidos entre apps — excepciones de dominio (`exceptions.py`), puertos (`domain/ports.py`) y adaptadores a servicios externos (`infrastructure/adapters.py`).
- [templates/](templates/): HTML de la UI (Django templates + JS vanilla).

### 1.2 Apps (módulos de negocio)

- `accounts/`: usuarios, registro, login, recuperación de contraseña, JWT.
- `market/`: publicaciones y pedidos (catálogo, creación, aceptación, entrega).
- `payments/`: registro de pagos y selección de pasarela.
- `transactions/`: cierre transaccional derivado de un pedido (relación 1:1).
- `notifications/`: notificaciones a usuarios.
- `geo/`: geocodificación de direcciones y cálculo de rutas.
- `ratings/`, `trust/`: calificaciones y certificados de confianza — **incompletas**, ver más abajo.

### 1.3 Capas dentro de las apps

El patrón buscado en cada app es:

```
app/
├── domain/           # entidades y reglas de negocio (services.py, builders.py)
├── application/       # casos de uso: orquestan domain, son el punto de entrada desde interfaces/
│   └── use_cases/
├── infrastructure/     # modelos de Django (ORM), repositorios, factories, gateways concretos
└── interfaces/         # entrada HTTP: DRF views + serializers + urls.py
    ├── api/
    └── serializers/
```

Esta separación busca:

- **SRP**: la lógica HTTP se limita a `interfaces/`; el dominio vive en `domain/`; el acceso a datos y a servicios externos se aísla en `infrastructure/`.
- **Testabilidad**: los casos de uso y servicios de dominio deberían poder probarse sin HTTP ni base de datos.
- **Evolución a microservicios**: cada app ya encapsula su dominio + entrada + infraestructura, lo que facilita extraerla (como ya se hizo con `payments`, `geo`, `notifications`, `auth`, `market` y `support`, ver la página de migración).

**Estado real de cumplimiento (verificado leyendo el código, no aspiracional):**

| App | domain/ libre de ORM | application/ real | interfaces/ | Nota |
|---|---|---|---|---|
| `accounts` | ✅ (usa `Protocol` en `domain/repositories.py`) | ✅ | ✅ | Referencia del patrón |
| `market` | ❌ (`domain/services.py` importa el ORM directo) | ⚠️ (los use cases son un passthrough 1:1 a domain) | ✅ | |
| `payments` | ❌ | ⚠️ | ✅ | |
| `notifications` | ❌ | ⚠️ | ✅ | |
| `geo` | ⚠️ (domain sin carpeta propia, un solo `services.py`) | ✅ | ✅ | |
| `transactions` | — | — | ❌ (sin `interfaces/`, no enrutada) | |
| `ratings`, `trust` | — | — | ❌ | Solo modelos + admin, no implementadas |

### 1.4 Mapeo actual (rutas reales, verificadas)

- `accounts/`: [interfaces/api/views.py](accounts/interfaces/api/views.py), [interfaces/api/urls.py](accounts/interfaces/api/urls.py), [domain/repositories.py](accounts/domain/repositories.py), [domain/services/auth_service.py](accounts/domain/services/auth_service.py), [application/use_cases/](accounts/application/use_cases/) (`register_user.py`, `login_user.py`, `refresh_access_token.py`, `request_password_reset.py`, `reset_password.py`, `get_user_profile.py`), [infrastructure/repositories_impl.py](accounts/infrastructure/repositories_impl.py), [infrastructure/auth/jwt_service.py](accounts/infrastructure/auth/jwt_service.py).
- `market/`: [interfaces/api/views.py](market/interfaces/api/views.py), [domain/services.py](market/domain/services.py) (`CatalogService`, `OrderService`, `AcceptOrderService`), [domain/builders.py](market/domain/builders.py) (`PedidoBuilder`), [application/use_cases/orders.py](market/application/use_cases/orders.py), [application/use_cases/catalog.py](market/application/use_cases/catalog.py).
- `payments/`: [interfaces/api/views.py](payments/interfaces/api/views.py), [domain/services.py](payments/domain/services.py), [infrastructure/gateways.py](payments/infrastructure/gateways.py) (`PaymentGatewayFactory`), [application/use_cases/register_payment.py](payments/application/use_cases/register_payment.py).
- `notifications/`: [interfaces/api/views.py](notifications/interfaces/api/views.py), [domain/services.py](notifications/domain/services.py), [infrastructure/factories.py](notifications/infrastructure/factories.py) (`NotificacionFactory`), [application/use_cases/](notifications/application/use_cases/).
- `geo/`: [interfaces/api/views.py](geo/interfaces/api/views.py), [domain/services.py](geo/domain/services.py) (`GeocodingService`), [application/use_cases/](geo/application/use_cases/) (`geocode_address.py`, `get_route.py`, `suggest_addresses.py`), [infrastructure/routing.py](geo/infrastructure/routing.py).

**Deuda encontrada al escribir esta página:** `market/api/api_views.py` es una versión anterior de las vistas de `market` que ya no está enrutada en `config/urls.py` (quedó reemplazada por `market/interfaces/api/views.py` sin eliminarse). `market/infra/`, `payments/infra/` y `transactions/infra/` son carpetas vacías, resto de un rename de `infra/` a `infrastructure/`. Ambos puntos están en [Mejoras y Roadmap](Mejoras-y-Roadmap).

---

## 2) Diagrama de secuencia (funcionalidad más compleja)

Funcionalidad seleccionada: **Creación de Pedido** (agregado `Pedido` + `PedidoItem`), con validación de stock/estado/límite de compra, cálculo del total en backend (nunca se confía en el total enviado por el cliente) y notificación al vendedor.

- Presentación (DRF): [market/interfaces/api/views.py](market/interfaces/api/views.py)
- Caso de uso: [market/application/use_cases/orders.py](market/application/use_cases/orders.py) → `CreateOrderUseCase`
- Servicio de dominio: [market/domain/services.py](market/domain/services.py) → `OrderService.create_order`
- Builder: [market/domain/builders.py](market/domain/builders.py) → `PedidoBuilder`
- Notificación: [notifications/domain/services.py](notifications/domain/services.py) → `NotificacionService.enviar` → `NotificacionFactory.crear`

### 2.1 Diagrama

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as Cliente (HTTP)
    participant View as MarketAPIView (interfaces/api)
    participant UC as CreateOrderUseCase (application)
    participant OS as OrderService (domain)
    participant PB as PedidoBuilder (domain)
    participant DB as ORM (Django)
    participant NS as NotificacionService (notifications/domain)
    participant NF as NotificacionFactory (notifications/infrastructure)

    Cliente->>View: POST /api/pedidos {telefono, direccion_entrega, publicacion_ids}
    View->>UC: execute(user=..., **payload)
    UC->>OS: create_order(user, telefono, direccion_entrega, publicacion_ids, ...)

    OS->>DB: verificar que no haya un pedido activo del usuario
    alt Ya tiene un pedido activo
        OS-->>UC: ValidationError
        UC-->>View: ValidationError
        View-->>Cliente: 400 {"detail": "Ya tienes un pedido activo..."}
    end

    OS->>PB: for_user(user).with_telefono(...).with_delivery_address(...).with_publicacion_ids(...)
    PB->>DB: select_for_update() de las Publicaciones involucradas
    PB->>PB: validar estado ACTIVA, stock suficiente, máximo por venta
    PB->>PB: calcular total (suma de items + fee de domicilio)
    PB->>DB: crear Pedido + PedidoItem(s), descontar stock
    DB-->>PB: Pedido creado
    PB-->>OS: Pedido

    OS->>NS: enviar(usuario=vendedor, tipo="pedido", mensaje=...)
    NS->>NF: crear(usuario, tipo, mensaje)
    NF->>DB: INSERT Notificacion
    DB-->>NF: Notificacion

    OS-->>UC: Pedido
    UC-->>View: Pedido
    View-->>Cliente: 201 + PedidoOutputSerializer

    alt Publicación no existe o no coincide el conteo
        PB-->>OS: NotFoundError
        OS-->>UC: NotFoundError
        UC-->>View: NotFoundError
        View-->>Cliente: 404 {"detail": "Publicación no encontrada: ..."}
    else Stock insuficiente / excede máximo por venta / publicación inactiva
        PB-->>OS: ValidationError
        OS-->>UC: ValidationError
        UC-->>View: ValidationError
        View-->>Cliente: 400 {"detail": "..."}
    end
```

---

## 3) Preparación para un API Gateway (visión de escalabilidad)

Esto ya no es solo "visión": el gateway existe y está en producción (`nginx.conf`), ver el detalle completo en [Arquitectura](Arquitectura).

### 3.1 API stateless + autenticación

- La comunicación es HTTP y la autenticación se basa en tokens (`TokenAuthentication` de DRF y JWT vía `djangorestframework-simplejwt`), configurado en [config/settings.py](config/settings.py). Esto favorece el escalado horizontal porque el backend no depende de sesiones en memoria compartida entre instancias.

### 3.2 Separación por dominios (apps) y rutas

- Cada app expone su propio `interfaces/api/urls.py`, incluido desde [config/urls.py](config/urls.py). Esto permite que Nginx (el gateway real) rutee por prefijo hacia Django o directamente hacia un microservicio Flask sin que un dominio dependa de otro para ser desplegado.
- **Deuda encontrada:** `config/urls.py` incluye `accounts`, `market` y `payments` **dos veces** (una vez sin prefijo y otra bajo `/api/`), generando rutas duplicadas. Está en el roadmap.

### 3.3 Capas listas para extracción (camino a microservicios) — ya ejecutado

La estructura `domain/application/infrastructure/interfaces` permitió extraer dominios a servicios independientes con cambios acotados. Esto ya se hizo, no es un plan futuro:

| Dominio original (Django) | Microservicio extraído | Ruta que lo expone |
|---|---|---|
| `payments` | `payment_microservice` (Flask) | `/api/v2/payments` |
| `geo` | `geo_microservice` (Flask) | `/api/v2/geocode`, `/api/v2/route` |
| `notifications` | `notifications_microservice` (Flask) | `/api/v3/notifications` |
| `accounts` (auth) | `auth_microservice` (Flask) | `/api/v3/auth` |
| `market` | `market_microservice` (Flask) | `/api/v3/publications`, `/api/v3/orders` |
| `ratings`/`trust`/`transactions` | `support_microservice` (Flask) | `/api/v3/ratings`, `/api/v3/trust`, `/api/v3/transactions` |

El detalle de por qué se aplicó Strangler Pattern y cómo conviven ambas implementaciones está en [Migración a Microservicios](Migracion-a-Microservicios-(Strangler-Pattern)).

### 3.4 Consistencia de errores

- Excepciones de dominio centralizadas en [common/exceptions.py](common/exceptions.py) (`ValidationError`, `NotFoundError`, `PermissionDeniedError`, `ConflictError`) que las vistas traducen a respuestas HTTP consistentes (`{"detail": "..."}` con el código correcto: 400, 403, 404, 409).

### 3.5 Versionamiento — ya implementado

- El gateway ya versiona por ruta: `/api/v1/*` (legacy, servido por Django), `/api/v2/*` y `/api/v3/*` (microservicios nuevos). Ver la tabla completa de ruteo en [Arquitectura](Arquitectura).
