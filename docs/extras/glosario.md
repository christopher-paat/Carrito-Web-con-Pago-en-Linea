<!-- FUENTE ÚNICA DE TERMINOLOGÍA. No se incluye en el PDF (vive en docs/extras/).
     Cualquier cambio de nombre se hace aquí primero y luego en docs/markdown/ y docs/diagramas/. -->

# Glosario y ficha de delimitación

> Estado: **APROBADO Y CONGELADO** (fecha: 01/12/2026 / aprobado por: christopher-paat).

## Funciones principales (máx. 5)

| ID | Función |
|----|---------|
| F1 | Consultar catálogo |
| F2 | Administrar artículos y cantidades del carrito |
| F3 | Calcular subtotal, impuestos, descuentos y total |
| F4 | Registrar orden e iniciar el pago |
| F5 | Confirmar la operación y generar comprobante |

## Componentes arquitectónicos (exactamente 7)

| ID | Nombre oficial | Tipo |
|----|----------------|------|
| C1 | Portal Web | Aplicación web (SPA) |
| C2 | Servicio de Catálogo | Servicio |
| C3 | Servicio de Carrito | Servicio |
| C4 | Servicio de Cálculo de Totales | Servicio |
| C5 | Servicio de Órdenes | Servicio |
| C6 | Servicio de Pagos | Servicio / adaptador |
| C7 | Servicio de Comprobantes | Servicio |

> Regla de modelado: las bases de datos son **almacenes de datos** de cada servicio y **no** cuentan como componentes.

## Sistemas externos (3–5)

| ID | Nombre oficial |
|----|----------------|
| E1 | Motor de Pagos |
| E2 | Sistema de Inventario |
| E3 | Sistema de Facturación |
| E4 | Proveedor de Identidad |
| E5 | Servicio de Notificaciones |

## Atributos de calidad (exactamente 3)

| ID | Atributo |
|----|----------|
| Q1 | Consistencia |
| Q2 | Seguridad |
| Q3 | Disponibilidad |

## Decisiones (exactamente 3)

| ID | Decisión |
|----|----------|
| [ADR-01](../markdown/01_Documento_de_Arquitectura_de_Software/12_adr_01_checkout_alojado.md) | Checkout alojado por la pasarela |
| [ADR-02](../markdown/01_Documento_de_Arquitectura_de_Software/13_adr_02_confirmacion_asincrona_idempotente.md) | Confirmación asíncrona idempotente |
| [ADR-03](../markdown/01_Documento_de_Arquitectura_de_Software/14_adr_03_congelar_precio_y_reservar_inventario.md) | Congelar precio y reservar inventario |

## Flujo crítico y riesgo principal

- **[Flujo crítico](../markdown/01_Documento_de_Arquitectura_de_Software/11_flujo_critico.md):** Checkout de extremo a extremo.
- **[Riesgo principal (R1)](../markdown/01_Documento_de_Arquitectura_de_Software/16_riesgos.md):** Inconsistencia de precio, disponibilidad o estado del pago entre carrito, orden y proveedor financiero.

## Términos

| Término | Definición |
|---------|-----------|
| Orden | |
| Comprobante | |
| Webhook | |
| Clave de idempotencia | |
