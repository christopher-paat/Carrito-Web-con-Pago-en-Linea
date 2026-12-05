# Carrito-Web-con-Pago-en-Linea

Documentación arquitectónica del sistema **Carrito web con pago en línea** (Actividad Final, Arquitecturas de Software).

Ver el plan completo en [PLAN_DE_IMPLEMENTACION.md](PLAN_DE_IMPLEMENTACION.md).

## Estructura

La documentación sigue la estructura de **pdu** (Procesador Universal de Documentos):

| Carpeta | Contenido |
|---------|-----------|
| `docs/markdown/01_Documento_de_Arquitectura_de_Software/` | Secciones del documento, `NN_seccion.md`; el orden alfabético es el orden del PDF |
| `docs/diagramas/` | Diagramas editables `.drawio` (pdu los exporta al generar el PDF; van al `.zip`) |
| `docs/extras/glosario.md` | **Fuente única** de nombres: 7 componentes, sistemas externos, atributos, ADR (no va al PDF) |
| `out/` | Salida de pdu: PDF y diagramas exportados (versionada) |
| `entrega/` | PDF y ZIP finales (generados, ignorados por git) |

## Generar el documento

```bash
source ~/.venv/bin/activate
pdu docs                                                       # diagramas + PDF -> ./out
pdu markdown docs/markdown/01_Documento_de_Arquitectura_de_Software   # solo el documento
```

## Reglas rápidas

1. Los nombres de componentes y sistemas externos se copian **solo** de `docs/extras/glosario.md`.
2. Los diagramas se referencian solo por nombre: `![Vista de contexto](01-contexto.drawio)`.
3. Un diagrama por vista; no mezclar perspectivas.
