# Construcción

Implementa **una** tarea de `docs/features/<feature>/plan.md`. Un slice puede agrupar varias; cada pasada cierra una. Espera confirmación antes de la siguiente.

Entrada: `specs.md` y `plan.md` aprobados. Salida: código, evidencia, tarea `done` en §2, deriva explícita. Cuando no queden tareas: `close.md`.

## Cuándo

Plan aprobado y hay una tarea no bloqueada. HITL de **esa tarea** abierto: no la implementes; otras AFK del mismo slice sí. Varias tareas: una cada vez.

## 1. Elegir

1. §2: siguiente tarea con dependencias cumplidas y HITL resuelto.
2. Su bloque de archivos y su fila de §3.
3. AC en `specs.md` §8 solo para vocabulario. No re-deduzcas tests desde la spec.
4. **Antes de código:** enseña ID, título, slice, archivos y qué se hace en cada uno, AC y fila de §3. Sin bloque de archivos: el plan no está listo.
5. Espera confirmación. Sin ella, no empieces el rojo.

## 2. Reglas

Siempre `CORE.md` y `TESTING.md`. Según DOC-1: `PYTHON.md`, `PERSISTENCE.md`, `VALIDATION.md`, `SECURITY.md`, `ARCHITECTURE.md`.

## 3. TDD

1. **Rojo:** prueba que falle en el módulo de §3. Comportamiento, no implementación (TEST-1).
2. **Verde:** mínimo código de producción. Nombres de dominio del glosario.
3. **Refactor:** sin ampliar el alcance.

Tras cada paso: `AGENTS.md` §Comandos (`make test` por defecto). Si §3 nombra un comando más estrecho, úsalo.

## 4. Evidencia

Fila de §3 en verde, o TEST-10. Si te apartas de la spec: para, vuelve a `plan.md` o documenta la deriva.

## 5. Cerrar la tarea

- [ ] Tests o TEST-10
- [ ] Diff de una sola tarea
- [ ] Deriva explícita si la hay
- [ ] Estado de la tarea en §2 → `done` (pide confirmación o sigue en `close.md`)
- [ ] Changelog `[Unreleased]` si el cambio no es trivial

Resume: qué se construyó, qué AC, qué queda, si el slice tiene más tareas.

## Reglas fijas

Una tarea por pasada. Vertical, no por capas. Primero la prueba (salvo TEST-10 nombrado). Si el plan o la spec están mal, vuelve atrás.
