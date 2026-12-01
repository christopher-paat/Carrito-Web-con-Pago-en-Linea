# Carrito-Web-con-Pago-en-Linea

Documentación arquitectónica del sistema **Carrito web con pago en línea** (Actividad Final, Arquitecturas de Software).

Ver el plan completo en [PLAN_DE_IMPLEMENTACION.md](PLAN_DE_IMPLEMENTACION.md).

## Estructura

| Carpeta | Contenido |
|---------|-----------|
| `docs/` | Secciones del DOCX en Markdown, numeradas en el orden del documento |
| `docs/00-glosario.md` | **Fuente única** de nombres: 7 componentes, sistemas externos, atributos, ADR (no va al DOCX) |
| `diagramas/fuentes/` | Diagramas editables `.drawio` (van al `.zip`) |
| `diagramas/exportados/` | PNG exportados que se insertan en el DOCX |
| `plantilla/` | Portada y `reference.docx` con estilos para Pandoc |
| `entrega/` | DOCX y ZIP finales (generados, ignorados por git) |

## Reglas rápidas

1. Los nombres de componentes y sistemas externos se copian **solo** de `docs/00-glosario.md`.
2. El PNG exportado se llama igual que su `.drawio`.
3. Un diagrama por vista; no mezclar perspectivas.
