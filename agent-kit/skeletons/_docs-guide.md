# Guía de documentación

Qué docs exige este repositorio y en qué se desvía de [`DOCUMENTATION.md`](../agent-kit/agent-rules/DOCUMENTATION.md). El orden de carga y la correspondencia con los skeletons viven allí. Las excepciones van **solo** en §3 (no hay §2). No las dupliques en `## Excepciones del proyecto` de cada archivo de `agent-rules/`.

## 1. Documentos obligatorios

| Doc | Estado | Propósito |
|---|---|---|
| `AGENTS.md` | obligatorio | Punto de entrada |
| `docs/adr/` | obligatorio | Decisiones estructurales |
| `docs/glossary.md` | obligatorio | Vocabulario |
| `docs/docs-guide.md` | obligatorio | Este archivo |
| `docs/database.md` | opcional | Obligatorio si el proyecto persiste datos |
| `docs/features/<feature>/specs.md` | opcional | Una por feature; obligatoria en trabajo no trivial |
| `docs/features/<feature>/plan.md` | opcional | Una por feature; varios slices o enfoque técnico |
| `docs/features/<feature>/report.md` | opcional | Al cerrar el ciclo |
| `docs/features/<feature>/changelog.md` | opcional | Cuando la feature ya ha cambiado |

Marca `obligatorio` solo lo que este proyecto espera. Quita las filas que no apliquen.

## 3. Excepciones específicas del proyecto

Mandan sobre el kit. Cada una, explícita. Si no aplica: `no aplica`.

- Pila / comandos (`make setup`, `make test`, `make lint`, `make format`):
- Layout:
- Persistencia:
- HTTP / API:
