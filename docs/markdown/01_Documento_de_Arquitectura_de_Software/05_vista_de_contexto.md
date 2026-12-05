# Vista de contexto

**Propósito:** delimitar el sistema como una unidad y mostrar los actores y sistemas externos con los que interactúa.

<div class="hoja-horizontal"></div>

## Diagrama

![Vista de contexto](01-contexto.drawio)

<div style="page-break-after: always;"></div>

## Leyenda

| Símbolo / estilo | Significado |
|------------------|-------------|
| Caja azul | Sistema documentado |
| Caja gris | Sistema externo, fuera del alcance |
| Figura de persona | Actor (persona usuaria) |
| Flecha continua | Interacción síncrona |
| Flecha discontinua | Interacción asíncrona |

## Descripción de elementos y relaciones

**Dentro del límite** está únicamente el sistema *Carrito web con pago en línea*; su estructura interna se muestra en la vista de módulos.

**Actores:**

- **Persona compradora:** consulta el catálogo, arma el carrito y genera la orden en el sistema. Los datos de pago los captura directamente en el Motor de Pagos (checkout alojado), no en el sistema.
- **Administración de catálogo:** publica productos y precios.
- **Soporte:** consulta el estado de órdenes y pagos para atender aclaraciones.

**Sistemas externos:**

| Sistema externo | Relación | Tipo |
|-----------------|----------|------|
| Motor de Pagos | El sistema crea la sesión de pago y consulta su estado; el Motor de Pagos notifica el resultado mediante *webhook* firmado | Síncrona / asíncrona |
| Sistema de Inventario | El sistema consulta, reserva y libera existencias | Síncrona |
| Sistema de Facturación | El sistema solicita la factura de una orden pagada | Síncrona |
| Proveedor de Identidad | El sistema autentica usuarios y valida tokens (OIDC) | Síncrona |
| Servicio de Notificaciones | El sistema envía la confirmación y el comprobante | Asíncrona |

## Atributos y decisiones que evidencia

- **Seguridad:** la captura de datos de pago ocurre fuera del límite del sistema (ADR-01).
- **Consistencia:** el resultado del pago llega por una notificación asíncrona del Motor de Pagos, complementada con la consulta de estado (ADR-02).
