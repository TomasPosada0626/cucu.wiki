Esta página resume la decisión arquitectónica de aplicar el patrón Strangler en CUCU: la justificación del primer módulo migrado, la separación técnica lograda, y el estado actual (ya no es solo pagos — ver la sección 6, añadida cuando el resto de dominios ya estaban extraídos).

## Objetivo

Aplicar el patrón Strangler para permitir la convivencia entre el monolito en Django y microservicios en Flask, redirigiendo el tráfico de una funcionalidad específica a la vez, sin reemplazar todo el sistema de una sola vez.

## 1. Decisión del primer módulo a migrar

Se seleccionó el módulo de **pagos** como primera funcionalidad a extraer.

### Matriz de decisión

| Módulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento |
| --- | --- | --- | --- |
| payments | Alta | Alto | Bajo |
| notifications | Media | Medio | Bajo |
| market | Alta | Medio | Medio |
| geo | Baja | Bajo | Bajo |

### Justificación

Se seleccionó pagos porque constituye una funcionalidad crítica del sistema, con reglas de negocio sensibles, potencial de evolución frecuente y necesidad de aislamiento operativo. Su extracción permite desacoplar una parte importante del flujo transaccional sin intervenir todo el monolito de una vez — un candidato adecuado para validar el patrón Strangler antes de aplicarlo al resto de dominios.

## 2. Separación técnica lograda (módulo de pagos)

### Parte Flask

Se implementó el microservicio de pagos en Flask por su tamaño reducido y enfoque en una sola responsabilidad: exponer endpoints REST, validar datos, responder en JSON.

- `POST /api/v2/payments` registra una solicitud de pago (simulado, sin pasarela real todavía).
- `GET /api/v2/payments/<id>` consulta el estado de un pago.
- La entrada se valida (usuario, pedido, monto, moneda, método de pago) antes de procesarse.
- Errores estructurados con `400`, `404`, `500`.
- La lógica de negocio está separada de la capa HTTP.

**Archivos:** `payment_microservice/app/`, `payment_microservice/requirements.txt`, `payment_microservice/Dockerfile`.

### Parte Docker

Cada servicio tiene su Dockerfile independiente, corre con usuario no-root, imagen base con versión fija (no `latest`), y persiste sus datos en un volumen propio (`payments.db` vía SQLite). La orquestación se centraliza en `docker-compose.yml`.

### Parte Nginx

Nginx actúa como gateway y bifurca el tráfico según el prefijo de ruta:

```nginx
location /api/v1/ {
    rewrite ^/api/v1/(.*)$ /api/$1 break;
    proxy_pass http://django:8000;
}

location /api/v2/payments {
    proxy_pass http://payment-service:8080;
}

location / {
    proxy_pass http://django:8000;
}
```

- `/api/v1/...` se reescribe a `/api/...` y se reenvía a Django (legacy).
- `/api/v2/payments` se reenvía al microservicio de pagos.
- `/`, `/static/` y `/media/` permanecen en Django.
- `/health` permite verificar rápidamente que Nginx está arriba.

## 3. Impacto logrado

- **Aislamiento del riesgo:** los cambios en pagos ya no afectan directamente al resto del sistema.
- **Ciclos de despliegue independientes** entre Django y cada microservicio.
- **Base preparada** para reemplazar la simulación de pagos por una integración real con un proveedor externo sin romper el contrato de la API.

## 4. Diagrama original (solo pagos, para referencia histórica)

```mermaid
graph TB
    Cliente[" Cliente Externo"] -->|HTTP| Nginx[" Nginx :80"]
    Nginx -->|/api/v1/*| DjangoServer["Django :8000"]
    Nginx -->|/api/v2/payments| FlaskServer["payment-service :8080"]
    DjangoServer --> DBDjango[("db.sqlite3")]
    FlaskServer --> DBFlask[("payments.db")]
```

## 5. Extracción a otros dominios — ya no es un plan, ya ocurrió

Lo que en la primera versión de este documento se describía como "posibilidad de extraer futuros microservicios" **ya se ejecutó** para el resto de dominios del sistema, siguiendo exactamente el mismo patrón que se validó con pagos:

| Dominio | Microservicio | Ruta expuesta |
|---|---|---|
| geo | `geo_microservice` | `/api/v2/geocode`, `/api/v2/route` |
| notifications | `notifications_microservice` | `/api/v3/notifications` |
| accounts (auth) | `auth_microservice` | `/api/v3/auth` |
| market | `market_microservice` | `/api/v3/publications`, `/api/v3/orders` |
| ratings / trust / transactions | `support_microservice` | `/api/v3/ratings`, `/api/v3/trust`, `/api/v3/transactions` |

```mermaid
graph TB
    Cliente[Cliente] -->|HTTP :80| Nginx[Nginx Gateway]

    Nginx -->|/ y /api/v1/*| Django[Monolito Django :8000]
    Nginx -->|/api/v2/payments| Payment[payment-service :8080]
    Nginx -->|/api/v2/geocode, /route| Geo[geo-service :8081]
    Nginx -->|/api/v3/notifications| Notif[notifications-service :8082]
    Nginx -->|/api/v3/auth| Auth[auth-service :8083]
    Nginx -->|/api/v3/publications, /orders| Market[market-service :8084]
    Nginx -->|/api/v3/ratings, /trust, /transactions| Support[support-service :8085]
```

El resultado es más granular de lo que planteaba la versión original de esta página, que solo contemplaba extender a `notifications` y `geo`. En la práctica se extrajeron también `accounts`, `market` y el conjunto `ratings/trust/transactions` (agrupados en `support_microservice`).

## 6. Estado real de la migración: no está terminada

Extraer el microservicio no significa que el monolito haya dejado de servir esa funcionalidad. Para `geo` y `notifications` en particular, **la implementación original sigue viva dentro de Django** (`geo/domain/services.py`, `notifications/domain/services.py`), casi idéntica a la del microservicio, todavía sirviendo la ruta legacy `/api/v1/*`. Es el estado intermedio esperado de un Strangler Pattern a mitad de camino, pero implica mantener la misma lógica en dos lugares mientras dure la transición.

**Pendiente para cerrar la migración** (detalle y seguimiento en [Mejoras y Roadmap](Mejoras-y-Roadmap)):

- Confirmar qué consumidores (frontend u otros servicios) todavía usan `/api/v1/*` para geo y notifications.
- Migrarlos a `/api/v2/*` / `/api/v3/*`.
- Retirar la lógica duplicada del monolito una vez no tenga consumidores.

## Conclusión

El patrón Strangler se aplicó correctamente y se extendió más allá del alcance original: 6 dominios tienen hoy un microservicio Flask equivalente recibiendo tráfico real a través de Nginx, no solo pagos. Lo que falta no es extraer más dominios, sino **terminar de apagar la implementación legacy** de los que ya se extrajeron.
