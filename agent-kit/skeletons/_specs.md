# Specs

Define **qué** tiene que ser verdad cuando el trabajo termine, y **por qué**. El **cómo** va en `plan.md`.

Una spec cierra un cambio (feature, bug o contrato). No está lista para Plan si hay una pregunta bloqueante o un flujo `Must` sin inputs and outputs nombrados. No adivines: `desconocido — necesita confirmación`. Si una sección no aplica: `no aplica — motivo`.

`Harness mode` coincide con `plan.md`: `standard` | `full`. En `standard`, §9 se integra en §4 y §8. §7 es obligatorio en los dos modos.

## 0. Metadatos

- Cambio / feature:
- Estado: draft | ready-for-plan | in-progress | implemented | superseded
- Harness mode: standard | full
- Motivo del modo:

`ready-for-plan` solo si §7 está completo y ninguna fila de §10 bloquea.

## 1. Problema

- A quién afecta:
- Dolor o hueco actual:
- Resultado deseado:

## 2. Objetivos y no objetivos

**Objetivos**
- G1:

**No objetivos**
- NG1:

## 3. Comportamiento actual

Qué ocurre hoy. Un ejemplo concreto si es un bug o un cambio. Si no hay comportamiento previo: `no aplica — motivo`.

## 4. Comportamiento objetivo

En lenguaje de dominio, usando los nombres de §7. Camino feliz, vacío e inválido.

## 5. Requisitos

Un requisito por fila. Observable. Términos del glosario.

| ID | Tipo | Requisito | Prioridad |
|---|---|---|---|
| FR1 | Funcional | Cuando ..., el sistema debe ... | Must |
| NFR1 | No funcional | El sistema debe ... medido por ... | Should |

Patrón: `Cuando <input>, el sistema debe <output>`. Todo `Must` tiene ≥1 AC en §8.

## 6. Reglas de negocio

Si no hay reglas más allá de §5: `no aplica — motivo`.

| ID | Regla | Entradas | Resultado |
|---|---|---|---|
| BR1 |  |  |  |

## 7. Inputs and outputs

Obligatorio. Lenguaje de dominio: sin rutas HTTP, sin tablas SQL, sin clases. Cada flujo `Must` nombra qué entra y qué sale. Una fila por dato.

| Dirección | Nombre | Forma | Obligatorio | Vacío / inválido | Ejemplo |
|---|---|---|---|---|---|
| input |  |  | sí / no |  |  |
| output |  |  | — |  |  |

Errores observables (lo que ve quien usa el sistema, no el framework):

| Situación | Resultado |
|---|---|
|  |  |

Nulos, unidades y timezone van en **Forma**. Si un campo no se sabe, la spec no está lista.

## 8. Criterios de aceptación

Observables. Usan los nombres de §7. Cada AC no trivial tiene una fila en `plan.md` §3 antes de Build.

| ID | Requisito | Criterio | Tipo de evidencia (previsto) |
|---|---|---|---|
| AC1 | FR1 | Cuando <input>, el sistema <output> | unit |

**Tipo de evidencia (previsto):** `unit` | `integration` | `contract` | `notebook` | `manual`. Rutas de test y comandos: `plan.md` §3.

## 9. Casos límite (`full`)

En `standard`, estas filas van en §4 y §8.

| Caso | Comportamiento esperado |
|---|---|
| Entrada vacía |  |
| Entrada no válida |  |
| Entrada duplicada |  |
| Fallo de una dependencia externa |  |

## 10. Supuestos y preguntas abiertas

Una fila `¿Bloquea? = sí` impide `ready-for-plan`.

| ID | Enunciado / pregunta | Impacto si no se cumple | ¿Bloquea? |
|---|---|---|---|
| A1 |  |  |  |
| Q1 |  |  |  |

## Lista de comprobación

**standard**
- [ ] Problema, objetivos y no objetivos cierran el alcance.
- [ ] §7 nombra inputs and outputs de cada flujo `Must` (forma, obligatorio, vacío/inválido, ejemplo).
- [ ] Cada requisito `Must` tiene ≥1 AC que se puede observar.
- [ ] Ninguna pregunta bloqueante queda abierta.
- [ ] Los términos de los AC están en el glosario, o señalados en §10.

**full** — también:
- [ ] §9 cubre vacío, inválido, duplicado y fallo externo, o dice `no aplica`.
- [ ] Las reglas de §6 no contradicen §7.

## Mantenimiento

- Si cambian el alcance o los AC → este archivo o el changelog `[Unreleased]` → `Specs`.
- Trabajo aplazado → `Decided` del changelog.
- Contratos técnicos (rutas, SQL, Pydantic) van en `plan.md` §4, no aquí.
