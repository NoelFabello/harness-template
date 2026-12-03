# Ciclo de vida

Cómo desarrollar features con IA: las fases, qué haces en cada paso, cómo apoyarte en los agents y cuándo frenar el avance.

Esta guía es para **quien desarrolla** dentro de este marco. El ciclo no depende de un IDE: el procedimiento está en `agent-kit/playbooks/`.

## Puesta en marcha la primera vez

Antes de ejecutar el ciclo en un **repositorio que usa el kit**, copia `agent-kit/` desde este metarepo y arranca el layout. Véase [README, Adopción](../../README.md#adopción) y [managing-context.md, Cómo dejarlo listo](managing-context.md#cómo-dejarlo-listo).

```bash
python agent-kit/adopt.py --dry-run --agents --feature <feature-name>
python agent-kit/adopt.py --agents --feature <feature-name>
```

El script crea `docs/` a partir de los skeletons, se asegura de que `.gitignore` excluya `.local-context/` y, si se pide, copia `AGENTS.md` desde la plantilla del kit. Antes de la primera sesión con el agent, rellena `AGENTS.md` §Comandos, confirma §Límites y anota las excepciones propias del proyecto en `docs/docs-guide.md` §3. El PR es opcional.

## Flujo principal

```mermaid
---
config:
  theme: neutral
---
flowchart LR
    accTitle: Flujo del ciclo de desarrollo
    accDescr: Cinco fases, de Contexto a Documentación, con paradas humanas (spec, plan, cierre) y vueltas atrás.

    context["Contexto"] --> spec["Spec"]
    spec --> rev1(["Revisión de Spec"])
    rev1 --> plan["Plan"]
    plan --> rev2(["Revisión de Plan"])
    rev2 --> build["Construcción"]
    build --> rev3(["Cierre"])
    rev3 --> document["Documentación"]

    spec -.->|poco clara| context
    build -.->|cambian las suposiciones| plan
    document -.->|docs desfasados| build

```

Cinco fases, de izquierda a derecha. Tres paradas de revisión humana guardan el paso entre fases: una persona aprueba la spec, el plan y el cierre (PR si lo hay; si no, el diff local) antes de seguir (véase [Revisión humana](#revisión-humana)).

Cuando una flecha vuelve atrás, para y resuelve antes de empujar hacia delante. Las paradas existen para cazar esos desajustes.

> [!TIP]
> En trabajo complejo, usa **una fase por sesión**. Una sola sesión que vaya de Contexto a Construcción suele ser demasiado larga para razonar con fiabilidad. Limpia entre fases.

No todas las tareas necesitan el proceso entero. Véase [Adapta el ciclo a tu forma de trabajar](#adapta-el-ciclo-a-tu-forma-de-trabajar).

---

## Investigación (antes del ciclo, opcional)

**Cuándo:** te falta la base para especificar o planificar con confianza. Una tecnología que no has usado, un dominio que no conoces, o un concepto que alguien con más experiencia sabría por instinto.

**Cómo:**

- **Pregunta a alguien del equipo con más experiencia.** Una conversación corta con quien conoce la tecnología ahorra horas de explorar en la dirección equivocada.
- **Explora con la IA en una sesión aparte.** Chat independiente, sin docs del proyecto. Pregunta con libertad. Para poner a prueba lo que entiendes, `agent-kit/playbooks/context.md` (Resolver ambigüedad). Mantén esta sesión aislada: es exploración, no implementación.

**Terminas cuando:** podrías explicarle el enfoque a un compañero. Pasa a Contexto.

---

## Contexto

**Qué haces:** entiendes la tarea antes de pedir a la IA que cambie nada.

Empieza con una clasificación rápida:

| Pregunta | Por qué importa |
|---|---|
| ¿Es un fallo, un retoque, una feature nueva o investigación? | Fija el peso del flujo |
| ¿Cuál es el radio de impacto? | Guía cuánto contexto cargar |
| ¿Hay reglas de negocio, contratos de datos o seguridad? | Marca dónde hace falta más rigor |
| ¿Ya sabemos qué pinta tiene el éxito? | Si no, prioriza la spec frente a la construcción |

Después carga el contexto por capas, solo tan hondo como la tarea necesite:

| Capa | Fuente | Cárgala cuando |
|---|---|---|
| **Marco** | `AGENTS.md`, `agent-kit/agent-rules/` | Siempre |
| **Proyecto** | `docs/docs-guide.md`, `docs/adr/`, `docs/glossary.md` | La tarea toca el dominio del proyecto |
| **Feature** | `docs/features/<feature>/{specs,plan,changelog}.md` | La tarea toca una feature que ya existe |
| **Sesión** | `.local-context/` | Tienes notas de traspaso o trabajo a medias |

Véase [managing-context.md](managing-context.md) para el modelo completo.

**Playbook:** [`agent-kit/playbooks/context.md`](../../agent-kit/playbooks/context.md).

**Sugerencia de modelo:** **nivel equilibrado**, tu modelo de código por defecto. Sube a un **nivel de razonamiento más fuerte** solo si los docs del proyecto son muy grandes o ambiguos. Elige los modelos concretos en la configuración de tu herramienta, no nombres escritos a fuego.

**Criterios de salida:**

- [ ] Tipo de tarea identificado (fallo / feature / investigación / docs)
- [ ] Nivel de riesgo valorado (bajo / medio / alto)
- [ ] Docs pertinentes cargados y entendidos
- [ ] Preguntas que bloquean, puestas encima de la mesa y no ignoradas

---

## Spec

**Qué haces:** defines qué cambia y por qué. Aquí pones tú, quien desarrolla, la intención. La spec es la fuente de verdad del resto del ciclo.

Cubre:

- enunciado del problema y objetivos
- comportamiento actual frente al objetivo
- qué queda **fuera de alcance** (tan importante como lo que entra)
- criterios de aceptación: tienen que ser **observables** (un test o un diff de antes y después)
- inputs and outputs de cada flujo Must: forma, obligatorio, vacío/inválido y un ejemplo
- suposiciones y preguntas abiertas; las que bloquean impiden pasar a Plan

```text
docs/features/<feature>/
├── specs.md           ← aquí vive la spec (fase de spec)
├── plan.md            ← se crea en Plan
├── report.md          ← se crea al cerrar el ciclo
└── changelog.md       ← se actualiza a lo largo del ciclo
```

**Playbook:** [`agent-kit/playbooks/spec.md`](../../agent-kit/playbooks/spec.md) (ambigüedad: `playbooks/context.md`).

**Sugerencia de modelo:** **nivel de razonamiento más fuerte**. La calidad de la spec condiciona todo lo que viene después.

**Criterios de salida:**

- [ ] Problema y objetivos nombrados
- [ ] No-objetivos listados (el alcance está acotado, no solo enunciado)
- [ ] §7 nombra inputs and outputs de cada flujo Must (forma, vacío/inválido, ejemplo)
- [ ] Los criterios de aceptación son observables y usan esos nombres
- [ ] Ninguna pregunta bloqueante queda abierta
- [ ] La spec responde al *porqué*, no solo al *qué*
- [ ] Revisión humana hecha: un experto del dominio o un responsable aprueba `specs.md`

---

## Plan

**Qué haces:** decides cómo construirlo. El plan define el **enfoque (§1)**, las **tareas (§2)** y el **plan de pruebas (§3)**. Un slice puede agrupar varias tareas.

Define:

- enfoque técnico (decisiones y alternativas; los archivos van en cada tarea)
- tareas ordenadas y trazables a requisitos y criterios de aceptación
- una fila de prueba por cada criterio de aceptación Must (módulo, mocks, comando o TEST-10)
- contratos, dependencias externas y TODO futuros, cuando apliquen

**Playbook:** [`agent-kit/playbooks/plan.md`](../../agent-kit/playbooks/plan.md).

**Sugerencia de modelo:** **nivel de razonamiento más fuerte**. Las decisiones de arquitectura y los compromisos se benefician de más esfuerzo de razonamiento.

**Criterios de salida:**

- [ ] §1 enfoque con decisiones y alternativas
- [ ] §2 tareas ordenadas, con slice, archivos y trazabilidad a requisitos y criterios de aceptación
- [ ] §3 cubre cada criterio de aceptación Must (comando o TEST-10)
- [ ] Revisión humana hecha: el responsable técnico aprueba `plan.md` §1–§3 (§4 en adelante dice `no aplica — motivo` en `standard` si no aplica)

---

## Construcción

**Qué haces:** implementas una tarea cada vez. Un slice de `plan.md` §2 puede agrupar varias.

Carga en cada paso: la tarea y su bloque de archivos (**§2**), la fila de pruebas (**§3**), más los criterios de aceptación que correspondan en `specs.md` §8. Antes de escribir código, enseña los archivos y espera confirmación.

Prefiere:

- slices verticales frente a capas horizontales
- contratos claros entre componentes
- tests o evidencia explícitos en cada slice
- poca deriva respecto a la spec aprobada

Si una suposición se rompe durante la implementación, para y vuelve a Plan (o a la spec). No lo «arregles después».

**Playbook:** [`agent-kit/playbooks/build.md`](../../agent-kit/playbooks/build.md).

**Sugerencia de modelo:** **nivel equilibrado** para la implementación de rutina. **Nivel de razonamiento más fuerte** para lógica compleja, contratos de datos o trabajo sensible a la seguridad.

**Criterios de salida (por tarea):**

- [ ] El comportamiento de la tarea funciona (los tests pasan, o la evidencia se puede observar)
- [ ] La deriva respecto a la spec es explícita (documentada, no escondida)
- [ ] La tarea se puede revisar (diff pequeño, alcance claro)
- [ ] No hay cambios que no vengan a cuento mezclados
- [ ] Revisión humana hecha: se aprueba el diff (PR o local) y los docs

---

## Documentación

**Qué haces:** cierras el ciclo actualizando el conocimiento durable.

> [!WARNING]
> Nada está hecho si el código es correcto y los docs están desfasados. Quien llegue después (una persona o una IA) se fiará de los docs, no de tu historial de chat.

Actualizaciones habituales:

| Qué | Dónde |
|---|---|
| Cambia la spec | `docs/features/<feature>/specs.md` |
| Cambia el plan | `docs/features/<feature>/plan.md` |
| Narrativa del cambio de comportamiento | `docs/features/<feature>/changelog.md` (bajo `[Unreleased]`) |
| Validación de negocio | `docs/features/<feature>/report.md` (al cerrar el ciclo) |
| Vocabulario nuevo | `docs/glossary.md` |
| Conocimiento del proyecto | `docs/adr/`, `docs/docs-guide.md` |

**Playbook:** [`agent-kit/playbooks/close.md`](../../agent-kit/playbooks/close.md). El glosario entero se refresca en **spec** (`playbooks/spec.md`), no al cerrar.

**Sugerencia de modelo:** **nivel rápido y barato**. La documentación es mecánica.

**Criterios de salida:**

- [ ] Docs durables actualizados
- [ ] Comprobación de reconciliación pasada (véase [managing-context.md](managing-context.md#antes-del-commit-reconciliar))

---

## Revisión humana

Tres puntos de revisión humana guardan el ciclo de vida. No son fases de la IA: una persona lee el artefacto y lo aprueba antes de que empiece la fase siguiente.

| Cuándo | Qué se revisa | Quién |
|---|---|---|
| **Tras la spec** | `specs.md`: alcance, criterios de aceptación, reglas de negocio | Experto del dominio o responsable |
| **Tras el plan** | `plan.md`: §1 enfoque, §2 tareas, §3 pruebas | Responsable técnico |
| **Tras la construcción** | Diff (PR o local): implementación, tests, docs | Quien desarrolla / quien revisa |

Ninguna fase avanza sin la aprobación humana del nivel que toca.

---

## Adapta el ciclo a tu forma de trabajar

El ciclo de cinco fases es una referencia, no una camisa de fuerza. Muchas tareas son más pequeñas y no necesitan el proceso entero. Usa lo que ayude y sáltate lo que no.

Cada persona encuentra su ritmo. A algunas les va mejor una spec prieta antes de construir. Otras iteran más rápido con una pasada ligera y amplían cuando aparece la ambigüedad. El ciclo vale para las dos. Adáptalo.

**Modo standard:** el ciclo completo. Úsalo cuando la tarea cambia comportamiento de verdad, tiene complejidad moderada, o quieres la seguridad de una spec y un plan antes de construir.

**Modo ligero:** sáltate la spec y el plan, y salta de Contexto directo a Construcción. Va bien para arreglos pequeños y obvios, cambios de docs, experimentos, o cuando tienes el modelo mental claro y solo necesitas que la IA ejecute. Aun así, actualiza los docs al final. Nombra las fases saltadas en el PR, el changelog o las notas de cierre.

### Modo del harness (densidad de la spec y del plan)

Cuando existen los artefactos de spec y de plan, los skeletons se adaptan según el **modo del harness** en los metadatos (`standard` | `full`). Véase `agent-kit/skeletons/_specs.md` y `_plan.md`.

| Modo | Spec / plan | Uso habitual |
|---|---|---|
| **ligero** (ciclo) | Sin `specs.md` ni `plan.md` | Arreglo obvio, solo docs, riesgo bajo |
| **estándar** | Solo las secciones compactas | Cambio de comportamiento normal, de 1 a 4 tareas |
| **full** | Todas las secciones | Migrations, contratos públicos, alcance en varios sistemas |

`Harness mode` en `specs.md` y en `plan.md` tiene que coincidir cuando existen ambos.

No hay una elección mala. La mala jugada es usar un modo que no encaja con la tarea: escribir un documento de diseño completo para un arreglo de una línea, o saltarte la spec en un cambio que afecta a la facturación de un cliente. Ajusta el ciclo al trabajo, no al revés.

---

## Antipatrones

### Proceso

- Programar antes de que el comportamiento esperado esté claro
- Tratar la planificación como opcional en un trabajo de varios pasos
- Dar por terminado algo sin evidencia
- Dejar decisiones durables solo en el chat
- Mezclar cambios que no vienen a cuento en un solo slice
- Saltarse el contexto porque «la IA ya conoce este proyecto»
- Empujar a través de una parada de revisión en lugar de volver atrás

### Uso del modelo

- Usar un modelo fuerte para trabajo mecánico
- Usar un modelo débil para la spec o para trabajo de seguridad

---

## Guías relacionadas

- [managing-context.md](managing-context.md): capas de contexto, carga, reconciliación
- [`agent-kit/agent-rules/RULES.md`](../../agent-kit/agent-rules/RULES.md): índice de reglas y temas canónicos
- [`agent-kit/agent-rules/CORE.md`](../../agent-kit/agent-rules/CORE.md): principios de ingeniería
