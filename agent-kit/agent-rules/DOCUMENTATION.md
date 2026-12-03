---
triggers: [docs, planning, feature-work]
requires: [CORE]
see-also: [ARCHITECTURE, TESTING]
---

# Reglas de documentación

Cómo el agent carga, crea y actualiza la documentación durable en el repositorio que usa el kit. Fuente de autoridad para el orden de carga, las comprobaciones, la política de crear frente a actualizar y el mapa de skeleton a doc. `AGENTS.md` es un mapa corto. El procedimiento de cada fase está en [`../playbooks/`](../playbooks/). El detalle de las reglas vive en [`RULES.md`](RULES.md) y en este archivo. `docs/docs-guide.md` guarda las excepciones de cada proyecto.

Cargar cuando: cualquier tarea que lea, escriba o dependa de artefactos de `docs/`, o que dispare una comprobación de las de abajo. **Sáltalo si:** el trabajo es ligero y no toca `docs/`. En trabajo no trivial, aplica DOC-2 aunque aún no escribas docs.

## Reglas

Las reglas van numeradas de **DOC-1** a **DOC-10**. **DOC-9** está retirada (fundida en DOC-8). Los números retirados no se reutilizan.

### DOC-1 Carga justo a tiempo, no por adelantado [OBLIGATORIO]

Carga siempre:

- `AGENTS.md`
- `agent-kit/agent-rules/CORE.md`
- `docs/docs-guide.md` (si existe)

Para el resto, usa [`RULES.md`](RULES.md) (disparadores de carga y dueños canónicos de cada tema). Añadidos habituales:

| Tipo de tarea | Añade a la carga |
|---|---|
| Toca una feature que ya existe | `docs/features/<feature>/{specs,plan,changelog}.md` |
| Usa vocabulario de negocio | `docs/glossary.md` |
| No está claro dónde va o cómo se estructura | `REPO_GUIDE.md`, `docs/adr/changelog.md` y el ADR que toque |
| Contratos de capas o imports circulares | `ARCHITECTURE.md` |
| SQL, queries, schema | `PERSISTENCE.md`, `docs/database.md` |
| Autenticación, secretos, datos sensibles | `SECURITY.md` |
| Tests | `TESTING.md` |
| Comprobaciones de entrada y contratos | `VALIDATION.md` |
| Logs y métricas | `OBSERVABILITY.md` |
| Código Python | `PYTHON.md` |

Mucho contexto no es contexto útil. No cargues archivos cuyo contenido no vaya a influir en la decisión actual.

### DOC-2 Cumple las comprobaciones antes de implementar el grueso [OBLIGATORIO]

**Tamaño del trabajo** (el mismo vocabulario que `AGENTS.md` de la raíz, §Ciclo de trabajo → Tamaño del trabajo):

| Tamaño | `specs.md` / `plan.md` | Modo del harness | Dónde se declara |
|---|---|---|---|
| Ligero | No hace falta | _(ninguno)_ | PR o changelog de la feature: qué se saltó y por qué |
| Standard | Obligatorio antes de construir el grueso | `standard` | Metadatos de `specs.md` y de `plan.md` |
| Full | Obligatorio antes de construir el grueso | `full` | Metadatos de `specs.md` y de `plan.md` |

| Comprobación | Disparador | Acción exigida |
|---|---|---|
| Existe la spec | Comportamiento nuevo o cambiado (no trivial) | Crea o actualiza `specs.md` antes de implementar el grueso |
| Existe el plan | Trabajo no trivial o de varios slices | Crea o actualiza `plan.md` antes de programar |
| Modo declarado | Trabajo de feature no trivial | `Harness mode: standard \| full` en los metadatos de la spec o del plan, o el PR / changelog dice que el salto es **ligero** |
| Existe el plan de pruebas | Construcción no trivial, tras la revisión del plan | `plan.md` §3 tiene una fila por cada AC obligatorio (Must) antes de implementar el grueso |
| El glosario cubre el vocabulario | Aparecen términos ambiguos o nuevos | Actualiza `docs/glossary.md` antes de usarlos en la spec o en el código |
| La colocación está clara | Vas a crear una carpeta o un archivo nuevo | Query `agent-kit/agent-rules/REPO_GUIDE.md` |
| Entrada en el changelog | Cambio no trivial de spec, plan o alcance | Añade una entrada bajo `[Unreleased]` en el changelog que toque |
| Reconciliación hecha | Antes de registrar el cambio en git | El código, la spec, el plan y el changelog no se contradicen |

### DOC-3 Actualiza lo que ya existe; crea solo si es distinto [OBLIGATORIO]

| Artefacto | Crea uno nuevo cuando | Actualiza el existente cuando |
|---|---|---|
| Carpeta de la feature | Es una feature nueva de verdad y no hay carpeta | Prefiere siempre actualizar en el sitio |
| `specs.md` | Feature nueva | Cambian el alcance o los criterios de aceptación; la implementación aclara detalles |
| `plan.md` | Feature nueva | Evoluciona el enfoque; se mueven los slices; cambia el estado |
| `changelog.md` (feature) | Feature nueva (se crea con la carpeta) | Añade una entrada bajo `[Unreleased]` por cada cambio no trivial |
| `docs/adr/changelog.md` | Al adoptar el kit (`adopt.py`) | Se acepta un ADR nuevo; hay trabajo estructural propuesto o decidido |
| `report.md` | Cuando la feature se entrega | Por ciclo, no por cada microcambio |

Nunca crees carpetas paralelas para la misma feature. Antes de crear una carpeta nueva, mira si `docs/features/<feature>/` ya existe.

### DOC-4 Parte de los skeletons; no inventes el formato [OBLIGATORIO]

Si el doc de destino no existe, créalo desde el skeleton que le corresponde en `agent-kit/skeletons/`. No inventes una forma nueva.

| Skeleton | Doc de destino |
|---|---|
| `agent-kit/skeletons/_adr.md` | §Index → `docs/adr/changelog.md`; §Bootstrap → `docs/adr/0001-system-context.md`; copia §Entry para cada ADR nuevo |
| `agent-kit/skeletons/_database.md` | `docs/database.md` |
| `agent-kit/skeletons/_glossary.md` | `docs/glossary.md` |
| `agent-kit/skeletons/_docs-guide.md` | `docs/docs-guide.md` |
| `agent-kit/skeletons/_specs.md` | `docs/features/<feature>/specs.md` |
| `agent-kit/skeletons/_plan.md` | `docs/features/<feature>/plan.md` |
| `agent-kit/skeletons/_report.md` | `docs/features/<feature>/report.md` |
| `agent-kit/skeletons/_changelog.md` | `docs/features/<feature>/changelog.md` |

**Atajo de arranque.** Tras copiar `agent-kit/` en el repositorio que usa el kit, ejecuta `python agent-kit/adopt.py --agents` desde la raíz del proyecto (recomendado en el primer arranque). Crea las filas base de esta tabla, se asegura de que `.gitignore` excluye `.local-context/` y copia el `AGENTS.md` de la raíz desde la plantilla del kit. Usa `--feature <name>` para crear `specs.md`, `plan.md` y `changelog.md` bajo `docs/features/<feature>/`. No crea `report.md` (créalo desde `_report.md` al cerrar el ciclo). Copiar a mano desde los skeletons sigue siendo válido si no usas el script.

### DOC-5 `docs/docs-guide.md` manda en los docs exigidos del proyecto [OBLIGATORIO]

Si existe `docs/docs-guide.md`, obedécelo para la lista de docs exigidos de ese proyecto y para cualquier excepción local del orden de carga o de las comprobaciones. Esta regla define los valores por defecto. El doc del proyecto lista lo que de verdad se exige y las desviaciones.

### DOC-6 Las excepciones del proyecto no pueden contradecir esta regla en silencio [OBLIGATORIO]

Las desviaciones propias del proyecto (comprobaciones más estrictas, docs extra exigidos, otro orden de carga, comandos) van en `docs/docs-guide.md` **§3** (`## 3. Excepciones específicas del proyecto`). Esa es la única fuente. Las secciones `## Excepciones del proyecto` de cada archivo de `agent-rules/` apuntan ahí: no guardes una excepción distinta. Hay que decirlas de forma explícita. Una divergencia silenciosa entre `AGENTS.md`, `docs/docs-guide.md` §3 y este archivo es un fallo.

### DOC-7 Los changelogs de una feature siguen una sola convención [OBLIGATORIO]

Cada `changelog.md` de una feature debe seguir la forma de `agent-kit/skeletons/_changelog.md`. No inventes formatos locales.

- **Nombre de archivo:** siempre `changelog.md` (minúsculas). El lint del metarrepositorio exige las mismas mayúsculas y minúsculas que el skeleton, para el CI de Linux.
- El trabajo en curso va bajo `[Unreleased]`. Usa las secciones extra `Specs`, `Plan` y `Decided` para el alcance y el trabajo aplazado.
- Pásalo a semver (`## [1.1.0] — YYYY-MM-DD`) solo cuando la feature se entrega. Desde la entrada de la versión, enlaza `report.md`.
- Solo narrativa. Sin diferencias de git. La lista completa de secciones y los ejemplos están en la cabecera del skeleton y en el cuerpo de `_changelog.md`.

### DOC-8 Reconcilia los docs con las diferencias; cierra la sesión (y el PR si lo hay) [OBLIGATORIO]

Usa solo el árbol `docs/` que ya existe. No crees archivos de registro nuevos.

| Disparador | Acción exigida |
|---|---|
| Cambio de comportamiento | Actualiza `specs.md`, o anota el delta bajo `[Unreleased]` → `Specs` / `Changed` en el changelog de la feature. No añadas flujos paso a paso a los ADR |
| Término de negocio nuevo en la spec o en el código | Actualiza `docs/glossary.md` antes del cierre (PR o diff local) |
| Carpeta de primer nivel, capa de paquete o módulo nuevo que cambia el mapa del código | ADR nuevo (o actualiza el ADR de layout que ya exista). Actualiza el índice de `docs/adr/changelog.md` |
| Integración externa nueva (límite de arquitectura) | ADR nuevo con una regla breve del límite. El detalle que solo es de persistencia va a `docs/database.md` |
| El cambio de código se queda dentro de una capa que ya existe | No hace falta ADR, salvo que haya que anotar un invariante nuevo propio del proyecto |
| Arreglo aplazado o parcial | `Decided` en el changelog de la feature. Si el aplazamiento es estructural → `docs/adr/changelog.md`, `[Unreleased]` → `Decided` |
| Un AC o un Req cambió durante la construcción | Actualiza `specs.md` §5/§8 o `Specs` del changelog de la feature. Actualiza las columnas Req/AC de `plan.md` §2 |
| Se cierra el ciclo de la feature | Añade o actualiza `report.md`. Pasa `[Unreleased]` a una versión semver cuando se entrega |

Antes de entregar el trabajo, mergear o abrir un PR (lista de cierre):

- [ ] Los hechos durables de `.local-context/` están pasados a `docs/` o descartados
- [ ] El changelog que toca tiene una entrada `[Unreleased]` si se movieron la spec, el plan, el alcance o los ADR
- [ ] Las suposiciones abiertas están en `plan.md`, en `specs.md` o en `Decided` del changelog. No solo en el chat
- [ ] No hay una carpeta paralela para el mismo alcance. Actualiza la carpeta que ya existe
- [ ] Los docs que el cambio tocó coinciden con las diferencias (tabla de arriba)

### DOC-10 Las decisiones de arquitectura viven en `docs/adr/` [OBLIGATORIO]

Las decisiones de estructura usan ADR numerados bajo `docs/adr/`, indexados en `docs/adr/changelog.md` (la misma convención de `changelog.md` en minúsculas que en las features; la forma sale de `_adr.md` §Index).

| Escribe un ADR cuando | No escribas un ADR cuando |
|---|---|
| Hay una carpeta o capa de primer nivel nueva que cambia el mapa del código | El cambio es de comportamiento o de un criterio de aceptación → `specs.md` |
| Hay una integración externa o un límite de confianza | Un slice aplazado → `Decided` en el `changelog.md` de la feature |
| Hay un invariante de todo el proyecto que sobrevive a una feature | La elección vale solo para este ciclo → `plan.md` §7 |
| Sustituyes una decisión de estructura anterior | Solo repites el layout por defecto de `REPO_GUIDE.md` |

- **Formato:** copia **§Entry** de `_adr.md` a `docs/adr/NNNN-short-slug.md`. Actualiza `docs/adr/changelog.md` (índice y `[Unreleased]`).
- **Carga:** lee `docs/adr/changelog.md` y, después, solo los ADR cuyo **Load when** encaja con la tarea (DOC-1).
- **Vista general del sistema:** `docs/adr/0001-system-context.md`. Edítalo al adoptar el kit. Revísalo más o menos cada año.
- **Estado:** `proposed`, `accepted`, `deprecated` o sustituido. No borres la historia.

## Antipatrones

- Cargar todos los docs de `docs/` sea cual sea la tarea.
- Crear una segunda carpeta de feature porque la que hay «no encaja», en lugar de actualizarla.
- Escribir docs libres con una forma que no coincide con ningún skeleton.
- Repetir el orden de carga o las comprobaciones dentro de un doc de feature, en lugar de apuntar a esta regla.
- Dejar specs viejas porque «el código es la verdad». Actualiza la spec o anota el delta en el changelog.
- Anotar el trabajo aplazado solo en el chat o en `.local-context/`. Usa `Decided` del changelog (DOC-7 / DOC-10).
- Repetir dentro de un ADR el mapa del código por defecto de `REPO_GUIDE.md` sin anotar una desviación real.
- Hacer crecer los ADR con guías de uso en ejecución o con flujos de la feature. Eso va en el `plan.md` de la feature (DOC-8).
- Añadir un ADR sin una fila en `docs/adr/changelog.md`.
- Rellenar todas las secciones del skeleton en modo de harness `standard`, cuando la guía de secciones marca secciones como omitibles. Recorta.

## Excepciones del proyecto

Orden de carga de los docs y excepciones de las comprobaciones: `docs/docs-guide.md` §3 (única fuente). Esta sección no guarda una excepción distinta. Véase **DOC-6**.

## Véase también

- [CORE](CORE.md)
- [ARCHITECTURE](ARCHITECTURE.md)
- [TESTING](TESTING.md)
