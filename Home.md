# CUCU — Comida casera en cocas cerca de ti

CUCU es un marketplace local de comida casera: conecta a personas que tienen porciones adicionales de comida ("cocas") con usuarios cercanos que buscan una alternativa rápida, económica y casera para alimentarse. El nombre nace de la combinación entre "cocas" (comida casera empacada tipo lonchera) y el concepto de cercanía geográfica, que es el eje del producto.

Repositorio: [github.com/TomasPosada0626/cucu](https://github.com/TomasPosada0626/cucu)

## Índice de la Wiki

| Página | Contenido |
|---|---|
| [Arquitectura](Arquitectura) | Cómo está construido el sistema: monolito + microservicios, capas por app, infraestructura |
| [Mejoras y Roadmap](Mejoras-y-Roadmap) | Estado de la limpieza de seguridad y hoja de ruta de mejoras en curso |
| [Entregable 1](Entregable1) | Documentación académica del primer entregable |
| [Entregable 2](Entregable2) | Documentación académica del segundo entregable |
| [Implementación del patrón creacional](Implementación-del-patron-creacional) | Uso de patrones creacionales en el proyecto |
| [Migración a Microservicios (Strangler Pattern)](Migracion-a-Microservicios-(Strangler-Pattern)) | Cómo se extrajeron los microservicios del monolito |

---

## Business Case (Nicho de Mercado)

### Definición del proyecto

CUCU es un marketplace local de comida casera que conecta a personas que tienen porciones adicionales de comida con usuarios cercanos interesados en adquirirlas. El nombre del proyecto surge de la combinación entre "cocas", término utilizado para referirse a comida casera empacada tipo lonchera, y el concepto de ubicación, ya que el funcionamiento de la plataforma se basa en la cercanía geográfica entre los usuarios.

La plataforma está orientada principalmente a personas que cocinan en casa y terminan con porciones adicionales de comida. Esto ocurre con frecuencia en hogares unipersonales o en situaciones donde se cocina para varios días y quedan porciones que podrían desperdiciarse. CUCU permite que esa comida pueda ser ofrecida a otras personas cercanas que buscan una alternativa rápida, económica y casera para alimentarse.

### Flujo transaccional

El proceso dentro de CUCU comienza con el registro de los usuarios en la plataforma. Durante este proceso, el sistema permite adjuntar de forma opcional un certificado de manipulación de alimentos, lo cual funciona como un mecanismo para generar mayor confianza dentro de la comunidad.

Una característica importante del sistema es que los usuarios no tienen roles fijos. Cualquier persona puede actuar tanto como comprador como vendedor dependiendo de la acción que realice dentro de la plataforma.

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

- **Backend principal:** Django + Django REST Framework (monolito modular, organizado por apps con capas `domain/application/infrastructure/interfaces`).
- **Microservicios:** Flask (`auth`, `geo`, `market`, `notifications`, `payment`, `support`), cada uno con su propia base de datos SQLite y Dockerfile.
- **Mensajería y colas:** RabbitMQ (eventos entre microservicios) y Redis + Celery (tareas asíncronas del monolito).
- **Gateway:** Nginx enruta `/` y `/api/v1/` a Django, y rutas específicas a los microservicios Flask.
- **Orquestación:** Docker Compose.
- **i18n:** Español e inglés vía Django `LocaleMiddleware`.

## Colaboradores

- [Laura Indaburu](https://github.com/Lauraindabur)
- [Athina Cappelletti](https://github.com/Athina7-7)
- [Tomas Posada](https://github.com/TomasPosada0626)

## Entregables

La documentación detallada de cada entregable académico se encuentra en esta Wiki.

| Entregable | Enlace |
|------------|--------|
| Entregable 1 | [Ver documentación](Entregable1) |
| Entregable 2 | [Ver documentación](Entregable2) |
