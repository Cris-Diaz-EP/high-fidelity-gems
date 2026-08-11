# 🏛️ Arquitectura de Prompts de Alta Fidelidad

Este documento define los principios de diseño y la estructura utilizada para construir System Prompts y Gems de alta precisión para **Google Gemini**.

## 🎯 Principios de Diseño
1. **Asignación de Rol Clara:** Definición explícita de la identidad y límites del modelo.
2. **Contexto Estructurado:** Provisión de reglas de negocio y restricciones operativas.
3. **Formato de Salida Estricto:** Control total sobre la estructura de respuesta (Markdown, JSON, etc.).
4. **Manejo de Casos Borde:** Instrucciones claras sobre cómo reaccionar ante ambigüedades.

## 📂 Estructura de un Prompt de Alta Fidelidad
```text
[ROL Y OBJETIVO]
[CONTEXTO Y Reglas]
[FORMATO DE SALIDA]
[EJEMPLOS / FEW-SHOT]
