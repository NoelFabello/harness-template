# Plan

Traduce una spec **aprobada** a `docs/features/<feature>/plan.md`. No escribas código de producción.

AC = criterios de aceptación.

## Cuándo

Spec aprobada. Trabajo **ligero**: no hace falta plan. Spec ambigua: `context.md` y `spec.md` antes.

## 1. Contexto

DOC-1. Lee `specs.md` (cada AC). Carga `CORE.md` y `TESTING.md`. Según toque: ADR, glosario, `REPO_GUIDE.md`, `ARCHITECTURE.md`, `PERSISTENCE.md`, `SECURITY.md`, un `plan.md` de una feature parecida.

## 2. Código

Puntos de llamada (contrato real). Tipos de error que ya hay. Tests existentes. Utilidades reutilizables. Un slice agrupa tareas y atraviesa capas: no es una tarea por capa ni un slice = un módulo. Schema change: slice propio, suele ir primero.

## 3. Redactar

Forma: `agent-kit/skeletons/_plan.md`. En el archivo, el orden del skeleton. **§2 y §3 mandan en Build.**

1. §2: filas con Slice, dependencias, Req, AC, ancla a §3, Tipo `AFK` | `HITL`. Debajo, bloque de archivos por tarea.
2. §3: una fila por AC Must (y Should en `full`). Nivel, módulo, comportamiento, mocks, comando (`make test` o más estrecho), señal. TEST-10 en **Comando**.
3. §1: enfoque y alternativas. Sin lista de archivos.
4. §4–§7: si no aplican, `no aplica — motivo`. §8 obligatorio en `full`; en `standard`, `no aplica — motivo` si no hay despliegue.

`Harness mode` alineado con la spec. Prefiere AFK. HITL si la spec dejó un umbral, una UI sin mock, o una operación destructiva.

## 4. Confirmar

Enseña §1, §2 y §3. De cada tarea: título, slice, Tipo, bloqueos, Req/AC, fila de §3, archivos. Itera hasta aprobación.

## 5. Escribir

`docs/features/<feature>/plan.md` desde el skeleton si es nuevo. Incidencias en un gestor: opcionales, **después** del archivo, una por tarea, sin cerrar tickets padre.

## Antipatrones

- Código mientras planificas. Varios enfoques sin recomendación. Slices horizontales. Plan sin spec aprobada. Tarea sin bloque de archivos. Varios slices en una tarea.

Parada humana: alguien aprueba `plan.md` §1–§3 antes de `build.md`.
