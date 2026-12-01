# Introducción

## Propósito del documento

Este documento describe la arquitectura de software del sistema **Carrito web con pago en línea**. Presenta su contexto, vistas, componentes, interfaces, decisiones y riesgos, para que desarrollo, operación, seguridad, mantenimiento y las áreas funcionales comprendan cómo está estructurado el sistema y por qué.

## Descripción breve del sistema

El sistema es un portal web en el que la persona compradora consulta un catálogo de productos, servicios o trámites, los agrega a un carrito, genera una orden con su total calculado y la paga mediante un Motor de Pagos externo. Al confirmarse el pago, el sistema emite un comprobante y solicita la factura y la notificación correspondientes.

## Importancia de documentar su arquitectura

El sistema coordina datos que cambian de forma independiente: precios en el catálogo, existencias en inventario y estados de pago en un proveedor externo. Si estas fuentes no se mantienen alineadas, una persona puede pagar un precio distinto al mostrado, comprar un artículo agotado o recibir como exitoso un pago no confirmado. Documentar la arquitectura hace explícitas las decisiones que evitan estas inconsistencias, establece un vocabulario común entre las áreas involucradas y permite evaluar el impacto de cambios futuros, como sustituir el proveedor de pagos.
