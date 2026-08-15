# CUCU — Comida casera en cocas cerca de ti

CUCU es un marketplace local de comida casera: conecta a personas que tienen porciones adicionales de comida ("cocas") con usuarios cercanos que buscan una alternativa rápida, económica y casera para alimentarse. El nombre nace de la combinación entre "cocas" (comida casera empacada tipo lonchera) y el concepto de cercanía geográfica, que es el eje del producto. Cualquier usuario puede actuar como comprador o como vendedor — CUCU no tiene roles fijos.

Repositorio: [github.com/TomasPosada0626/cucu](https://github.com/TomasPosada0626/cucu)

## Índice de la Wiki

**Proyecto académico** (documentación de entrega, sin cambios desde su presentación):

| Página | Contenido |
|---|---|
| [Entregable 1](Entregable1) | Documentación académica del primer entregable |
| [Entregable 2](Entregable2) | Documentación académica del segundo entregable |

**Migración a microservicios:**

| Página | Contenido |
|---|---|
| [Migración a Microservicios (Strangler Pattern)](Migracion-a-Microservicios-(Strangler-Pattern)) | Por qué y cómo se extrajeron los 6 microservicios Flask del monolito |

**Arquitectura actual y mejoras** (mantenimiento activo del fork, posterior a la entrega académica):

| Página | Contenido |
|---|---|
| [Arquitectura](Arquitectura) | Cómo está construido el sistema hoy: monolito + microservicios, capas por app, infraestructura |
| [Mejoras y Roadmap](Mejoras-y-Roadmap) | Tracking activo de seguridad, calidad y features — qué se hizo y qué falta |
| [Patrones de diseño](Implementación-del-patron-creacional) | Patrones implementados en el código, con clase y archivo exacto |

---

## Business Case (Nicho de Mercado)

### Flujo transaccional

El proceso dentro de CUCU comienza con el registro de los usuarios en la plataforma. Durante este proceso, el sistema permite adjuntar de forma opcional un certificado de manipulación de alimentos, lo cual funciona como un mecanismo para generar mayor confianza dentro de la comunidad.

Cuando un usuario decide vender comida, puede publicar una "coca" diligenciando un formulario que incluye:

- Nombre del plato
- Descripción
- Precio

La ubicación se obtiene automáticamente desde el dispositivo del usuario, lo que permite identificar compradores cercanos.

Una vez publicada la oferta, los usuarios ubicados en la misma zona pueden recibir notificaciones sobre comida disponible en su área. Si un comprador decide aceptar la oferta, procede a realizar el pago dentro de la plataforma.

El sistema incluye una condición importante para el cierre de la transacción: la compra solo se considera completada cuando ambos usuarios se encuentran en la misma ubicación. Este mecanismo funciona como una verificación de entrega, permitiendo confirmar que el intercambio ocurrió efectivamente y reduciendo el riesgo de fraudes o incumplimientos.

Después de la entrega, el comprador tiene la posibilidad de calificar la experiencia. Esta calificación se incorpora al historial del vendedor y contribuye a la construcción de su reputación dentro de la plataforma.

### Propuesta de valor

CUCU busca resolver un problema cotidiano relacionado con el desperdicio o la subutilización de comida casera. Cuando una persona cocina para varios días o prepara cantidades grandes de alimento, es común que queden porciones adicionales que finalmente se dañan o se desperdician.

Al mismo tiempo, muchas personas cercanas necesitan una opción de comida rápida, accesible y casera, pero no siempre desean depender de restaurantes o servicios de domicilio que suelen ser más costosos.

La propuesta de valor de CUCU consiste en generar beneficios para ambos lados de la interacción:

**Para quien vende:**
- Permite monetizar comida que de otro modo podría desperdiciarse.
- Ofrece una forma sencilla de generar ingresos adicionales.

**Para quien compra:**
- Acceso a comida casera cercana.
- Opciones generalmente más económicas que restaurantes o domicilios.
- Disponibilidad rápida dentro de la misma zona.

## Stack técnico

- **Backend principal:** Django + Django REST Framework (monolito modular, organizado por apps con capas `domain/application/infrastructure/interfaces`), con documentación OpenAPI real vía `drf-spectacular` (Swagger UI en `/api/docs/`).
- **Microservicios:** Flask (`auth`, `geo`, `market`, `notifications`, `payment`, `support`), cada uno con su propia base de datos SQLite y Dockerfile.
- **Mensajería y colas:** RabbitMQ (eventos entre microservicios) y Redis + Celery (tareas asíncronas del monolito).
- **Observabilidad:** healthcheck real (`/api/health/`, valida DB + Redis) y logging estructurado con correlación por petición.
- **Gateway:** Nginx enruta `/` y `/api/v1/` a Django, y rutas específicas a los microservicios Flask.
- **Orquestación:** Docker Compose, 12 servicios.
- **i18n:** Español e inglés vía Django `LocaleMiddleware`.

## Colaboradores

- [Laura Indaburu](https://github.com/Lauraindabur)
- [Athina Cappelletti](https://github.com/Athina7-7)
- [Tomas Posada](https://github.com/TomasPosada0626)
