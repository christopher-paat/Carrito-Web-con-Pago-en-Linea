# Catálogo de componentes

## C1 · Portal Web

| Campo | Contenido |
|-------|-----------|
| Nombre | Portal Web |
| Tipo | Aplicación web de una sola página (SPA) |
| Responsabilidad | Presentar el catálogo, el carrito, el checkout y el comprobante a la persona compradora |
| Interfaces | Provee: interfaz de usuario web (HTTPS). Requiere: REST de C2, C3, C5 y C7; OIDC del Proveedor de Identidad |
| Información manejada | Sesión y token de la persona usuaria; datos de presentación. No almacena información de negocio |
| Dependencias | C2, C3, C5, C7, Proveedor de Identidad |
| Restricciones | No captura ni transmite datos de tarjeta; redirige al checkout del Motor de Pagos ([ADR-01](09-decisiones/ADR-01-checkout-alojado.md)) |
| Atributo favorecido | Seguridad |

## C2 · Servicio de Catálogo

| Campo | Contenido |
|-------|-----------|
| Nombre | Servicio de Catálogo |
| Tipo | Servicio de negocio |
| Responsabilidad | Mantener productos, servicios y trámites con su precio vigente y disponibilidad informativa |
| Interfaces | Provee: `GET /productos`, consulta de precio vigente (REST). Requiere: consulta de existencias del Sistema de Inventario |
| Información manejada | Productos, precios vigentes y categorías (BD Catálogo) |
| Dependencias | Sistema de Inventario |
| Restricciones | Es la única fuente del precio vigente. La disponibilidad que muestra es informativa; la reserva la realiza C5 |
| Atributo favorecido | Disponibilidad |

## C3 · Servicio de Carrito

| Campo | Contenido |
|-------|-----------|
| Nombre | Servicio de Carrito |
| Tipo | Servicio de negocio |
| Responsabilidad | Administrar los artículos y cantidades del carrito por sesión o usuario |
| Interfaces | Provee: `/carritos` (REST). Requiere: precio vigente de C2 y cálculo de total de C4 |
| Información manejada | Artículos, cantidades y precio mostrado (Caché de carritos) |
| Dependencias | C2, C4 |
| Restricciones | El precio del carrito es referencial; no compromete a la orden. No depende de C5, C6 ni del Motor de Pagos |
| Atributo favorecido | Disponibilidad |

## C4 · Servicio de Cálculo de Totales

| Campo | Contenido |
|-------|-----------|
| Nombre | Servicio de Cálculo de Totales |
| Tipo | Servicio de negocio sin estado |
| Responsabilidad | Calcular subtotal, impuestos, descuentos y total a partir de artículos y precios |
| Interfaces | Provee: cálculo de total (REST) |
| Información manejada | Reglas de impuestos y descuentos, cargadas como configuración |
| Dependencias | Ninguna |
| Restricciones | No guarda estado; el mismo conjunto de artículos y reglas produce siempre el mismo total |
| Atributo favorecido | Consistencia |

## C5 · Servicio de Órdenes

| Campo | Contenido |
|-------|-----------|
| Nombre | Servicio de Órdenes |
| Tipo | Servicio de negocio |
| Responsabilidad | Crear la orden con precios congelados, reservar existencias y mantener el ciclo de estados de la orden |
| Interfaces | Provee: `POST /ordenes`, `GET /ordenes/{id}` (REST); publica el evento `OrdenPagada`. Requiere: REST de C2 y C3, [I1 API Iniciar Pago](07-interfaces.md) de C6, eventos `PagoConfirmado` / `PagoRechazado`, reserva del Sistema de Inventario |
| Información manejada | Órdenes, artículos con precio congelado, estado y referencia del pago (BD Órdenes) |
| Dependencias | C2, C3, C6, Sistema de Inventario |
| Restricciones | No crea la orden si el precio cambió. Una orden cambia a "Pagada" una sola vez. Si el pago se rechaza, I1 falla o la reserva expira, cancela la orden y libera la reserva ([ADR-03](09-decisiones/ADR-03-congelar-precio-y-reservar-inventario.md)) |
| Atributo favorecido | Consistencia |

## C6 · Servicio de Pagos

| Campo | Contenido |
|-------|-----------|
| Nombre | Servicio de Pagos |
| Tipo | Servicio de integración (adaptador) |
| Responsabilidad | Iniciar el pago en el Motor de Pagos, recibir su confirmación y notificar el resultado a C5 |
| Interfaces | Provee: [I1 API Iniciar Pago](07-interfaces.md) e I2 Webhook de Confirmación de Pago; publica `PagoConfirmado` / `PagoRechazado`. Requiere: sesión de checkout y consulta de estado del Motor de Pagos, a través del contrato interno `ProcesadorDePago` |
| Información manejada | Operaciones de pago, claves de idempotencia y confirmaciones recibidas (BD Pagos). Sin datos de tarjeta |
| Dependencias | Motor de Pagos |
| Restricciones | Único componente que se comunica con el Motor de Pagos. Rechaza confirmaciones sin firma válida, procesa cada confirmación una sola vez y consulta el estado si no la recibe en 3 minutos ([ADR-02](09-decisiones/ADR-02-confirmacion-asincrona-idempotente.md)). El proveedor se selecciona por configuración ([variabilidad](10-variabilidad.md)) |
| Atributo favorecido | Seguridad |

## C7 · Servicio de Comprobantes

| Campo | Contenido |
|-------|-----------|
| Nombre | Servicio de Comprobantes |
| Tipo | Servicio de negocio |
| Responsabilidad | Emitir el comprobante de una orden pagada y solicitar su factura y notificación |
| Interfaces | Provee: `GET /comprobantes/{id}` (REST). Requiere: evento `OrdenPagada`; REST del Sistema de Facturación; mensaje al Servicio de Notificaciones |
| Información manejada | Comprobantes y su referencia de factura (BD Comprobantes) |
| Dependencias | C5 (evento), Sistema de Facturación, Servicio de Notificaciones |
| Restricciones | Solo emite comprobantes para órdenes en estado "Pagada" |
| Atributo favorecido | Consistencia |
