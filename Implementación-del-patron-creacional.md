# Patrones de diseño en CUCU

Esta página documenta los patrones de diseño realmente implementados en el código de CUCU, con la clase concreta, el archivo donde vive y el problema que resuelve. Todo lo listado aquí se verificó leyendo el código fuente actual (no son ejemplos ilustrativos).

## Builder

**Problema:** construir un `Pedido` (o una `Transaccion`) implica varios pasos de validación (stock disponible, estado de la publicación, límites por venta, cálculo del total) que no deben quedar sueltos en la vista ni repetidos en cada caso de uso.

### `PedidoBuilder` — [market/domain/builders.py](market/domain/builders.py)

Construye un `Pedido` paso a paso de forma fluida, valida stock/estado/máximo por venta de cada publicación, calcula el total (incluyendo el fee de domicilio) y crea `Pedido` + `PedidoItem` dentro de una transacción atómica.

```python
pedido = (
    PedidoBuilder()
    .for_user(user)
    .with_telefono(telefono)
    .with_delivery_address(direccion_entrega, direccion_entrega_detalles)
    .with_delivery_coordinates(latitud, longitud)
    .with_publicacion_ids(publicacion_ids)
    .build()
)
```

Quien lo usa: `OrderService.create_order` en [market/domain/services.py](market/domain/services.py).

### `TransaccionBuilder` — [transactions/domain/builders.py](transactions/domain/builders.py)

Misma idea aplicada a `Transaccion`: valida que no exista ya una transacción para el pedido (relación 1:1) antes de crearla.

```python
transaccion = TransaccionBuilder().for_pedido(pedido).with_estado("ABIERTA").build()
```

## Factory

**Problema:** decidir en tiempo de ejecución qué implementación concreta usar (método de pago, tipo de notificación) sin que el código que la pide conozca las clases concretas.

### `PaymentGatewayFactory` — [payments/infrastructure/gateways.py](payments/infrastructure/gateways.py)

Devuelve la implementación de `PaymentGateway` correcta según el método de pago (`cash`/`efectivo`, `card`/`tarjeta`, `pse`), cada una con su propia regla de autorización:

```python
class PaymentGateway:
    def authorize(self, *, amount: float) -> bool: ...

class CardGateway(PaymentGateway):
    def authorize(self, *, amount: float) -> bool:
        return 0 < amount <= 1_000_000

class PaymentGatewayFactory:
    @staticmethod
    def get_gateway(*, method: str) -> PaymentGateway:
        ...
```

### `NotificacionFactory` — [notifications/infrastructure/factories.py](notifications/infrastructure/factories.py)

Valida el `tipo` de notificación (`pedido`, `pago`, `cerca`, `sistema`) antes de crear el registro; centraliza esa validación en un solo lugar en vez de repetirla en cada `create()`.

## Adapter (+ Ports)

**Problema:** consumir servicios externos (una API de tasas de cambio, un servicio aliado de confianza) sin acoplar el dominio a los detalles HTTP/JSON de cada proveedor, y poder reemplazarlos sin tocar el código que los consume.

Puertos (interfaces) — [common/domain/ports.py](common/domain/ports.py):

```python
class ExchangeRatePort(ABC):
    @abstractmethod
    def get_usd_to_cop_rate(self) -> float: ...

class AllyServicePort(ABC):
    @abstractmethod
    def validate_user_trust(self, user_email: str) -> dict: ...
```

Adaptadores concretos — [common/infrastructure/adapters.py](common/infrastructure/adapters.py):

- `ThirdPartyExchangeRateAdapter`: implementa `ExchangeRatePort` consumiendo `exchangerate-api.com` de verdad (con `httpx`), con un valor de respaldo (`4000.0` COP/USD) si la API externa falla.
- `HttpAllyServiceAdapter`: implementa `AllyServicePort`. Si `ALLY_SERVICE_URL` no está configurada, devuelve un mock documentado (`"mocked": True`) en vez de fallar; si está configurada, hace la llamada HTTP real.

Consumidos por `ExternalServicesTestAPIView` en [common/interfaces/api/views.py](common/interfaces/api/views.py) — expuesta como evidencia del patrón en `/api/external-services`.

## Repository (Protocol)

**Problema:** que el dominio de `accounts` no dependa directamente del ORM de Django, para poder testear la lógica de autenticación sin base de datos y poder cambiar de almacenamiento sin tocar los casos de uso.

`UserRepository` — [accounts/domain/repositories.py](accounts/domain/repositories.py) — es un `typing.Protocol`, no una clase abstracta con herencia obligatoria:

```python
@runtime_checkable
class UserRepository(Protocol):
    def exists_by_email(self, email: str) -> bool: ...
    def get_by_email(self, email: str) -> Any | None: ...
    def get_by_id(self, user_id: int) -> Any | None: ...
    def create_user(self, *, nombre: str, email: str, password: str) -> Any: ...
    def update_password(self, *, user: Any, password: str) -> Any: ...
```

Implementación real en [accounts/infrastructure/repositories_impl.py](accounts/infrastructure/repositories_impl.py), inyectada en los casos de uso de `accounts/application/use_cases/` (`register_user.py`, `login_user.py`, etc.).

**Este es el único módulo del proyecto donde el dominio está completamente libre del ORM.** `market`, `payments` y `notifications` todavía importan modelos de Django directamente desde `domain/services.py` — es deuda técnica documentada en [Mejoras y Roadmap](Mejoras-y-Roadmap), y `accounts` es la referencia a seguir para corregirlo.

## Nota sobre código huérfano relacionado

Al documentar esta página se encontró `market/api/api_views.py` (181 líneas) — una implementación anterior de las vistas de `market`, hoy reemplazada por `market/interfaces/api/views.py` pero nunca borrada. `config/urls.py` solo enruta `market.interfaces.api.urls`, así que ese archivo no se ejecuta nunca. Ver [Mejoras y Roadmap](Mejoras-y-Roadmap).
