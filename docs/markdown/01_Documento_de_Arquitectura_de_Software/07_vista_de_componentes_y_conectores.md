# Vista de componentes y conectores

**Propósito:** mostrar los componentes en ejecución, sus interfaces, los conectores síncronos y asíncronos, y el acceso a datos.

<div class="hoja-horizontal"></div>

## Diagrama

![Vista de componentes y conectores](03-componentes-conectores.drawio)

<div style="page-break-after: always;"></div>

## Leyenda

| Símbolo / estilo | Significado |
|------------------|-------------|
| Caja azul | Componente en ejecución |
| Caja gris | Sistema externo |
| Cilindro amarillo | Almacén de datos propio de un componente (no cuenta como componente) |
| Flecha continua | Llamada síncrona (solicitud / respuesta) |
| Flecha discontinua | Comunicación asíncrona: evento por bus de eventos, mensaje o *webhook* |
| Línea R/W | Acceso a datos (lectura / escritura) |

## Descripción de elementos y relaciones

**Conectores síncronos (REST sobre HTTPS):**

| Origen | Destino | Interfaz / operación |
|--------|---------|----------------------|
| C1 Portal Web | C2, C3, C5, C7 | `GET /productos`, `/carritos`, `POST /ordenes` y `GET /ordenes/{id}`, `GET /comprobantes/{id}` |
| C1 Portal Web | Proveedor de Identidad | Autenticación de la persona usuaria (OIDC) |
| C3 Servicio de Carrito | C2, C4 | Obtiene el precio vigente y calcula el total |
| C5 Servicio de Órdenes | C3, C2 | Lee el carrito y valida el precio vigente antes de congelarlo |
| C5 Servicio de Órdenes | C6 Servicio de Pagos | I1 API Iniciar Pago |
| C5 Servicio de Órdenes | Sistema de Inventario | Reserva y libera existencias |
| C2 Servicio de Catálogo | Sistema de Inventario | Consulta existencias (disponibilidad informativa) |
| C6 Servicio de Pagos | Motor de Pagos | Crea la sesión de checkout y consulta el estado del pago |
| C7 Servicio de Comprobantes | Sistema de Facturación | Solicita la factura de la orden pagada |

**Conectores asíncronos:**

| Origen | Destino | Mensaje |
|--------|---------|---------|
| Motor de Pagos | C6 Servicio de Pagos | I2 Webhook de Confirmación de Pago, firmado |
| C6 Servicio de Pagos | C5 Servicio de Órdenes | Evento `PagoConfirmado` / `PagoRechazado` |
| C5 Servicio de Órdenes | C7 Servicio de Comprobantes | Evento `OrdenPagada` |
| C7 Servicio de Comprobantes | Servicio de Notificaciones | Mensaje con el comprobante para la persona compradora |

Los eventos viajan por un **bus de eventos**, que se trata como conector y no como componente.

**Acceso a datos:** cada componente accede solo a su propio almacén: BD Catálogo (C2), Caché de carritos (C3), BD Órdenes (C5), BD Pagos (C6) y BD Comprobantes (C7). C4 no guarda estado; sus reglas de impuestos y descuentos se cargan como configuración.

## Atributos y decisiones que evidencia

- **Consistencia:** C6 registra cada confirmación en BD Pagos antes de publicar el evento, de modo que una confirmación repetida no genera un segundo cambio de estado en C5 (ADR-02).
- **Disponibilidad:** C2, C3 y C4 no tienen conectores hacia C6 ni hacia el Motor de Pagos; una falla del pago no interrumpe la consulta ni el carrito (escenario de Disponibilidad).
- **Seguridad:** el Motor de Pagos solo se comunica con C6, y su notificación entra por una interfaz firmada (ADR-01).
