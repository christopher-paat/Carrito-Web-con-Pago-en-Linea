# Guía de variabilidad

## Punto de variación: proveedor de pagos

| Campo | Contenido |
|-------|-----------|
| Elemento estable | Lo que el resto del sistema ve de C6: la [I1 API Iniciar Pago](07-interfaces.md), los eventos `PagoConfirmado` / `PagoRechazado` y los estados de pago "Iniciado", "Aprobado" y "Rechazado". Dentro de C6, el contrato interno `ProcesadorDePago` con tres operaciones: crear sesión de checkout, consultar estado y validar notificación. |
| Alternativas | Proveedor de producción; proveedor alterno (por cambio de contrato o como respaldo); *sandbox* del proveedor en el ambiente de pruebas; simulador en el ambiente de desarrollo ([vista de despliegue](05-vistas/05.4-despliegue.md)). |
| Reglas para incorporar una nueva opción | 1) El proveedor debe ofrecer checkout alojado ([ADR-01](09-decisiones/ADR-01-checkout-alojado.md)), notificación verificable y consulta de estado ([ADR-02](09-decisiones/ADR-02-confirmacion-asincrona-idempotente.md)); si no, no es admisible. 2) Implementar en C6 un adaptador que cumpla `ProcesadorDePago`. 3) Traducir los estados del proveedor a "Iniciado", "Aprobado" y "Rechazado". 4) Validar la autenticidad de sus notificaciones con su propio secreto. 5) Seleccionar el proveedor por configuración, sin cambiar código fuera de C6. 6) Antes de habilitarlo, probar en el ambiente de pruebas el pago aprobado, el rechazado, la notificación duplicada y la firma inválida. |
| Componentes afectados | Solo C6 y su configuración. C1, C5 y C7 no cambian porque dependen del elemento estable. |
