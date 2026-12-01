# ADR-02: Confirmación asíncrona idempotente

| Campo | Contenido |
|-------|-----------|
| Contexto o problema | El resultado del pago lo decide el Motor de Pagos, fuera del sistema. El regreso del navegador no es confiable (la persona puede cerrar la ventana) y el proveedor puede reenviar o retrasar sus notificaciones. Sin control, una orden podría marcarse como pagada dos veces o sin un cobro confirmado. |
| Alternativas consideradas | 1) Confirmar el pago cuando el navegador regresa al Portal Web. 2) Consultar periódicamente al Motor de Pagos el estado de cada orden pendiente. 3) Recibir un webhook firmado, procesarlo de forma idempotente y consultar el estado solo como respaldo. |
| Decisión | Alternativa 3: C6 recibe el [webhook firmado](../07-interfaces.md), registra cada evento en BD Pagos por su identificador y publica `PagoConfirmado` o `PagoRechazado`; si no recibe confirmación en 3 minutos, consulta el estado al Motor de Pagos. C5 cambia el estado de la orden una sola vez. |
| Justificación | La fuente oficial del resultado es el proveedor, no el navegador. El registro por identificador tolera reenvíos sin duplicar efectos, la consulta de respaldo cubre notificaciones perdidas y los eventos desacoplan a C5 de la disponibilidad de C6 y del Motor de Pagos. |
| Consecuencias positivas | Cumple el [escenario de Consistencia](../04-atributos-de-calidad.md); la firma impide confirmaciones falsificadas; C5 procesa los eventos pendientes al recuperarse de una falla. |
| Riesgos o desventajas | Mayor complejidad: estados intermedios y consistencia eventual (la orden puede mostrarse "Pendiente de pago" durante unos minutos); depende de un bus de eventos confiable y del resguardo del secreto de firma. |
| Atributos afectados | Consistencia, seguridad y disponibilidad (favorece); simplicidad de la solución (afecta). |
