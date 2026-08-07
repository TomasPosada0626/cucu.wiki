# Entrega 2 — Migración a Microservicios, Integración y Resiliencia

## 1. Propósito

Este documento consolida la arquitectura, implementación y evidencias técnicas correspondientes a la Entrega 2 del proyecto de Arquitectura de Software.

**Objetivos técnicos principales:**
- **Migración estratégica:** trasladar gradualmente lógica de negocio previamente acoplada en el monolito Django hacia microservicios independientes en Flask.
- **Continuidad operativa:** aplicar el Patrón Estrangulador (Strangler Pattern) para que el sistema mantenga operatividad mientras se reemplazan progresivamente sus componentes — ver el detalle completo en [Migración a Microservicios](Migracion-a-Microservicios-(Strangler-Pattern)).
- **Enrutamiento centralizado:** exponer y consumir APIs de forma unificada usando Nginx como API Gateway.
- **Desacoplamiento y rendimiento:** comunicación asíncrona mediante RabbitMQ (eventos entre microservicios) y Celery + Redis (tareas del monolito).
- **Internacionalización (i18n):** soporte bilingüe español/inglés.

## 2. Alcance

- Arquitectura de despliegue con Docker Compose y ruteo con Nginx.
- Catálogo de microservicios y endpoints expuestos.
- Integración entre el monolito Django (legacy) y los nuevos servicios en Flask.
- Comunicación asíncrona con RabbitMQ y Celery.
- Internacionalización (i18n) a nivel de plataforma.
- Matriz de avance de la migración por dominio.
- Healthchecks y estrategia de continuidad ante caída de un servicio no crítico.

## 3. Arquitectura de Solución

### 3.1 Patrón Arquitectónico y Estrategia de Migración

La transformación se basa en el **Patrón Estrangulador (Strangler Pattern)**: en lugar de una reescritura total, el monolito Django coexiste con los nuevos microservicios en Flask mientras el tráfico se redirige progresivamente dominio por dominio.

Un **API Gateway en Nginx** es la única puerta de entrada expuesta al cliente. Inspecciona la ruta de cada petición y decide el destino:

- **Ruteo legacy (`/api/v1/*`):** funcionalidades aún no migradas, atendidas por Django.
- **Ruteo desacoplado (`/api/v2/*`, `/api/v3/*`):** dominios ya extraídos, atendidos por los microservicios Flask correspondientes (pagos, geo, mercado, autenticación, notificaciones, soporte), aislados del monolito.

### 3.2 Diagrama general de arquitectura

```mermaid
flowchart TD

    Cliente[Cliente / Browser]

    subgraph Docker["Docker Compose Network"]

        Nginx[Nginx API Gateway :80]

        Django[Django Monolith :8000]

        Auth[auth-service :8083]
        Geo[geo-service :8081]
        Market[market-service :8084]
        Payment[payment-service :8080]
        Notifications[notifications-service :8082]
        Support[support-service :8085]

        Rabbit[(RabbitMQ)]
        Redis[(Redis)]

        Celery[celery-worker]
        Worker[notifications-worker]

        DBDjango[(db.sqlite3)]
        DBAuth[(auth.db)]
        DBMarket[(market.db)]
        DBPayment[(payments.db)]
        DBNotif[(notifications.db)]
        DBSupport[(support.db)]

    end

    Cliente --> Nginx

    Nginx --> Django
    Nginx --> Auth
    Nginx --> Geo
    Nginx --> Market
    Nginx --> Payment
    Nginx --> Notifications
    Nginx --> Support

    Django --> Redis
    Redis --> Celery

    Payment --> Rabbit
    Rabbit --> Worker
    Worker --> Notifications

    Django --> DBDjango
    Auth --> DBAuth
    Market --> DBMarket
    Payment --> DBPayment
    Notifications --> DBNotif
    Support --> DBSupport
```

> **Nota de corrección:** una versión anterior de este documento mostraba una base de datos `PostgreSQL` compartida. Eso no refleja el código actual: cada servicio (el monolito y cada microservicio) usa **su propia base SQLite**, sin base de datos compartida entre servicios. `geo-service` no persiste datos propios (es sin estado).

### 3.3 Diagrama de flujo de creación de pedido

Ver la versión detallada, con nombres de clase reales y manejo de errores, en [Entregable 1, sección 2](Entregable1).

```mermaid
sequenceDiagram
    autonumber
    actor Cliente as Cliente HTTP
    participant View as market/interfaces/api
    participant UC as CreateOrderUseCase
    participant OS as OrderService
    participant PB as PedidoBuilder
    participant DB as Django ORM
    participant NS as NotificacionService

    Cliente->>View: POST /pedidos
    View->>UC: execute(user, payload)
    UC->>OS: create_order(...)
    OS->>PB: construir pedido (valida stock/estado/máximo)
    PB->>DB: crear Pedido + PedidoItem(s)
    DB-->>PB: pedido creado
    PB-->>OS: pedido
    OS->>NS: enviar notificación al vendedor
    OS-->>UC: pedido
    UC-->>View: pedido
    View-->>Cliente: 201 Created
```

### 3.4 Componentes principales

| Componente Técnico | Rol Arquitectónico | Propósito |
|---|---|---|
| Nginx | API Gateway | Proxy reverso, enrutamiento por versión de API, servido de estáticos/media. |
| Django App | Monolito (legacy + apps activas) | UI principal, rutas `/api/v1/*`, tareas Celery, apps que aún no se extrajeron. |
| auth-service | Microservicio Flask | Emisión, validación y expiración de JWT. |
| geo-service | Microservicio Flask | Geocodificación y cálculo de rutas. |
| market-service | Microservicio Flask | Publicaciones y pedidos (implementación nueva, en paralelo a la de Django). |
| payment-service | Microservicio Flask | Registro y consulta de pagos; primer módulo migrado con Strangler Pattern. |
| notifications-service | Microservicio Flask | Envío y consulta de notificaciones. |
| support-service | Microservicio Flask | Ratings, certificados de confianza (trust) y transacciones. |
| RabbitMQ | Message Broker | Bus de eventos entre `payment-service` y `notifications-worker` (cola `payments.events`). |
| Redis | In-memory store | Backend de resultados/broker para Celery. |
| celery-worker | Trabajador asíncrono | Tareas en background del monolito Django. |
| notifications-worker | Consumidor de eventos | Escucha RabbitMQ y dispara notificaciones sin bloquear la petición HTTP original. |

### 3.5 Ruteo por versión (verificado contra `nginx.conf`)

| Versión | Destino | Rutas |
|---|---|---|
| v1 | Monolito Django | `/api/v1/*` (reescrito a `/api/*`) |
| v2 | payment-service, geo-service | `/api/v2/payments`, `/api/v2/geocode`, `/api/v2/route` |
| v3 | auth, market, notifications, support | `/api/v3/auth`, `/api/v3/publications`, `/api/v3/orders`, `/api/v3/notifications`, `/api/v3/ratings`, `/api/v3/trust`, `/api/v3/transactions` |

## 4. Infraestructura y Ejecución

### 4.1 Servicios Docker Compose

| Contenedor | Puerto interno | Función |
|---|---|---|
| nginx | 80 (único publicado al host) | Punto de entrada público. |
| django | 8000 | Gunicorn sirviendo el monolito. |
| payment-service | 8080 | Flask + Gunicorn. |
| geo-service | 8081 | Flask + Gunicorn. |
| notifications-service | 8082 | Flask + Gunicorn. |
| auth-service | 8083 | Flask + Gunicorn. |
| market-service | 8084 | Flask + Gunicorn. |
| support-service | 8085 | Flask + Gunicorn. |
| rabbitmq | 5672 | Bus AMQP. |
| rabbitmq (management) | 15672 | Panel de administración — publicado solo en `127.0.0.1` del host, no a la red pública. |
| redis | 6379 | Broker/backend de Celery. |

Todos los contenedores corren con **usuario no-root** y usan imágenes base con versión fija (`python:3.12-slim` / `python:3.13-slim`), no `latest`.

### 4.2 Comandos base

```bash
cp .env.example .env   # ajustar SECRET_KEY, AUTH_JWT_SECRET, RABBITMQ_PASSWORD
docker compose up --build -d
docker compose ps
```

## 5. API Gateway y Endpoints

| Dominio | Endpoint |
|---|---|
| Pagos | `/api/v2/payments` |
| Geolocalización | `/api/v2/geocode`, `/api/v2/route` |
| Auth | `/api/v3/auth/*` |
| Market | `/api/v3/publications`, `/api/v3/orders` |
| Notifications | `/api/v3/notifications` |
| Support | `/api/v3/trust/*`, `/api/v3/ratings`, `/api/v3/transactions` |

### 5.1 Health checks

Todos los microservicios exponen `/health` (Nginx expone su propio `/health` sin llegar a ningún backend). Respuesta esperada:

```json
{ "status": "ok" }
```

## 6. Integración entre monolito y microservicios

### 6.1 Ejemplo de integración (market-service vía Gateway)

```powershell
$payload = @{
  autor_id = 1
  titulo = "Demo endpoint JSON"
  descripcion = "Evidencia de integración"
  precio = 25000
  direccion_texto = "Bogota"
} | ConvertTo-Json

Invoke-WebRequest -Method POST -Uri "http://localhost/api/v3/publications" `
  -ContentType "application/json" -Body $payload -UseBasicParsing

Invoke-WebRequest -Method GET -Uri "http://localhost/api/v3/publications" -UseBasicParsing
```

| Operación | Código esperado |
|---|---|
| `POST /api/v3/publications` | 201 Created |
| `GET /api/v3/publications` | 200 OK |

### 6.2 Patrón Adapter para integraciones externas

Para dependencias externas propensas a cambio (tasa de cambio USD/COP, servicio aliado de confianza), se aplicó el patrón **Adapter** detrás de puertos (`ExchangeRatePort`, `AllyServicePort`). El detalle con las clases reales está en [Patrones de diseño en CUCU](Implementación-del-patron-creacional).

## 7. Comunicación Asíncrona

### 7.1 RabbitMQ (entre microservicios)

1. El cliente completa el flujo de pago.
2. `payment-service` registra la transacción en su propia base SQLite.
3. Publica el evento `payment.processed` en la cola `payments.events`.
4. `notifications-worker` consume el evento de forma continua.
5. Invoca a `notifications-service`, que persiste la notificación.
6. La petición HTTP original ya había terminado — el cliente no espera este paso.

```mermaid
flowchart LR
    Cliente --> PaymentService
    PaymentService --> DB[(payments.db)]
    PaymentService --> RabbitMQ[(RabbitMQ)]
    RabbitMQ --> Worker[notifications-worker]
    Worker --> NotificationsService
    NotificationsService --> NotificationsDB[(notifications.db)]
```

### 7.2 Redis + Celery (dentro del monolito)

Para operaciones pesadas que todavía viven en Django (v1), se usa Celery con Redis como broker: la vista encola la tarea, responde de inmediato, y `celery-worker` la ejecuta en background.

```mermaid
flowchart LR
    Cliente --> Django
    Django --> Redis[(Redis)]
    Redis --> CeleryWorker[celery-worker]
    CeleryWorker --> Resultado[(Resultado persistido)]
```

## 8. Internacionalización (i18n)

`LocaleMiddleware` de Django detecta e intercepta cada request para fijar el idioma de la sesión. Idiomas soportados: español (`es`) e inglés (`en`). La preferencia se persiste en la cookie `django_language`.

## 9. Resiliencia Operativa

### 9.1 Healthchecks

Configurados en `docker-compose.yml` para los 9 servicios de aplicación más rabbitmq y redis, con `restart: unless-stopped`.

### 9.2 Prueba de caída controlada (procedimiento)

1. Verificación inicial de `/health` → 200.
2. Detener `support-service`.
3. Validar que el resto de la UI sigue operando (los dominios de ratings/trust/transactions quedan degradados, el resto no).
4. Reiniciar el servicio.
5. Confirmar vuelta a estado `healthy`.

## 10. Matriz de avance de la migración

Esta tabla mide **qué porcentaje de cada dominio ya tiene una implementación equivalente como microservicio** — no es cobertura de tests (ver la sección siguiente para eso).

| Dominio funcional | Legacy (Django) | Microservicio | Avance de migración |
|---|---|---|---:|
| Auth | `accounts` | `auth_microservice` | Extraído, expuesto en `/api/v3/auth` |
| Geo | `geo` | `geo_microservice` | Extraído, expuesto en `/api/v2/geocode`, `/api/v2/route` |
| Market | `market` | `market_microservice` | Extraído, expuesto en `/api/v3/publications`, `/api/v3/orders` |
| Payments | `payments` | `payment_microservice` | Extraído (primer módulo migrado), `/api/v2/payments` |
| Notifications | `notifications` | `notifications_microservice` | Extraído, `/api/v3/notifications` |
| Support (ratings/trust/transactions) | `ratings`, `trust`, `transactions` | `support_microservice` | Extraído, `/api/v3/ratings`, `/api/v3/trust`, `/api/v3/transactions` |

**Estado real pendiente** (ver [Mejoras y Roadmap](Mejoras-y-Roadmap) para el detalle y seguimiento en Issues):

- La implementación **legacy sigue viva** dentro del monolito para `geo` y `notifications` (código muy similar al del microservicio, todavía sirviendo `/api/v1/*`). Falta confirmar qué consumidores quedan en v1 y retirar la duplicación.
- **Cobertura de tests real, no de migración:** 4 de las 9 apps del monolito (`geo`, `notifications`, `transactions`, `trust`, `ratings` — 5 en total) no tienen tests más allá del stub por defecto de Django, y ningún microservicio tiene tests. Esto es deuda pendiente, no algo "cumplido".

## 11. Trazabilidad con requisitos

| Requisito | Estado |
|---|---|
| Docker Compose | Cumplido |
| Despliegue en AWS + EC2 | Cumplido (ver [README_DEPLOY_AWS.md](README_DEPLOY_AWS.md); la IP pública activa debe confirmarse, hay referencias desactualizadas — ver roadmap) |
| Nginx Gateway | Cumplido |
| Microservicios Flask | Cumplido (6 servicios) |
| Endpoint de servicio JSON propio | Cumplido |
| Patrón Adapter | Cumplido |
| RabbitMQ | Cumplido |
| Redis + Celery | Cumplido |
| i18n bilingüe | Cumplido |
| Tests automatizados | **Pendiente** en 5 apps del monolito y en los 6 microservicios |
| CI/CD | **Pendiente**, no existe `.github/workflows` |

## 12. Procedimiento de verificación

```powershell
docker compose up -d
docker compose restart nginx

Invoke-WebRequest -Uri "http://localhost/health" -UseBasicParsing
Invoke-WebRequest -Uri "http://localhost/api/v2/geocode?q=bogota" -UseBasicParsing
Invoke-WebRequest -Uri "http://localhost/api/v3/publications" -UseBasicParsing
Invoke-WebRequest -Uri "http://localhost/api/v3/orders" -UseBasicParsing
Invoke-WebRequest -Uri "http://localhost/api/v3/notifications?usuario_id=1" -UseBasicParsing
Invoke-WebRequest -Uri "http://localhost/api/v3/ratings?usuario_id=1" -UseBasicParsing
```

> **Nota:** los resultados de este procedimiento no se re-ejecutaron al escribir esta versión de la página (requiere Docker Desktop corriendo). Trátalos como el procedimiento correcto a seguir, no como una garantía de que el estado actual del entorno sigue siendo exactamente ese.

## 13. Conclusiones

- Se implementó una arquitectura híbrida monolito + microservicios, aplicando Strangler Pattern de forma real (no solo documentada): 6 dominios ya tienen su microservicio Flask equivalente sirviendo tráfico real a través de Nginx.
- El sistema mantiene compatibilidad con el monolito legacy en `/api/v1/*` mientras dura la migración.
- Quedan dos frentes abiertos para que la migración esté realmente terminada: retirar la lógica duplicada del monolito una vez no tenga consumidores, y cerrar la deuda de tests/CI documentada en el [roadmap](Mejoras-y-Roadmap).
