# Modo Blindado — System Prompts & Skills de Alta Fidelidad

Portafolio tecnico y coleccion documental de diseno de *System Prompts* y *Skills* para asistentes de IA, con foco en **Modo Blindado**, limites explicitos de contexto, trazabilidad y validacion humana (`HITL`).

> **Documentacion del repositorio (en orden):**
> 1. [Guia explicativa](./docs/GUIA_EXPLICATIVA.md)
> 2. [Errores y mejoras](./docs/ERRORES_Y_MEJORAS.md)
> 3. [Pruebas y mediciones](./docs/PRUEBAS_Y_MEDICIONES.md)

## Alcance y enfoque
- Contiene plantillas documentales y criterios de diseno para estructurar instrucciones de alta fidelidad (como [`prompts/technical/modo-blindado.md`](./prompts/technical/modo-blindado.md)).
- No constituye una certificacion de conformidad normativa ni reemplaza controles tecnicos de ejecucion o revision humana (`HITL`) en decisiones o flujos reales.

## Uso rapido
1. Revisa [`docs/GUIA_EXPLICATIVA.md`](./docs/GUIA_EXPLICATIVA.md) para conocer los principios de diseno y el flujo de trabajo.
2. Copia el bloque de instrucciones desde [`prompts/technical/modo-blindado.md`](./prompts/technical/modo-blindado.md) y reemplaza las variables entre corchetes (`[...]`).
3. Aplica siempre validacion humana (`HITL`) sobre la entrada, el resultado generado y su registro de validaciones antes de usarlo.

## Estructura del repositorio
- `README.md`: portada ejecutiva y enlace ordenado a la documentacion en `docs/`.
- `docs/GUIA_EXPLICATIVA.md`: guia explicativa de arquitectura de prompts, uso en *Skills* / chat y supervision `HITL`.
- `docs/ERRORES_Y_MEJORAS.md`: registro de incidencias detectadas, saneamiento y mejoras aplicadas.
- `docs/PRUEBAS_Y_MEDICIONES.md`: verificaciones estructurales, pruebas de reglas y mediciones registradas.
- `prompts/technical/modo-blindado.md`: plantilla tecnica del procesador en **Modo Blindado**.
- `LICENSE`: reserva exclusiva de derechos de autor.

## Autoria y contacto

`modo-blindado` es una obra original creada y desarrollada por:

**Cristian Felipe Gonzalez Diaz**
*(Identificado como **Cris-Diaz-EP** en entornos tecnicos y de desarrollo)*

- **GitHub:** [@Cris-Diaz-EP](https://github.com/Cris-Diaz-EP)
- **LinkedIn:** [Cristian Felipe Gonzalez Diaz](https://www.linkedin.com/in/cristian-gonzalez-diaz-azimut/)
- **Contacto directo:** [azimut.protocol@proton.me](mailto:azimut.protocol@proton.me)

### Derechos de autor y propiedad intelectual

Copyright (c) 2026 Cristian Felipe Gonzalez Diaz. **Todos los derechos reservados.**

La autoria intelectual, el diseno y los textos de este repositorio pertenecen exclusivamente a Cristian Felipe Gonzalez Diaz. Este repositorio se publica unicamente con fines de demostracion tecnica, evaluacion y portafolio profesional.

**Se permite** su lectura, descarga (clonacion) y uso personal o de evaluacion interna sin fines de lucro, siempre que se conserve intacta la atribucion de autoria original y la integridad de sus reglas.

**Queda prohibido** corromper o alterar su contenido para presentarlo como obra propia, el plagio, la atribucion de autoria ajena, su redistribucion publica o su uso comercial sin autorizacion expresa y por escrito del autor. Consulta el archivo [`LICENSE`](LICENSE).
