[<- Volver a la portada](../README.md) | [Siguiente: Errores y mejoras ->](./ERRORES_Y_MEJORAS.md)

# Guia explicativa: `modo-blindado`

Guia practica de arquitectura de prompts de alta fidelidad, uso de [`prompts/technical/modo-blindado.md`](../prompts/technical/modo-blindado.md) y supervision humana (`HITL`).

## 1. Principios de diseno de alta fidelidad
- **Asignacion de rol clara:** definicion explicita de la identidad, alcance y limites del asistente.
- **Contexto y reglas estructuradas:** reglas operativas directas (principio de verdad absoluta sobre el contexto, cero asunciones externas y filtro de integridad en **Modo Blindado**).
- **Formato de salida estricto:** estructura predecible con resumen de procesamiento, resultado procesado y registro de validaciones.
- **Manejo de casos borde:** respuesta explicita cuando falta informacion o existen contradicciones en la entrada, sin inventar datos externos.

## 2. Estructura base de un prompt de alta fidelidad
```text
[ROL Y OBJETIVO]
[CONTEXTO Y REGLAS]
[FORMATO DE SALIDA]
[EJEMPLOS / FEW-SHOT]
```

## 3. Como usar `modo-blindado.md` en local
1. Abre [`prompts/technical/modo-blindado.md`](../prompts/technical/modo-blindado.md) y copia el bloque de instrucciones del **System Prompt**.
2. Reemplaza las variables entre corchetes (`[...]`), incluida `[AQUI TU TEXTO / DATOS A PROCESAR]`, con los datos reales de tu caso.
3. Pega las instrucciones al inicio de la sesion o configuralas dentro de una *Skill* / instruccion de asistente para reutilizarlas con el mismo criterio.
4. Revisa la salida generada junto con el estado de la fuente y el registro de validaciones.

## 4. Supervision humana (HITL)
- Las reglas declarativas del prompt orientan la respuesta del modelo, pero no sustituyen la revision humana (`HITL`).
- Toda entrada sensible, ambigua o contradictoria y todo resultado generado deben validarse por una persona responsable antes de tomar decisiones o publicar.

---
[<- Volver a la portada](../README.md) | [Siguiente: Errores y mejoras ->](./ERRORES_Y_MEJORAS.md)
