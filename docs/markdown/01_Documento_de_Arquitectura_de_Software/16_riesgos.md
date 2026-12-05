# Riesgos arquitectónicos

Escala de probabilidad e impacto: Baja, Media o Alta. La probabilidad se valora antes de aplicar el tratamiento.

| ID | Riesgo | Probabilidad | Impacto | Elemento afectado | Tratamiento |
|----|--------|--------------|---------|-------------------|-------------|
| R1 (principal) | El precio, la disponibilidad o el estado del pago son inconsistentes entre el carrito, la orden y el Motor de Pagos | Media | Alto: cobros incorrectos o duplicados y ventas sin existencia | C3, C5, C6, Sistema de Inventario | **Mitigar:** precio congelado y reserva con expiración al crear la orden (ADR-03); confirmación idempotente con consulta de estado de respaldo (ADR-02); alerta si una orden sigue "Pendiente de pago" más de 5 minutos |
| R2 | El Motor de Pagos no está disponible o responde con lentitud | Media | Alto: no se pueden cerrar ventas | C6 y el flujo crítico de checkout | **Mitigar:** el catálogo y el carrito no dependen del pago (vista de módulos); la orden se cancela y la reserva se libera si I1 falla. **Transferir:** proveedor alterno mediante el punto de variación |
| R3 | Un webhook falsificado o repetido marca como pagada una orden no pagada | Baja | Alto: entrega sin cobro y pérdida financiera | C6, I2 Webhook de Confirmación de Pago, balanceador de carga + WAF | **Mitigar:** validación de firma y fecha reciente, procesamiento único por identificador de evento, única ruta pública para el proveedor y registro de intentos rechazados; secreto de firma fuera del código |
