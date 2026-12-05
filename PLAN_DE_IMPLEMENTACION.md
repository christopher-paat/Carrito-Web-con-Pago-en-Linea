# Plan de implementación de la documentación arquitectónica

**Sistema:** Carrito web con pago en línea (Opción 2, dificultad media)
**Actividad:** Actividad Final de Arquitecturas de Software. Valor: 35 puntos. Duración: una semana y media.
**Entregables:** Documento `.docx` (12 a 20 páginas) + 5 diagramas `.drawio` editables + `.zip` con los editables.

> **Enfoque:** cada sección del documento se escribe en **Markdown**, en un archivo por sección y versionado en Git. Al final se genera el PDF con **pdu**, que también exporta los diagramas `.drawio`. Así el equipo trabaja en paralelo, revisa los cambios con *diffs* y mantiene **una sola fuente de terminología**.

---

## 1. Análisis del documento de la actividad

### 1.1 Qué se evalúa
La capacidad de **explicar y justificar** una arquitectura de forma coherente y trazable. No se evalúa la cantidad de tecnologías ni se pide programar.

### 1.2 Restricciones duras (Delimitación obligatoria, §5)

| # | Restricción | Valor exigido |
|---|-------------|---------------|
| 1 | Funciones principales | **Máximo 5** |
| 2 | Componentes arquitectónicos | **Exactamente 7**, con los mismos nombres en todo |
| 3 | Sistemas externos | **Entre 3 y 5** |
| 4 | Atributos de calidad | **Exactamente 3**, con un escenario medible cada uno |
| 5 | Decisiones arquitectónicas | **Exactamente 3** |
| 6 | Flujo crítico | **1** |
| 7 | Riesgo principal | **1**, más 2 adicionales en la sección de riesgos |
| — | Fuera de alcance | Declararlo explícitamente |
| — | Interfaces | Al menos 2 |
| — | Puntos de variación | Al menos 1 |
| — | Interesados | Al menos 5 |

### 1.3 Reglas de diagramas (§6 y §9)
- Un `.drawio` por vista: contexto, módulos, componentes y conectores, despliegue. Uno más para el flujo crítico si se dibuja.
- Cada diagrama lleva **título, propósito, leyenda** (si usa colores o tipos de línea) y **conectores etiquetados** con la acción, el protocolo o el dato que se intercambia.
- **No mezclar familias de vistas** en un mismo diagrama.
- Exportar a PNG o SVG legible para insertarlo en el DOCX.
- No incluir clases ni código, salvo que sea indispensable para una interfaz crítica.

### 1.4 Rúbrica y dónde se gana cada punto

| Criterio | Pts | Sección Markdown que lo cubre |
|----------|----:|-------------------------------|
| Contexto, alcance e interesados | 2 | `02`, `03` |
| Atributos y escenarios de calidad | 3 | `04` |
| Vista de contexto | 4 | `05` + `01-contexto.drawio` |
| Vista de módulos | 5 | `06` + `02-modulos.drawio` |
| Componentes y conectores | 5 | `07` + `03-componentes-conectores.drawio` |
| Vista de despliegue | 4 | `08` + `04-despliegue.drawio` |
| Catálogo e interfaces | 4 | `09`, `10` |
| Flujo crítico | 2 | `11` + `05-flujo-critico.drawio` |
| Decisiones y variabilidad | 3 | `12`–`14`, `15` |
| Riesgos, coherencia y calidad documental | 3 | `16` + revisión cruzada (§6 de este plan) |

> Las **vistas de módulos y de componentes y conectores suman 10 de 35 puntos**. Conviene dedicarles más tiempo y revisión.

---

## 2. Propuesta de organización de carpetas

La estructura sigue la convención de **pdu** (Procesador Universal de Documentos): cada subcarpeta de `docs/markdown/` genera un PDF, sus `.md` se concatenan en orden alfabético (con salto de página entre archivos) y los diagramas `.drawio` viven en `docs/diagramas/`, desde donde pdu los exporta al generar el documento. Hay un único glosario como fuente de verdad.

```
Carrito-Web-con-Pago-en-Linea/
├── README.md                          # Qué es el repo, cómo generar el PDF
├── PLAN_DE_IMPLEMENTACION.md          # Este documento
│
├── docs/
│   ├── diagramas/                     # Editables .drawio (pdu los exporta; van al .zip)
│   │   ├── 01-contexto.drawio
│   │   ├── 02-modulos.drawio
│   │   ├── 03-componentes-conectores.drawio
│   │   ├── 04-despliegue.drawio
│   │   └── 05-flujo-critico.drawio
│   │
│   ├── markdown/
│   │   └── 01_Documento_de_Arquitectura_de_Software/   # -> 01_Documento_de_Arquitectura_de_Software.pdf
│   │       ├── 00_portada.md                           # §7.1 (y estilos del PDF)
│   │       ├── 01_introduccion.md                      # §7.2
│   │       ├── 02_contexto_y_alcance.md                # §7.3 (incluye "fuera de alcance")
│   │       ├── 03_interesados.md                       # §7.4 (plantilla 8.1)
│   │       ├── 04_atributos_de_calidad.md              # §7.5 (plantilla 8.2)
│   │       ├── 05_vista_de_contexto.md                 # §7.6
│   │       ├── 06_vista_de_modulos.md                  # §7.7
│   │       ├── 07_vista_de_componentes_y_conectores.md # §7.8
│   │       ├── 08_vista_de_despliegue.md               # §7.9
│   │       ├── 09_catalogo_de_componentes.md           # §7.10 (7 fichas, plantilla 8.3)
│   │       ├── 10_interfaces.md                        # §7.11 (≥2 fichas, plantilla 8.4)
│   │       ├── 11_flujo_critico.md                     # §7.12
│   │       ├── 12_adr_01_checkout_alojado.md           # §7.13 (plantilla 8.5), un ADR por archivo
│   │       ├── 13_adr_02_confirmacion_asincrona_idempotente.md
│   │       ├── 14_adr_03_congelar_precio_y_reservar_inventario.md
│   │       ├── 15_variabilidad.md                      # §7.14
│   │       ├── 16_riesgos.md                           # §7.15 (plantilla 8.6)
│   │       ├── 17_arquitectura_prescriptiva.md         # §7.16
│   │       ├── 18_conclusiones.md                      # §7.17
│   │       └── 19_referencias_y_anexos.md              # §7.18
│   │
│   └── extras/
│       └── glosario.md                # Fuente de verdad: 7 componentes, 5 externos, términos (no va al PDF)
│
├── out/                               # Salida de pdu: PDF y diagramas exportados (versionada)
└── entrega/                           # Productos finales: PDF y ZIP (ignorados por git)
    ├── Equipo##_CarritoWebPagoEnLinea_ProyectoFinal.pdf
    └── Equipo##_Diagramas.zip
```

**Convenciones**
- Archivos del documento con prefijo `NN_` y en `snake_case`, sin acentos ni espacios: el orden alfabético es el orden del PDF. Si se agrega una sección en medio, se renumeran las siguientes.
- Los diagramas se referencian solo por nombre, `![Vista de contexto](01-contexto.drawio)`, y cada uno va en su propia hoja (horizontal para los anchos). pdu exporta solo la primera página del `.drawio`.
- Los enlaces entre `.md` no se usan dentro del documento: al concatenarse en un PDF dejan de funcionar. Las referencias cruzadas se escriben como texto (ADR-01, I1, R1…).
- Los nombres de componentes y sistemas externos se copian **solo** de `docs/extras/glosario.md`. Si cambia un nombre, se cambia ahí primero y luego en todo el repositorio (buscar y reemplazar).
- `out/` (versionada) y `entrega/` se regeneran con pdu; no se editan a mano.

---

## 3. Ficha de delimitación propuesta (borrador para el punto 1)

> Es una propuesta inicial para que el equipo la discuta, ajuste y **congele** en el punto 1. Después de congelarla, no se agregan ni se renombran elementos.

### 3.1 Funciones principales (5)
1. **F1** Consultar el catálogo de productos o servicios.
2. **F2** Administrar artículos y cantidades del carrito.
3. **F3** Calcular subtotal, impuestos, descuentos y total.
4. **F4** Registrar la orden e iniciar el pago.
5. **F5** Confirmar la operación y generar el comprobante.

**Fuera de alcance:** devoluciones y reembolsos, envíos y logística, programas de lealtad, recomendaciones personalizadas, gestión de proveedores, panel analítico comercial, app móvil nativa y conciliación contable (es responsabilidad de Tesorería y Facturación).

### 3.2 Siete componentes arquitectónicos

| # | Componente | Responsabilidad | Función |
|---|-----------|-----------------|---------|
| C1 | **Portal Web** | Interfaz del comprador (SPA): catálogo, carrito, checkout, comprobante | F1–F5 |
| C2 | **Servicio de Catálogo** | Productos, precios vigentes y consulta de disponibilidad | F1 |
| C3 | **Servicio de Carrito** | Artículos y cantidades por sesión o usuario | F2 |
| C4 | **Servicio de Cálculo de Totales** | Reglas de impuestos y descuentos; total final | F3 |
| C5 | **Servicio de Órdenes** | Crear la orden con precios congelados y mantener su máquina de estados | F4, F5 |
| C6 | **Servicio de Pagos** | Adaptador hacia el motor de pagos; recibe *webhooks*; idempotencia | F4, F5 |
| C7 | **Servicio de Comprobantes** | Generar el comprobante y solicitar la factura y la notificación | F5 |

> **Decisión de modelado que hay que fijar en el punto 1:** las bases de datos se tratan como **almacenes de datos de cada servicio**, no como componentes. Se dibujan en las vistas de componentes y conectores y de despliegue, pero no se cuentan entre los 7. Esto debe quedar escrito en el glosario.

### 3.3 Sistemas externos (5)
**Motor de Pagos** (pasarela), **Sistema de Inventario**, **Sistema de Facturación**, **Proveedor de Identidad**, **Servicio de Notificaciones** (correo o SMS).

### 3.4 Tres atributos de calidad prioritarios

| Atributo | Por qué es prioritario | Escenario medible (borrador) |
|----------|------------------------|------------------------------|
| **Consistencia** | Es el riesgo principal que señala la guía | Ante un *webhook* duplicado o tardío del Motor de Pagos, el 100 % de las órdenes quedan en un solo estado final correcto y ninguna orden pagada queda en "pendiente" más de 5 minutos (gracias a la consulta de estado de respaldo). |
| **Seguridad** | Se manejan pagos y datos personales | El sistema nunca recibe ni almacena datos de tarjeta. El 100 % de los *webhooks* sin firma válida se rechazan con HTTP 401 y quedan registrados. |
| **Disponibilidad** | Una caída del checkout significa ventas perdidas | Si el Motor de Pagos no está disponible, el catálogo y el carrito siguen operando, y el checkout muestra un mensaje en menos de 3 s, sin crear órdenes huérfanas. Objetivo: 99.5 % mensual. |

### 3.5 Tres decisiones arquitectónicas (ADR)
- **ADR-01: Checkout alojado por la pasarela (redirección o tokenización).** Atiende Seguridad y reduce el alcance PCI-DSS.
- **ADR-02: Confirmación asíncrona por *webhook*, con clave de idempotencia y consulta de estado de respaldo.** Atiende Consistencia.
- **ADR-03: Congelar el precio y reservar inventario temporalmente al crear la orden.** Atiende Consistencia entre el carrito, la orden y el proveedor.

### 3.6 Flujo crítico
**Checkout de extremo a extremo:** Carrito → cálculo del total → crear la orden (precio congelado y reserva) → iniciar el pago → redirección al Motor de Pagos → *webhook* de confirmación → orden en estado "Pagada" → comprobante → notificación.
Se documentan tres caminos de error: pago rechazado, *webhook* que no llega (expira la reserva o se consulta el estado) y precio que cambió entre el carrito y la orden.

### 3.7 Riesgos
- **Principal:** inconsistencia del precio, la disponibilidad o el estado del pago entre el carrito, la orden y el proveedor financiero.
- **Adicional 1:** indisponibilidad o latencia alta del Motor de Pagos.
- **Adicional 2:** *webhooks* falsificados o repetidos que marcan como pagada una orden que no se pagó.

### 3.8 Punto de variación
**Proveedor de pagos.** El elemento estable es el puerto `ProcesadorDePago` dentro del Servicio de Pagos. Las alternativas son la Pasarela A, la Pasarela B o pago en tienda. La regla para agregar una opción nueva: implementar el adaptador, mapear sus estados a la máquina de estados de la orden y validar la firma de sus *webhooks*.

### 3.9 Arquitectura actual o propuesta
Es un sistema nuevo, así que se declara que la arquitectura es **prescriptiva**.

---

## 4. Plan de trabajo por puntos

El trabajo se organiza por **puntos**. Un punto se cierra cuando cumple su criterio de terminado. Se avanzan en orden porque cada uno usa lo definido en el anterior; dentro de un punto, los archivos pueden repartirse.

| Punto | Actividad | Archivos producidos | Criterio de terminado |
|-------|-----------|---------------------|-----------------------|
| **1** | Delimitación: estructura de carpetas, glosario, contexto y alcance, portada | `extras/glosario.md`, `02_contexto_y_alcance.md`, `00_portada.md` | Glosario aprobado y congelado: 5 funciones, 7 componentes, 5 externos, 3 atributos, 3 decisiones, 1 flujo crítico y 1 riesgo principal. |
| **2** | Introducción, interesados, atributos y escenarios, vista de contexto | `01`, `03`, `04`, `05`, `01-contexto.drawio` | ≥5 interesados con pregunta arquitectónica. 3 escenarios medibles. Contexto con 5 externos y relaciones etiquetadas. |
| **3** | Vista de módulos y vista de componentes y conectores. Catálogo preliminar. | `06`, `07`, `09` (borrador), `02-modulos.drawio`, `03-componentes-conectores.drawio` | Exactamente 7 componentes. Dependencias permitidas explícitas. Comunicación síncrona y asíncrona distinguida en la leyenda. |
| **4** | Despliegue, interfaces y flujo crítico | `08`, `10`, `11`, `04-despliegue.drawio`, `05-flujo-critico.drawio` | Nodos, zonas (DMZ, red privada) y ambientes. 2 interfaces completas (por ejemplo, *API Iniciar Pago* y *Webhook de Confirmación*). Flujo con errores. |
| **5** | Decisiones, variabilidad y riesgos | `12`–`14` (ADR-01..03), `15`, `16` | Cada ADR enlaza un atributo y un escenario. Matriz de riesgos con probabilidad, impacto y tratamiento. |
| **6** | Integración: completar el catálogo, sección 12, conclusiones y referencias. Revisar el PDF generado. | `09` (final), `17`, `18`, `19` | El documento se ensambla sin huecos. |
| **7** | Revisión cruzada, generación del PDF y del ZIP, entrega | `entrega/*.pdf`, `entrega/*.zip` | Lista de verificación §13 al 100 %. |

---

## 5. Contenido mínimo por archivo (plantillas)

Cada archivo de `docs/markdown/01_Documento_de_Arquitectura_de_Software/` debe responder a lo que pide su sección de la guía:

- **Vistas (`05`–`08`):** título, **propósito**, diagrama en hoja propia (`![...](XX.drawio)`, solo el nombre del archivo de `docs/diagramas/`), **leyenda**, descripción de los elementos y las relaciones, y la decisión o atributo que la vista evidencia.
- **Catálogo (`09`):** 7 fichas con los campos Nombre, Tipo, Responsabilidad, Interfaces, Información manejada, Dependencias, Restricciones y Atributo favorecido.
- **Interfaces (`10`):** Nombre y propósito, Proveedor, Consumidor, Entradas, Resultado, Protocolo, Validaciones, Errores y Seguridad.
- **ADR (`12`–`14`):** Contexto, Alternativas, Decisión, Justificación, Consecuencias positivas, Riesgos o desventajas y Atributos afectados.
- **Riesgos (`16`):** tabla con Riesgo, Probabilidad, Impacto, Elemento afectado y Tratamiento.

---

## 6. Trazabilidad y control de coherencia

La guía exige que todo sea coherente y trazable. Para lograrlo:

1. **Matriz de trazabilidad** (anexo en `19_referencias_y_anexos.md`):

   | Atributo | Escenario | ADR | Componentes | Riesgo | Evidencia (vista o flujo) |
   |----------|-----------|-----|-------------|--------|---------------------------|
   | Consistencia | E1 | ADR-02, ADR-03 | C5, C6 | R-principal | C&C, flujo crítico |
   | Seguridad | E2 | ADR-01 | C1, C6 | R-adicional 2 | Despliegue, Interfaz Webhook |
   | Disponibilidad | E3 | ADR-02 | C2, C3, C6 | R-adicional 1 | Despliegue, C&C |

2. **Verificación de nombres:** un comando que confirma que los 7 nombres aparecen escritos igual en todos los documentos:
   ```bash
   for c in "Portal Web" "Servicio de Catálogo" "Servicio de Carrito" \
            "Servicio de Cálculo de Totales" "Servicio de Órdenes" \
            "Servicio de Pagos" "Servicio de Comprobantes"; do
     echo "$c: $(grep -rl "$c" docs/markdown docs/diagramas | wc -l) archivos"; done
   ```
   Además, hay que revisar a mano que los `.drawio` usen las mismas etiquetas.

3. **Regla de vistas puras:** el diagrama de contexto no muestra componentes internos. El de módulos no muestra nodos. El de despliegue no muestra la secuencia del flujo.

---

## 7. Generación del PDF y del ZIP

```bash
source ~/.venv/bin/activate

# 1) Todo: exporta los .drawio (draw.io Desktop) y genera el PDF -> ./out
pdu docs

#    o solo el documento (los diagramas referenciados se exportan al generarlo)
pdu markdown docs/markdown/01_Documento_de_Arquitectura_de_Software

# 2) Copiar el PDF a entrega/ con el nombre final
cp out/01_Documento_de_Arquitectura_de_Software.pdf \
   entrega/Equipo##_CarritoWebPagoEnLinea_ProyectoFinal.pdf

# 3) Comprimir editables
cd docs/diagramas && zip ../../entrega/Equipo##_Diagramas.zip *.drawio
```

Después de generarlo, se revisa el PDF para confirmar los saltos de página, que cada diagrama sea legible en su hoja y que tenga entre **12 y 20 páginas** sin contar portada, índice, referencias ni anexos. pdu no genera índice automático; si se requiere, se agrega a mano en `00_portada.md` tras un salto de página.

---

## 8. Lista de verificación final (de la guía, §13)

- [ ] Sistema y alcance claramente indicados (incluye "fuera de alcance").
- [ ] ≤ 5 funciones principales.
- [ ] Exactamente 7 componentes con nombres idénticos en todo el documento y en los diagramas.
- [ ] Entre 3 y 5 sistemas externos.
- [ ] 3 atributos y 3 escenarios medibles.
- [ ] 4 vistas legibles que no mezclan perspectivas.
- [ ] Catálogo con 7 fichas.
- [ ] ≥ 2 interfaces documentadas.
- [ ] Flujo crítico completo, con errores.
- [ ] 3 ADR justificados.
- [ ] ≥ 1 punto de variación.
- [ ] 1 riesgo principal y 2 adicionales.
- [ ] Arquitectura declarada como prescriptiva (sistema nuevo).
- [ ] Los `.drawio` son editables y coinciden con el PDF.
- [ ] Sin datos personales ni financieros reales (usar datos ficticios en los ejemplos de interfaces).
- [ ] Fuentes referenciadas y revisión del equipo completada.
