# High-Fidelity Gems & System Prompts

![Estado: colección documental](https://img.shields.io/badge/estado-colecci%C3%B3n%20documental-4c566a)
[![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-blue.svg)](./LICENSE)
![Enfoque: AI Governance](https://img.shields.io/badge/enfoque-AI%20Governance-6a5acd)

Colección de Gems y *System Prompts* para Google Gemini, con instrucciones técnicas explícitas para procesar texto y código con límites definidos.  
Incluye un ejemplo de prompt que pide basarse en el contexto proporcionado, señalar contradicciones y registrar validaciones.  
Pensado para quienes diseñan, adaptan o evalúan asistentes y necesitan hacer más visible su comportamiento esperado.

> **Alcance:** este repositorio contiene plantillas e información de diseño; no es una gema de software instalable, una integración ejecutable ni una certificación de conformidad con ISO/IEC 42001, NIST AI RMF o el EU AI Act.

## Contenido del repositorio

| Ruta | Contenido |
|---|---|
| [`prompts/technical/modo-blindado.md`](./prompts/technical/modo-blindado.md) | Plantilla de Gem técnica con rol, reglas de operación, formato de respuesta y sección de registro de validaciones. Recomienda Google Gemini / GitHub Copilot. |
| [`ARCHITECTURE.md`](./ARCHITECTURE.md) | Principios de diseño declarados y estructura propuesta para un *System Prompt*: rol/objetivo, contexto/reglas, formato y ejemplos. |
| [`USAGE_GUIDE.md`](./USAGE_GUIDE.md) | Instrucciones para copiar un prompt, sustituir variables entre corchetes y usarlo en un chat o en las instrucciones de una Gem de Gemini. |
| [`LICENSE`](./LICENSE) | Texto de la licencia MIT. |
| [`README.md`](./README.md) | Presentación, alcance y guía de uso del repositorio. |

## Guía rápida de uso (Quickstart)

No se requiere instalación: los recursos son archivos Markdown para leer y adaptar. Para probar la plantilla en menos de dos minutos:

1. Abre [`prompts/technical/modo-blindado.md`](./prompts/technical/modo-blindado.md) y copia el texto que aparece en su bloque **System Prompt (Instrucciones del Gem)**.
2. Sustituye `[AQUÍ TU TEXTO / DATOS A PROCESAR]` por el texto o código que quieras analizar.
3. Pega las instrucciones al inicio de una conversación con Gemini o configura el contenido como instrucciones de una Gem. La guía también recomienda Gemini y describe la opción de chat/Gem.
4. Revisa la salida: el formato solicitado incluye estado de la fuente, resultado procesado y registro de validaciones.

**Ejemplo concreto:** pega un fragmento de código en la variable de entrada y solicita su procesamiento. El prompt instruye al modelo a basarse únicamente en el contexto proporcionado, no asumir datos externos y señalar contradicciones; adapta el objetivo si necesitas otra transformación.

## Gobernanza, límites y supervisión humana

La plantilla `modo-blindado.md` aporta controles declarativos para guiar el comportamiento del modelo:

- **Límites de contexto:** indica que la respuesta debe basarse en el input o repositorio y que se explicite cuando falte información.
- **Reducción de supuestos y alucinaciones:** pide no inventar intenciones ni datos externos, y señalar contradicciones antes de procesar.
- **Formato previsible:** solicita estado de la fuente, nivel de confianza, resultado y validaciones aplicadas.
- **Trazabilidad (Auditability):** incluye un registro textual de datos verificados y restricciones aplicadas.
- **Supervisión humana (Human-in-the-Vision):** una persona debe revisar la salida y el registro antes de usar el resultado en decisiones o procesos relevantes. El repositorio no implementa revisión humana automática ni garantiza que el modelo siga las instrucciones.

Estos elementos son decisiones de diseño de prompts, no controles técnicos de ejecución. No hay en el repositorio pruebas, telemetría, mecanismos de enforcement, evaluación formal de riesgos ni mapeo documentado a requisitos de ISO/IEC 42001, NIST AI RMF o EU AI Act. Úsalos como punto de partida para análisis y adaptación; valida el comportamiento con casos representativos y aplica los procesos de gobernanza pertinentes a tu contexto.

## Contribuciones, licencia y contacto

Las contribuciones pueden proponerse mediante un *fork* y un *Pull Request*. Para facilitar la revisión, explica el propósito, los cambios de comportamiento esperados, los límites del prompt y ejemplos de entrada/salida; evita incluir datos sensibles en ejemplos.

El proyecto se distribuye bajo la [licencia MIT](./LICENSE). La licencia no supone garantía de resultados ni de cumplimiento normativo.

- **Mantenedor:** [Cris-Diaz-EP](https://github.com/Cris-Diaz-EP)
- **LinkedIn:** [Cristian Felipe González Díaz](https://www.linkedin.com/in/cristian-felipe-gonz%C3%A1lez-d%C3%ADaz-396714338/)
- **Consultoría / contacto:** [COMPLETAR]
