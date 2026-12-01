# Conclusiones

## Decisiones principales

La arquitectura se apoya en tres decisiones que responden al riesgo de cobrar mal o sin confirmación:

- [ADR-01](09-decisiones/ADR-01-checkout-alojado.md): el cobro ocurre en el checkout alojado del Motor de Pagos, por lo que el sistema nunca maneja datos de tarjeta.
- [ADR-02](09-decisiones/ADR-02-confirmacion-asincrona-idempotente.md): el resultado del pago se confirma mediante un webhook firmado, procesado una sola vez y respaldado por la consulta de estado.
- [ADR-03](09-decisiones/ADR-03-congelar-precio-y-reservar-inventario.md): el precio se congela y las existencias se reservan al crear la orden.

A ellas se suma una regla estructural: solo C6 conoce al Motor de Pagos, y la agrupación de compra no depende de la de orden y pago.

## Atributo más difícil de satisfacer

La **consistencia**. El estado del pago lo decide un sistema externo que puede responder tarde, repetir notificaciones o no responder. Garantizar que una orden quede pagada exactamente una vez exigió combinar idempotencia, eventos, consulta de respaldo, reservas con expiración y cancelación de órdenes, a cambio de aceptar consistencia eventual durante algunos minutos.

## Riesgo principal

La inconsistencia del precio, la disponibilidad o el estado del pago entre carrito, orden y Motor de Pagos ([R1](11-riesgos.md)). Se mitiga con ADR-02 y ADR-03 y se vigila con una alerta sobre órdenes que permanecen "Pendiente de pago" más de 5 minutos.

## Valor de la documentación

Establece un vocabulario común de siete componentes y cinco sistemas externos, y vincula cada atributo de calidad con una decisión, una evidencia en las vistas y un riesgo tratado. Esto permite a desarrollo, operación y seguridad construir y operar el sistema con los mismos criterios, y evaluar cambios, como sustituir el proveedor de pagos, sin revisar todo el sistema.

## Limitaciones

- La arquitectura no se implementó; los escenarios no se validaron con pruebas reales y sus métricas (3 s, 5 minutos, 99.5 %) son objetivos propuestos.
- El proveedor de pagos, el bus de eventos y la infraestructura se describen de forma genérica, sin productos ni costos concretos.
- Rendimiento y escalabilidad no se priorizaron y no se analizó la carga esperada.
- Quedan fuera del alcance reembolsos, envíos, pagos en parcialidades y conciliación contable.
