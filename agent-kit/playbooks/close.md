# Cierre

Reconcilia la documentación durable al final de una sesión o antes del cierre (diff local o PR). Cada archivo: muestra el cambio y espera confirmación. Un archivo cada vez.

## Cuándo

Hubo specs, plan, código o decisiones. Exploración sin artefactos: no hace falta.

## 0. Resumen

Antes de escribir:

```text
Feature:
Artefactos tocados:
Decisiones:
Archivos a actualizar:
```

Pregunta si el resumen está bien. Espera confirmación.

## 1. Specs

¿AC, preguntas abiertas, alcance o estado? Si sí, propone el diff. Si no: `Las specs no necesitan cambios: se omite.`

## 2. Plan

¿Enfoque, contratos, estado de §2, §3, §5, §6? Si se cierra el ciclo: `report.md` §2 y §3 coinciden con el plan final. Forma de `report.md`: `agent-kit/skeletons/_report.md`.

## 3. Changelog

Cambios no triviales bajo `[Unreleased]` (`Specs`, `Plan`, `Decided`, `Added`, `Changed`, `Removed`, `Fixed`). Al entregar: pasa a semver y enlaza `report.md`.

## 4. Glosario

Términos nuevos o aclarados. Refresco entero: en la fase spec (`spec.md`), no aquí.

## 5. Proyecto

¿Layout, integración, invariante? ADR + fila en `docs/adr/changelog.md`. ¿Docs exigidos u orden de carga? `docs/docs-guide.md` §3.

## 6. Lista de cierre

La de `AGENTS.md` (verificación). Tests, lint, docs alineados, sin secretos ni `.local-context/`. PR opcional; si no hay, el diff local es la parada.

Di qué actualizaste y qué omitiste. No reescribas lo que ya está salvo para corregir un error.
