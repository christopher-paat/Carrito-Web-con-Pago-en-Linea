# Contexto y alcance

## Problema que resuelve

La organización ofrece productos, servicios y trámites que hoy se cotizan y se pagan por canales separados: atención presencial, correo electrónico, transferencias y depósitos. Esto genera cuatro problemas:

- **Precios y disponibilidad desactualizados.** La persona compradora recibe una cotización que puede no coincidir con el precio vigente o con la existencia real en inventario.
- **Confirmación de pago manual y tardía.** Tesorería valida los comprobantes uno por uno, lo que retrasa la entrega y provoca errores de registro.
- **Inconsistencia entre registros.** No existe un vínculo único entre lo que se cotizó, lo que se ordenó y lo que el proveedor financiero cobró. Esto dificulta las aclaraciones y la facturación.
- **Exposición de datos financieros.** Al recibir datos de pago por canales informales, la organización asume riesgos de seguridad que no le corresponden.

## Objetivo del sistema

Ofrecer un **portal web de autoservicio** en el que la persona compradora pueda consultar el catálogo, armar un carrito, generar una orden con un total calculado de forma confiable y pagarla en línea mediante un **Motor de Pagos** externo. El sistema debe obtener la confirmación del pago y el comprobante sin intervención manual, y garantizar que **el precio, la disponibilidad y el estado del pago sean consistentes** entre el carrito, la orden y el proveedor financiero.

## Usuarios principales

| Usuario | Descripción | Interacción con el sistema |
|---------|-------------|----------------------------|
| Persona compradora | Cliente o ciudadano que adquiere un producto, servicio o trámite | Consulta el catálogo, administra el carrito, paga y descarga el comprobante |
| Administración de catálogo | Personal que mantiene productos y precios | Publica y actualiza los artículos del catálogo |
| Soporte | Personal que atiende aclaraciones | Consulta el estado de órdenes y pagos |

## Funciones principales

| ID | Función | Descripción |
|----|---------|-------------|
| F1 | Consultar catálogo | Buscar y ver productos, servicios o trámites con su precio vigente y su disponibilidad informativa. |
| F2 | Administrar artículos y cantidades del carrito | Agregar, modificar y eliminar artículos. El carrito se conserva durante la sesión y, si la persona inicia sesión, se asocia a su cuenta. |
| F3 | Calcular subtotal, impuestos, descuentos y total | Aplicar las reglas fiscales y las promociones vigentes para mostrar un desglose claro antes de pagar. |
| F4 | Registrar orden e iniciar el pago | Crear la orden con **precios congelados y reserva temporal de inventario**, y redirigir al checkout del Motor de Pagos. |
| F5 | Confirmar la operación y generar comprobante | Recibir la confirmación del Motor de Pagos, actualizar el estado de la orden, emitir el comprobante y solicitar la factura y la notificación. |

## Elementos incluidos

**Componentes del sistema** (los mismos 7 en todas las vistas; detalle en el [catálogo de componentes](06-catalogo-componentes.md)):

| ID | Componente | Funciones que soporta |
|----|-----------|-----------------------|
| C1 | Portal Web | F1–F5 |
| C2 | Servicio de Catálogo | F1 |
| C3 | Servicio de Carrito | F2 |
| C4 | Servicio de Cálculo de Totales | F3 |
| C5 | Servicio de Órdenes | F4, F5 |
| C6 | Servicio de Pagos | F4, F5 |
| C7 | Servicio de Comprobantes | F5 |

**Sistemas externos con los que se integra:**

| ID | Sistema externo | Propósito de la integración |
|----|-----------------|-----------------------------|
| E1 | Motor de Pagos | Procesar el cobro mediante checkout alojado y notificar el resultado por *webhook* |
| E2 | Sistema de Inventario | Consultar existencias y reservar o liberar unidades |
| E3 | Sistema de Facturación | Emitir la factura de una orden pagada |
| E4 | Proveedor de Identidad | Autenticar a la persona compradora y al personal interno |
| E5 | Servicio de Notificaciones | Enviar por correo la confirmación de pago y el comprobante |

## Elementos fuera del alcance

| Elemento excluido | Motivo |
|-------------------|--------|
| Devoluciones, cancelaciones con reembolso y contracargos | Requieren procesos de Tesorería y del proveedor financiero ajenos al flujo de compra |
| Envíos, logística y seguimiento de paquetes | Corresponden a otro sistema operativo |
| Conciliación contable y cierre financiero | Responsabilidad de Tesorería y del Sistema de Facturación |
| Programas de lealtad, cupones personalizados y recomendaciones | No aportan al [riesgo principal](11-riesgos.md) ni a los [atributos priorizados](04-atributos-de-calidad.md) |
| Pagos en parcialidades, multimoneda o pagos combinados | Aumentan la complejidad del estado de pago sin cambiar la arquitectura base |
| Panel analítico comercial y reportes de ventas | Se cubrirá con una plataforma de datos fuera de este sistema |
| Aplicación móvil nativa | El Portal Web será *responsive*; no se contemplan apps nativas |
| Gestión de proveedores y compras | No forma parte del proceso de venta en línea |
