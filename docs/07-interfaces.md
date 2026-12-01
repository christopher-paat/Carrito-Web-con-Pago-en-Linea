# Interfaces arquitectónicas

## I1 · API Iniciar Pago

| Campo | Contenido |
|-------|-----------|
| Nombre y propósito | API Iniciar Pago: crear la operación de pago de una orden y obtener la sesión de checkout del Motor de Pagos |
| Proveedor | C6 Servicio de Pagos |
| Consumidor | C5 Servicio de Órdenes |
| Datos de entrada | Identificador de la orden, monto total, moneda, URL de retorno al Portal Web y clave de idempotencia (identificador de la orden) |
| Resultado | Identificador del pago, URL del checkout alojado y estado inicial "Iniciado" |
| Protocolo o mecanismo | REST síncrono sobre HTTPS dentro de la red privada: `POST /pagos` |
| Validaciones | La orden no tiene un pago confirmado; el monto es mayor que cero; una solicitud repetida con la misma clave de idempotencia devuelve la misma sesión sin crear otra operación |
| Errores | `400` datos inválidos; `409` la orden ya tiene un pago confirmado; `503` Motor de Pagos no disponible: C5 cancela la orden, libera la reserva y C1 informa a la persona compradora |
| Consideraciones de seguridad | Solo accesible desde la zona de aplicación con credencial de servicio; no recibe ni devuelve datos de tarjeta ([ADR-01](09-decisiones/ADR-01-checkout-alojado.md)) |

## I2 · Webhook de Confirmación de Pago

| Campo | Contenido |
|-------|-----------|
| Nombre y propósito | Webhook de Confirmación de Pago: recibir del Motor de Pagos el resultado de una operación |
| Proveedor | C6 Servicio de Pagos |
| Consumidor | Motor de Pagos |
| Datos de entrada | Identificador del evento del proveedor, identificador del pago, resultado (aprobado o rechazado), monto, moneda, fecha y firma en el encabezado |
| Resultado | Acuse `200`; C6 registra la confirmación en BD Pagos y publica `PagoConfirmado` o `PagoRechazado` |
| Protocolo o mecanismo | HTTPS asíncrono iniciado por el proveedor: `POST /webhooks/pagos`, expuesto por el balanceador de carga |
| Validaciones | Firma válida con el secreto compartido; fecha reciente (máximo 5 minutos) para evitar reenvíos maliciosos; el pago existe; monto y moneda coinciden con la operación registrada; un evento ya procesado se acusa sin volver a procesarse ([ADR-02](09-decisiones/ADR-02-confirmacion-asincrona-idempotente.md)) |
| Errores | `401` firma inválida: se rechaza y registra; `404` pago desconocido; `422` monto o moneda no coinciden: no se confirma y se marca para revisión; `500` error interno: el Motor de Pagos reintenta |
| Consideraciones de seguridad | Única ruta del sistema abierta al Motor de Pagos; secreto de firma resguardado fuera del código; la orden nunca se marca como pagada sin una confirmación válida |
