# ADR-03: Congelar precio y reservar inventario

| Campo | Contenido |
|-------|-----------|
| Contexto o problema | El precio y las existencias pueden cambiar entre que la persona arma el carrito y completa el pago. Si no se fijan, el monto cobrado o la disponibilidad pueden no coincidir con lo que la persona aceptó, que es el [riesgo principal](../11-riesgos.md) del sistema. |
| Alternativas consideradas | 1) Calcular el precio y verificar existencias hasta que el pago se confirma. 2) Fijar el precio y apartar existencias desde que el artículo se agrega al carrito. 3) Al crear la orden, validar el precio vigente, congelarlo en la orden y reservar existencias con tiempo de expiración. |
| Decisión | Alternativa 3: C5 valida el precio con C2, guarda los precios en la orden y reserva existencias en el Sistema de Inventario por un tiempo limitado (por ejemplo, 15 minutos). La reserva se confirma con el pago o se libera si la orden se cancela o expira. |
| Justificación | El monto enviado al Motor de Pagos es exactamente el de la orden aceptada. El carrito sigue siendo referencial y ligero, sin bloquear existencias, y la expiración evita apartados indefinidos. |
| Consecuencias positivas | El total pagado coincide con el mostrado; no se cobra un artículo sin existencia; un cambio de precio se detecta antes de pagar ([flujo crítico](../08-flujo-critico.md), E3). |
| Riesgos o desventajas | Las órdenes abandonadas bloquean existencias hasta que expira su reserva; crear una orden depende de que el Sistema de Inventario responda; si el precio cambió, la persona debe confirmar de nuevo. |
| Atributos afectados | Consistencia (favorece); disponibilidad de la creación de órdenes y usabilidad (afecta ligeramente). |
