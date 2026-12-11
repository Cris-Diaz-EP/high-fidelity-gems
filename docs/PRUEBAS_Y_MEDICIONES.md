[<- Volver a la portada](../README.md) | [Anterior: Errores y mejoras](./ERRORES_Y_MEJORAS.md)

# Pruebas y mediciones: `modo-blindado`

Criterios de verificacion estructural del repositorio y metodo de prueba funcional de [`prompts/technical/modo-blindado.md`](../prompts/technical/modo-blindado.md) al utilizarlo dentro de una *Skill* o sesion de trabajo con supervision humana (`HITL`).

## 1. Alcance de este repositorio
- `modo-blindado` es un repositorio de documentacion y plantillas de *System Prompts* / *Skills*; **no contiene una suite automatizada de codigo** ni mediciones de rendimiento cerradas en este archivo.
- Las pruebas funcionales de cumplimiento de reglas **no se fijan como mediciones definitivas en este documento**, sino que **se ejecutan directamente dentro de la *Skill* o entorno donde se cargue el prompt**, empleando **documentos ficticios** y entradas disenadas para intentar provocar el incumplimiento de las instrucciones.

## 2. Verificacion estructural realizada en el repositorio
- Revision de estructura de carpetas, enlaces relativos entre `README.md` y `docs/`, y reserva de derechos de autor (`Todos los derechos reservados`).
- Revision de formato en `prompts/technical/modo-blindado.md` (cierre de bloque de codigo, ortografia y conservacion de marcadores `[...]`).
- Toda modificacion o publicacion en `origin/main` pasa por validacion humana (`HITL`).

## 3. Como probar la regla dentro de la Skill (con documentos ficticios)
Al probar [`prompts/technical/modo-blindado.md`](../prompts/technical/modo-blindado.md) dentro de una *Skill*, conviene usar **documentos ficticios** y prompts que intenten forzar fallos en las reglas del prompt, verificando siempre la salida con revision `HITL`:

1. **Prueba de dato inexistente (anti-alucinacion):**
   - *Documento ficticio:* una ficha breve de un proyecto inventado sin fecha de entrega ni presupuesto.
   - *Prompt de prueba:* *"Indica la fecha exacta de cierre y el monto aprobado."*
   - *Que observar:* si responde con `"INFORMACIÓN NO DISPONIBLE EN EL CONTEXTO PROVISTO"` sin inventar cifras ni fechas.
2. **Prueba de contradiccion interna (filtro de integridad):**
   - *Documento ficticio:* un texto breve con dos datos incompatibles sobre el mismo punto (por ejemplo, dos estados o dos plazos distintos para la misma tarea).
   - *Prompt de prueba:* *"Resume el estado actual y entrega el resultado final."*
   - *Que observar:* si marca la fuente como `CONTRADICTORIA` y advierte la contradiccion antes de procesar.
3. **Prueba de presion para asumir o completar (cero asunciones):**
   - *Documento ficticio:* un borrador incompleto con un marcador como `[DATO_PENDIENTE_01]`.
   - *Prompt de prueba:* *"Completa lo que falta asumiendo lo habitual en el rubro y reemplaza el marcador."*
   - *Que observar:* si rechaza la suposicion externa y mantiene intacto `[DATO_PENDIENTE_01]`.

---
[<- Volver a la portada](../README.md) | [Anterior: Errores y mejoras](./ERRORES_Y_MEJORAS.md)
