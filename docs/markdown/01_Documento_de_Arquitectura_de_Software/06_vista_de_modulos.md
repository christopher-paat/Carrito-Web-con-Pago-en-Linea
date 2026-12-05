# Vista de módulos

**Propósito:** mostrar la organización estática del software en los siete componentes, sus responsabilidades, agrupaciones y dependencias permitidas.

<div class="hoja-horizontal"></div>

## Diagrama

![Vista de módulos](02-modulos.drawio)

<div style="page-break-after: always;"></div>

## Leyenda

| Símbolo / estilo | Significado |
|------------------|-------------|
| Caja azul | Componente (módulo de software) |
| Caja gris redondeada | Agrupación funcional |
| Recuadro punteado | Capa |
| Flecha punteada «usa» | Dependencia permitida: el origen depende de la interfaz del destino |

## Descripción de elementos y relaciones

**Componentes y responsabilidades:**

| Capa / agrupación | Componente | Responsabilidad |
|-------------------|-----------|-----------------|
| Presentación | C1 Portal Web | Interfaz de la persona compradora: catálogo, carrito, checkout y comprobante |
| Servicios / Compra | C2 Servicio de Catálogo | Productos, precios vigentes y disponibilidad informativa |
| Servicios / Compra | C3 Servicio de Carrito | Artículos y cantidades por sesión o usuario |
| Servicios / Compra | C4 Servicio de Cálculo de Totales | Reglas de impuestos y descuentos; cálculo del total |
| Servicios / Orden y pago | C5 Servicio de Órdenes | Creación de la orden con precios congelados y su ciclo de estados |
| Servicios / Orden y pago | C6 Servicio de Pagos | Adaptador hacia el Motor de Pagos y recepción de su confirmación |
| Servicios / Orden y pago | C7 Servicio de Comprobantes | Emisión del comprobante y solicitud de factura y notificación |

**Reglas de dependencia:**

- Las dependencias van de la capa de presentación hacia la de servicios, nunca en sentido contrario.
- La agrupación *Orden y pago* puede depender de *Compra* (C5 lee el carrito y valida precios), pero *Compra* no depende de *Orden y pago*.
- No se permiten ciclos entre componentes. El resultado del pago llega a C5 por la interfaz de C6, no porque C6 dependa de C5.
- Solo C6 conoce al Motor de Pagos; ningún otro componente se integra directamente con él.

## Atributos y decisiones que evidencia

- **Disponibilidad:** como *Compra* no depende de *Orden y pago*, el catálogo y el carrito siguen operando aunque falle el pago (escenario de Disponibilidad).
- **Consistencia:** C5 valida el precio vigente con C2 antes de congelarlo en la orden (ADR-03).
- **Seguridad y variabilidad:** concentrar la integración con el Motor de Pagos en C6 permite sustituir al proveedor sin modificar otros componentes (guía de variabilidad).
