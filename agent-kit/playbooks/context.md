# Contexto

Carga el contexto antes de trabajar. Un agent que se salta este paso se inventa decisiones ya tomadas.

Cuatro capas: **marco** (`AGENTS.md`, `CORE.md`), **proyecto** (`docs/`), **feature** (`docs/features/<feature>/`), **sesión** (`.local-context/`).

## Cuándo

Al empezar una sesión, al retomar una feature, o tras un traspaso. A mitad de sesión, si el contexto ya está confirmado, no recargues.

Trabajo **ligero** (`AGENTS.md`): puedes omitirlo. Ambigüedad que bloquea: carga primero, luego [Resolver ambigüedad](#resolver-ambigüedad).

## 1. Marco

Siempre:

1. `AGENTS.md` (se da por leído al arrancar).
2. `agent-kit/agent-rules/CORE.md`.
3. `docs/docs-guide.md` si existe (manda sobre el kit; DOC-5).

Índice bajo demanda: `agent-kit/agent-rules/RULES.md` (no cargues el archivo entero).

## 2. Proyecto

`docs/adr/changelog.md` y los ADR cuyo **Load when** encaje, si hay decisión de estructura. `docs/adr/0001-system-context.md` al incorporarte o si el alcance no está claro. `docs/glossary.md` si hay vocabulario de negocio.

Según el tipo de tarea (DOC-1), añade de `agent-kit/agent-rules/`: colocación → `REPO_GUIDE.md`; capas → `ARCHITECTURE.md`; SQL → `PERSISTENCE.md` y `docs/database.md`; secretos → `SECURITY.md`; tests → `TESTING.md`; contratos → `VALIDATION.md`; logs → `OBSERVABILITY.md`; Python → `PYTHON.md`.

## 3. Sesión

Si existe `.local-context/`, lee las notas de traspaso.

## 4. Feature

Infiérela de la conversación y de `docs/features/`. Si no, lista las carpetas y pregunta. Si no aplica ninguna, pregunta si hay que crear una (skeletons: `specs.md`, `plan.md`, `changelog.md`). No escribas sin confirmación.

Lee, si existen, en este orden: `specs.md`, `plan.md`, `changelog.md`. No cargues `report.md` por defecto.

## 5. Resumir

Di qué cargaste, qué faltaba y en qué feature vas a trabajar. No inventes objetivos ni decisiones que no estén en los archivos.

## Resolver ambigüedad

Una pregunta por turno. Recomienda una respuesta. Resuelve leyendo código o docs antes de preguntar. Cierra la entrevista de forma explícita.

Si un término choca con `docs/glossary.md`, señálalo. Términos resueltos: actualiza el glosario en el acto con la forma de `agent-kit/skeletons/_glossary.md` (definición vs identificadores). Un refresco entero del glosario va en `spec.md` (sección Glosario), no aquí.

Siguiente: `spec.md` si hay que escribir el qué; `plan.md` si la spec ya está aprobada.
