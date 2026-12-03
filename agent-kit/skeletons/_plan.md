# Plan

Define **cómo** construir lo que especifica `specs.md`. No inventes: `desconocido — necesita confirmación` o `no aplica`. Para si la ambigüedad toca alcance, contratos, seguridad, privacidad o AC.

`Harness mode` coincide con `specs.md`: `standard` | `full`. En `standard`, §1 es breve. Si §4, §5, §6 u §8 no aplican, deja la sección con `no aplica — motivo` (no la borres). En `full`, §8 es obligatorio.

**Slice** = grupo que se revisa junto. Varias tareas pueden compartir el mismo slice.
**Tarea** = un paso. Antes de implementarla, enseña el bloque de archivos y espera confirmación.

Durante Build carga §2 y §3. No reescribas el resto salvo que cambie el enfoque.

## 0. Metadatos

- Feature:
- Estado: draft | ready-for-build | in-progress | implemented | superseded
- Specs: `specs.md`
- Harness mode: standard | full
- Motivo del modo:

## 1. Enfoque

Cómo se construye, qué se reutiliza, qué se descarta. Los archivos concretos van en cada tarea, no aquí.

- Decisiones de diseño:
- Alternativas descartadas:
- Paquetes nuevos (`uv add ...`), si los hay:

## 2. Lista de tareas

Una fila por tarea. El **Slice** agrupa; no hace falta que coincida 1:1 con la tarea.

| ID | Tarea | Slice | Depende de | Req | AC | Pruebas | Tipo | Estado |
|---|---|---|---|---|---|---|---|---|
| T1 |  | S1 | ninguna | FR1 | AC1 | §3 AC1 | AFK | todo |

Debajo, un bloque por tarea. Sin él, la tarea no está lista para Build.

### T1 <título>

- `ruta/al/archivo`: qué se hace en esa parte
- `ruta/otro.py`: qué se hace en esa parte

Cada tarea se ata a ≥1 requisito o AC. Cada FR `Must` tiene ≥1 tarea. **Tipo:** `AFK` | `HITL`. Las tareas son atómicas. Nada de filas genéricas («implementar la feature»).

Una tarea está `done` cuando el bloque de archivos está aplicado y la fila de §3 está en verde o con TEST-10. Si §5 existe y nombra un bloqueo para esa tarea, el bloqueo está `disponible` o escalado (`HITL` / `Decided`). El **Tipo** HITL/AFK es de la tarea, no del slice.

## 3. Plan de pruebas

Una fila por AC. Los `Must` son obligatorios en `standard`; en `full` entra también `Should`. Sigue [`TESTING.md`](../../../agent-kit/agent-rules/TESTING.md). El **Nivel** coincide con el tipo de evidencia de `specs.md` §8. Si no hay test automático, TEST-10 en **Comando**.

| AC | Tarea(s) | Nivel | Módulo de test | Comportamiento | Mocks / boundaries | Casos límite | Comando | Señal |
|---|---|---|---|---|---|---|---|---|
| AC1 | T1 | unit | `tests/test_<pkg>_x.py` | Cuando … entonces … | mock en el boundary (TEST-5) | input vacío | `make test` | verde |

**Nivel:** `unit` | `integration` | `contract` | `notebook` | `manual`.

## 4. Contratos y datos

Si ninguna tarea toca contratos: `no aplica — motivo`.

| Elemento | Cambio | Notas |
|---|---|---|
| API |  |  |
| Pydantic |  |  |
| Tablas SQL |  | schema y `CREATE` |
| Compatibilidad |  |  |
| Backfill |  |  |

## 5. Dependencias externas

Sistemas, equipos u otras features **fuera de este repositorio**. El orden entre tareas va en §2 **Depende de**. Los paquetes Python van en §1. Si no hay bloqueos externos: `no aplica — motivo`.

| Dependencia | Tipo | Qué necesitamos | Estado | Bloquea | Notas |
|---|---|---|---|---|---|
|  | sistema \| equipo \| feature |  | disponible \| bloqueada \| desconocida |  |  |

## 6. TODOs futuros

Fuera del Build de este plan. No bloquea salvo que pase a §2. Al entregar, `Decided` en el changelog. Si no hay nada aplazado: `no aplica — motivo`.

| ID | Trabajo futuro | Por qué se aplaza | Cuándo / dónde |
|---|---|---|---|
| F1 |  |  | próxima versión \| feature X \| changelog `Decided` |

## 7. Riesgos, supuestos y decisiones

Las tareas `HITL` apuntan aquí, o a `Decided` del changelog.

| Tipo | ID | Enunciado | Impacto | Acción / responsable |
|---|---|---|---|---|
| Riesgo | R1 |  |  |  |
| Supuesto | A1 |  |  |  |
| Decisión | D1 |  |  |  |

## 8. Operación y despliegue (`full`)

- Logs / métricas:
- Flag / config:
- Orden de despliegue o de schema:
- Backfill:
- Vuelta atrás:
- Limpieza (si la hay, una tarea en §2):

## Lista de comprobación

**standard**
- [ ] `Harness mode` está justificado y coincide con `specs.md`.
- [ ] Cada tarea de §2 tiene slice, dependencias, tipo, AC y bloque de archivos.
- [ ] Cada AC `Must` tiene fila en §3 (módulo, comportamiento, comando o TEST-10).
- [ ] Las secciones que no aplican dicen `no aplica — motivo` (siguen en el archivo).

**full** — también:
- [ ] Contratos, schema y dependencias externas están en §4 y §5 si alguna tarea los toca.
- [ ] El trabajo aplazado está en §6, no solo en el chat.
- [ ] §8 tiene orden de despliegue y vuelta atrás, si aplican.

