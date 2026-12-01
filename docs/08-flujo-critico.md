# Flujo crítico: Checkout de extremo a extremo

**Propósito:** mostrar la secuencia esencial desde que la persona compradora confirma la compra hasta que obtiene su comprobante, con sus caminos de error.

![Flujo crítico](../diagramas/exportados/05-flujo-critico.png)

## Componentes participantes

C1 Portal Web, C3 Servicio de Carrito, C4 Servicio de Cálculo de Totales, C5 Servicio de Órdenes, C2 Servicio de Catálogo, C6 Servicio de Pagos y C7 Servicio de Comprobantes; como sistemas externos, el Sistema de Inventario y el Motor de Pagos.

## Secuencia principal

1. **Orden (pasos 1–7):** C5 lee el carrito y su total (C3, C4), valida el precio vigente con C2, reserva existencias y congela los precios en una orden "Pendiente de pago".
2. **Inicio del pago (pasos 8–10):** C5 invoca [I1 API Iniciar Pago](07-interfaces.md); C6 crea la sesión en el Motor de Pagos y C1 redirige a la persona al checkout alojado.
3. **Confirmación (pasos 11–15):** la persona paga en el Motor de Pagos, que notifica a C6 por [I2 Webhook de Confirmación de Pago](07-interfaces.md). C6 valida la firma, registra la confirmación una sola vez y publica `PagoConfirmado`; C5 cambia la orden a "Pagada".
4. **Comprobante (pasos 16–19):** C5 publica `OrdenPagada`; C7 genera el comprobante, solicita la factura y la notificación, y C1 lo muestra.

## Resultado esperado

La orden queda "Pagada" exactamente una vez, con el precio que la persona aceptó y su existencia reservada, y la persona recibe su comprobante.

## Errores y caminos alternos

| Error | Detección | Respuesta del sistema |
|-------|-----------|-----------------------|
| E1 · Pago rechazado | C6 recibe un webhook con resultado rechazado | C6 publica `PagoRechazado`; C5 cancela la orden y libera la reserva |
| E2 · Webhook no recibido | C6 no recibe confirmación en 3 minutos | C6 consulta el estado al Motor de Pagos y continúa como pago aprobado o rechazado; si la reserva expira sin confirmación, C5 cancela la orden |
| E3 · El precio cambió entre carrito y orden | C5 compara el precio del carrito con el precio vigente de C2 | No se crea la orden; C1 muestra el carrito recalculado para que la persona confirme de nuevo |
| Motor de Pagos no disponible | I1 responde `503` | C5 cancela la orden y libera la reserva; C1 informa a la persona |

## Atributos relacionados

- **Consistencia:** precio congelado y reserva ([ADR-03](09-decisiones/ADR-03-congelar-precio-y-reservar-inventario.md)); confirmación procesada una sola vez y consulta de estado de respaldo ([ADR-02](09-decisiones/ADR-02-confirmacion-asincrona-idempotente.md)).
- **Seguridad:** los datos de pago se capturan solo en el Motor de Pagos y el webhook se acepta únicamente con firma válida ([ADR-01](09-decisiones/ADR-01-checkout-alojado.md)).
- **Disponibilidad:** si el Motor de Pagos falla, no quedan órdenes sin pago asociado y la persona es informada.
