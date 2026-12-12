[<- Back to Home](../README.md) | [Next: Issues and Improvements ->](./ERRORS_AND_IMPROVEMENTS.md)

# Explanatory Guide: `shielded-mode`

Practical guide to high-fidelity prompt architecture, using [`prompts/technical/shielded-mode.md`](../prompts/technical/shielded-mode.md), and Human-in-the-Loop (`HITL`).

## 1. High-Fidelity Design Principles
- **Clear Role Assignment:** Explicit definition of assistant identity, scope, and limits.
- **Structured Context & Rules:** Strict source grounding, zero external assumptions, and integrity filtering.
- **Strict Output Format:** Predictable output with processing summary, processed result, and audit log.
- **Edge-Case Handling:** Explicit refusal when context is missing or contradictory, without inventing data.

## 2. How to Use Locally
1. Copy the **System Prompt** block from [`prompts/technical/shielded-mode.md`](../prompts/technical/shielded-mode.md).
2. Replace bracketed placeholders (`[...]`), including `[INSERT TEXT OR DATA HERE]`, with your real input.
3. Paste at the start of a chat session or configure inside a *Skill* definition.
4. Review the output, source status, and validation log under **HITL** supervision.

---
[<- Back to Home](../README.md) | [Next: Issues and Improvements ->](./ERRORS_AND_IMPROVEMENTS.md)

