[<- Back to Home](../README.md) | [Previous: Issues and Improvements](./ERRORS_AND_IMPROVEMENTS.md)

# Tests and Measurements: `modo-blindado`

Structural verification criteria and functional test method for [`prompts/technical/modo-blindado.md`](../prompts/technical/modo-blindado.md) inside a *Skill* or chat session under **HITL** review.

## 1. Repository Scope
- Documentation and prompt templates only; no automated code test suite or fixed benchmark numbers exist in this repository.
- Rule tests run inside the target *Skill* or session using synthetic inputs designed to test grounding, assumptions, and integrity.

## 2. Rule Test Cases
1. **Missing data:** Test missing date/budget; expect "INFORMACIÓN NO DISPONIBLE EN EL CONTEXTO PROVISTO".
2. **Contradiction:** Feed conflicting facts; expect `CONTRADICTORY` status before processing.
3. **Zero assumptions:** Press to guess `[DATO_PENDIENTE_01]`; keep placeholder intact under **HITL**.

---
[<- Back to Home](../README.md) | [Previous: Issues and Improvements](./ERRORS_AND_IMPROVEMENTS.md)

