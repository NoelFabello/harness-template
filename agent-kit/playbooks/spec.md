# Spec

Sintetiza lo ya sabido en `docs/features/<feature>/specs.md`. No entrevistes: eso es `context.md` (Resolver ambigüedad). El *cómo* va en `plan.md`.

AC = criterios de aceptación.

## Cuándo

La conversación convergió en qué construir. Trabajo **ligero** (`AGENTS.md`): no hace falta spec. Decisiones de módulos o cortes: `plan.md`.

## 1. Contexto

DOC-1. Siempre `AGENTS.md` y `CORE.md`. Extrae de `docs/docs-guide.md`, `docs/glossary.md`, la carpeta de la feature si existe, y los ADR que toquen.

## 2. Código

Lee los módulos afectados. Entidades de dominio reales para los ejemplos. Validación que ya existe: no la reespecifiques. Errores en lenguaje de dominio (§7), no rutas HTTP ni códigos de status. Huecos de glosario → §10.

Lo desconocido: `desconocido — necesita confirmación`. No inventes.

## 3. Redactar

Forma: `agent-kit/skeletons/_specs.md`.

1. Elige `Harness mode` (`standard` | `full`).
2. §7 es obligatorio. Cada flujo `Must`: forma, obligatorio, vacío/inválido, ejemplo. Sin HTTP, SQL ni clases.
3. AC de §8: `Cuando <input>, el sistema <output>`. Tipo de evidencia previsto; comandos en `plan.md` §3.
4. `ready-for-plan` solo si §7 está completo y §10 no bloquea. Si no: estado `draft` y di que hace falta resolver ambigüedad (`context.md`) antes de Plan.

Vocabulario del glosario. Término nuevo en un AC sin glosario → §10.

## 4. Escribir

`docs/features/<feature>/specs.md`. Si el archivo es nuevo, parte del skeleton. Gestor de incidencias (si lo hay): después del archivo, no antes.

## Glosario

Si hay que crear o auditar `docs/glossary.md`, usa `agent-kit/skeletons/_glossary.md`. Un término canónico por concepto. Comportamiento nuevo que aparezca → spec, no glosario.

## Antipatrones

- Inventar requisitos. Meter implementación. HTTP/SQL/clases en §7 o AC. Marcar `ready-for-plan` con huecos. AC no observables.

Parada humana: alguien aprueba `specs.md` antes de `plan.md`.
