# Atributos de calidad

## Priorización y justificación

1. **Consistencia.** Es la prioridad principal porque atiende directamente el [riesgo principal](11-riesgos.md): el precio, la disponibilidad y el estado del pago deben coincidir entre el carrito, la orden y el Motor de Pagos. Un error aquí implica cobros incorrectos o duplicados.
2. **Seguridad.** El sistema interviene en pagos y maneja datos personales. Una notificación de pago falsificada o una filtración de datos tendría impacto financiero y legal.
3. **Disponibilidad.** Si el portal no está disponible, no hay ventas. Se prioriza después de las anteriores porque una falla temporal es recuperable, mientras que un pago inconsistente o inseguro no lo es.

## Escenarios de calidad

| Atributo | Escenario medible | Decisión asociada | Evidencia de validación |
|----------|-------------------|-------------------|-------------------------|
| Consistencia | El Motor de Pagos envía la confirmación de una orden dos veces, o con retraso, durante operación normal. El Servicio de Órdenes registra **un solo** cambio de estado a "Pagada" en el 100 % de los casos, y ninguna orden con pago confirmado permanece en "Pendiente" más de **5 minutos**. | [ADR-02](09-decisiones/ADR-02-confirmacion-asincrona-idempotente.md), [ADR-03](09-decisiones/ADR-03-congelar-precio-y-reservar-inventario.md) | [Flujo crítico](08-flujo-critico.md) con los caminos de *webhook* duplicado y no recibido; prueba que reenvía la misma confirmación y verifica un único cambio de estado. |
| Seguridad | Un tercero envía al Servicio de Pagos una confirmación de pago sin firma válida. El sistema la rechaza en el **100 %** de los casos, sin modificar la orden, y registra el intento. Además, ningún componente recibe ni almacena datos de tarjeta. | [ADR-01](09-decisiones/ADR-01-checkout-alojado.md), [ADR-02](09-decisiones/ADR-02-confirmacion-asincrona-idempotente.md) | [Interfaz *Webhook de Confirmación de Pago*](07-interfaces.md) con su validación de firma; [vista de despliegue](05-vistas/05.4-despliegue.md) sin datos de tarjeta en ningún nodo; prueba con una firma inválida. |
| Disponibilidad | El Motor de Pagos deja de responder en horario de mayor demanda. El catálogo y el carrito siguen operando, el Portal Web informa a la persona compradora en menos de **3 segundos** y no se crean órdenes sin pago asociado. Objetivo de disponibilidad del portal: **99.5 % mensual**. | [ADR-02](09-decisiones/ADR-02-confirmacion-asincrona-idempotente.md) | [Vista de componentes y conectores](05-vistas/05.3-componentes-conectores.md), donde Catálogo y Carrito no dependen del Servicio de Pagos; prueba que simula la caída del Motor de Pagos. |
