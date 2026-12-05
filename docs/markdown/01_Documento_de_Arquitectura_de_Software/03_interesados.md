# Interesados

| Interesado | Necesidad o preocupación | Pregunta arquitectónica | Vista o información requerida |
|------------|--------------------------|-------------------------|-------------------------------|
| Persona compradora | Pagar el precio que vio, sin cobros duplicados, y recibir su comprobante | ¿Cómo se garantiza que el total pagado coincide con el mostrado y que un pago no se registra dos veces? | Flujo crítico; ADR-02 y ADR-03; escenario de Consistencia |
| Administración de catálogo | Que los cambios de precio y productos se reflejen sin afectar órdenes ya generadas | ¿Qué componente es dueño del precio y en qué momento se congela para una orden? | Vista de módulos; catálogo de C2 y C5; ADR-03 |
| Área comercial | Que el portal esté disponible y que una falla del pago no detenga la consulta y el carrito | ¿Qué partes siguen operando si el Motor de Pagos no responde? | Vista de componentes y conectores; vista de despliegue; escenario de Disponibilidad |
| Tesorería | Que cada orden pagada corresponda a un cobro confirmado por el proveedor financiero | ¿Cómo se confirma un pago y cómo se vincula la orden con la operación del Motor de Pagos y la factura? | Interfaz *Webhook de Confirmación de Pago*; catálogo de C6 y C7; vista de contexto |
| Soporte y seguridad | Proteger datos de pago y personales, y rastrear el estado de cada orden ante aclaraciones | ¿Dónde se procesan los datos de pago, cómo se validan las notificaciones externas y qué zonas de red separan los componentes? | Vista de despliegue; ADR-01; interfaces; matriz de riesgos |
