# ADR-01: Checkout alojado por la pasarela

| Campo | Contenido |
|-------|-----------|
| Contexto o problema | El sistema debe cobrar en línea sin asumir el riesgo y las obligaciones de cumplimiento (PCI DSS) que implica recibir, transmitir o almacenar datos de tarjeta. |
| Alternativas consideradas | 1) Formulario propio en el Portal Web que envía los datos de tarjeta al Motor de Pagos. 2) Campos de pago del proveedor incrustados en el Portal Web (tokenización en el navegador). 3) Redirección al checkout alojado por el Motor de Pagos. |
| Decisión | Usar el checkout alojado: C1 redirige a la persona compradora al Motor de Pagos y el sistema solo recibe el resultado del cobro. |
| Justificación | Ningún componente ni nodo del sistema procesa datos de tarjeta, lo que reduce al mínimo el alcance de cumplimiento y la superficie de ataque. Es un mecanismo que ofrecen la mayoría de las pasarelas, por lo que no limita el cambio de proveedor. |
| Consecuencias positivas | C1, C6 y BD Pagos quedan libres de datos de tarjeta ([vista de despliegue](../05-vistas/05.4-despliegue.md)); la integración con el proveedor se concentra en C6. |
| Riesgos o desventajas | Menor control sobre la apariencia del pago; la persona sale del portal durante el cobro; el resultado llega por separado, lo que exige un mecanismo de confirmación confiable ([ADR-02](ADR-02-confirmacion-asincrona-idempotente.md)). |
| Atributos afectados | Seguridad (favorece); usabilidad (afecta ligeramente, no priorizado). |
