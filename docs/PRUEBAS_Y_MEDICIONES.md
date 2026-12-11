[<- Volver a la portada](../README.md) | [Anterior: Errores y mejoras](./ERRORES_Y_MEJORAS.md)

# Pruebas y mediciones: `modo-blindado`

Registro de verificaciones estructurales, validacion de reglas de **Modo Blindado** y mediciones registradas en `modo-blindado`.

## 1. Alcance de verificacion
- **Naturaleza del repositorio:** coleccion documental y plantillas de *System Prompts* / *Skills* (sin suite `unittest` automatizada de codigo en el repositorio).
- **Verificacion aplicada:** revision estructural de archivos, integridad de bloques Markdown, saneamiento de codificacion y validacion de reglas declarativas en `prompts/technical/modo-blindado.md` bajo supervision humana (`HITL`).

## 2. Mediciones y controles registrados
| Concepto / Corte | Valor registrado | Observacion |
| :--- | :--- | :--- |
| Revision de estructura y estado Git | Rama main...origin/main verificada (10-12-2026) | Identificados README.md, LICENSE, prompts/technical/modo-blindado.md y archivos legados en raiz |
| Cadena documental estandarizada (docs/) | 3 documentos (GUIA_EXPLICATIVA.md, ERRORES_Y_MEJORAS.md, PRUEBAS_Y_MEDICIONES.md) | Enlaces cruzados alineados con README.md, identidad modo-blindado y reserva de derechos de autor |
| Control de ejecucion y aprobacion | Validacion HITL obligatoria | Toda aplicacion real de respuestas o cambios en Git pasa por revision humana previa |

## 3. Criterios de verificacion
- Cada archivo Markdown del repositorio debe mantener bloques de codigo cerrados y enlaces relativos validos.
- La plantilla `prompts/technical/modo-blindado.md` debe conservar reglas explicitas frente a datos faltantes o contradicciones sin asumir informacion externa.
- Todo cambio final o publicacion en `origin/main` requiere aprobacion **HITL** previa.

---
[<- Volver a la portada](../README.md) | [Anterior: Errores y mejoras](./ERRORES_Y_MEJORAS.md)
