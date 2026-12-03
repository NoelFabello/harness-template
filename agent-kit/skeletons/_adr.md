# Skeleton de ADR

Al adoptar, `adopt.py` escribe **§Index** en `docs/adr/changelog.md` y **§Bootstrap** en `docs/adr/0001-system-context.md`. Cada decisión nueva copia **§Entry** a `docs/adr/NNNN-short-slug.md` y añade una fila al Index. Cuándo escribir un ADR: [`DOCUMENTATION.md`](../../agent-kit/agent-rules/DOCUMENTATION.md) DOC-10.

## §Index

# Decisiones de arquitectura

Lee este archivo y, después, solo los ADR cuyo **Load when** encaje con la tarea.

## Index

| ID | Archivo | Título | Status | Load when |
|---|---|---|---|---|
| 0001 | [0001-system-context.md](0001-system-context.md) | Contexto del sistema | accepted | Incorporación, alcance, restricciones de stack |

## [Unreleased]

### Added
-

### Decided
-

## §Entry

# ADR-NNNN: Título breve

- **Status:** proposed | accepted | deprecated | superseded by [NNNN-slug.md](NNNN-slug.md)
- **Fecha:** YYYY-MM-DD
- **Load when:** Una línea: cuándo debe leer este archivo un agent

## Contexto

Qué problema o restricción obliga a decidir. Qué alternativas se consideraron.

## Decisión

Qué se decide, en concreto. Nombra módulos, carpetas o boundaries. En desviaciones de layout: qué **añade**, **quita** o **renombra** respecto a `REPO_GUIDE.md`.

## Consecuencias

Qué se vuelve más fácil o más difícil. Qué hay que cumplir a partir de ahora.

## §Bootstrap

# ADR-0001: Contexto del sistema

- **Status:** accepted
- **Fecha:** YYYY-MM-DD
- **Load when:** Incorporación, alcance, restricciones de stack o de despliegue

## Contexto

Quién usa el sistema y qué no puede cambiar sin un ADR nuevo.

## Decisión

- **Propósito:** qué hace el sistema.
- **Stack:** tecnologías estructurales (p. ej. Python + FastAPI + SQLite).
- **Ejecución:** cómo se arranca y dónde se despliega.
- **Dominio:** uno o varios; el vocabulario va en `docs/glossary.md`.

Si el layout coincide con `REPO_GUIDE.md`, dilo aquí. Si no, un ADR desde 0002 por cada desviación. No conviertas este archivo en un mapa de código.

## Consecuencias

Primer documento para «qué tipo de proyecto es este», después de `docs/docs-guide.md`. Revisa este ADR cuando cambien el propósito o el despliegue, no en cada PR.
