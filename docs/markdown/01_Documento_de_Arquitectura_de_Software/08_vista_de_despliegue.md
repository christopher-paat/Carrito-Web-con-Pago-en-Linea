# Vista de despliegue

**Propósito:** mostrar la asignación de componentes y datos a nodos, zonas de red y sistemas externos.

<div class="hoja-horizontal"></div>

## Diagrama

![Vista de despliegue](04-despliegue.drawio)

<div style="page-break-after: always;"></div>

## Leyenda

| Símbolo / estilo | Significado |
|------------------|-------------|
| Cubo | Nodo: dispositivo, servidor o servicio gestionado |
| Caja azul | Componente desplegado |
| Caja amarilla | Almacén de datos desplegado |
| Caja gris | Sistema externo |
| Recuadro punteado | Zona de red o ambiente |
| Flecha con etiqueta | Ruta de comunicación y su protocolo |

## Descripción de elementos y relaciones

**Nodos y asignación (ambiente de producción):**

| Zona | Nodo | Elementos desplegados |
|------|------|-----------------------|
| Internet | Navegador web | C1 Portal Web en ejecución |
| Zona pública (DMZ) | CDN / hosting estático | Archivos estáticos de C1 Portal Web |
| Zona pública (DMZ) | Balanceador de carga + WAF | Único punto de entrada; expone solo `/api/*` y `/webhooks/pagos` |
| Zona de aplicación | Clúster de aplicación | C2 a C7, cada uno en su contenedor con al menos 2 réplicas |
| Zona de aplicación | Bus de eventos | Eventos `PagoConfirmado`, `PagoRechazado` y `OrdenPagada` |
| Zona de datos | Servidor de base de datos SQL (primario + réplica) | BD Catálogo, BD Órdenes, BD Pagos y BD Comprobantes |
| Zona de datos | Caché clave-valor | Caché de carritos |
| Zona de datos | Almacenamiento de objetos | Archivos de comprobantes |

**Rutas de comunicación relevantes:**

- El navegador descarga C1 desde la CDN y consume la API a través del balanceador. Se autentica en el Proveedor de Identidad y captura los datos de pago directamente en el Motor de Pagos.
- El Motor de Pagos entra solo por `/webhooks/pagos`, que el balanceador enruta a C6.
- La salida hacia el Motor de Pagos está restringida a C6.
- El Sistema de Inventario y el Sistema de Facturación están en la red corporativa y se acceden por VPN.
- La zona de datos no tiene acceso a Internet; solo el clúster de aplicación se conecta a ella.

**Ambientes:**

| Ambiente | Diferencias con producción |
|----------|----------------------------|
| Producción | Topología mostrada en el diagrama |
| Pruebas | Misma topología, 1 réplica por servicio y *sandbox* del Motor de Pagos |
| Desarrollo | Contenedores locales con los sistemas externos simulados |

## Atributos y decisiones que evidencia

- **Seguridad:** ningún nodo del sistema recibe datos de tarjeta (ADR-01); el WAF limita las rutas públicas y la zona de datos queda aislada.
- **Disponibilidad:** las réplicas por servicio, el balanceador y la réplica en espera de la base de datos evitan puntos únicos de falla (escenario de Disponibilidad).
- **Consistencia:** el bus de eventos conserva los eventos de pago hasta que C5 los procesa, aunque C5 se reinicie (ADR-02).
