# High-Fidelity Prompt Architecture

This document defines the design principles and structure used to build high-precision *System Prompts* and *Skills* for AI assistants.

## Design Principles
1. **Clear Role Assignment:** Explicit definition of assistant identity, scope, and boundaries.
2. **Structured Context:** Provision of business rules and operational constraints.
3. **Strict Output Format:** Explicit control over response structure (Markdown, JSON, etc.).
4. **Edge-Case Handling:** Clear instructions on how to handle ambiguities or missing context.

## Base Structure of a High-Fidelity Prompt
```text
[ROLE AND OBJECTIVE]
[CONTEXT AND RULES]
[OUTPUT FORMAT]
[EXAMPLES / FEW-SHOT]
```
