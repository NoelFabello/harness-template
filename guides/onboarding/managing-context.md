# Gestionar el contexto

Cómo gestionar el contexto cuando trabajas con agents de código: qué cargar, dónde guardarlo, cuándo compactar y cómo mantener el repositorio coherente antes de cada commit.

Acompaña al [ciclo de desarrollo](lifecycle.md).

## En breve

> El chat es espacio de trabajo, no memoria. El conocimiento durable vive en `docs/`. Las notas desechables viven en `.local-context/`. El contexto más pequeño que permite trabajar bien gana siempre al más grande.

Si otra persona o un agent lo va a necesitar después como verdad del repositorio, tiene que estar en `docs/` antes de dar el trabajo por cerrado.

## Por qué importa

Imagina que llegas a construir una feature. Cargas el código, empiezas a escribir prompts… y el agent no sabe qué base de datos usas, qué significa «tenant» en tu proyecto, ni si despliegas en AWS o en Netlify. Cada pregunta que responde mal te cuesta un viaje de ida y vuelta.

Eso es lo que pasa sin gestión del contexto. El agent es listo, pero trabaja a ciegas.

Este marco te da cuatro capas de contexto, cada una con un sitio claro, para que el agent sepa siempre *dónde* mirar y *cuándo*. Dejas de adivinar. El agent deja de inventar.

## Las cuatro capas de contexto

| Capa | Dónde vive | Qué le dice a la IA |
|---|---|---|
| **Marco** | `AGENTS.md`, `agent-kit/agent-rules/`, `agent-kit/skeletons/` | Cómo se trabaja en este metarepo |
| **Proyecto** | `docs/docs-guide.md`, `docs/adr/`, `docs/database.md`, `docs/glossary.md` | Qué clase de proyecto es este |
| **Feature** | `docs/features/<feature>/{specs,plan,changelog}.md` | Qué está pasando en la feature que se toca |
| **Sesión** | `.local-context/` (git lo ignora) | Estado de trabajo temporal de la sesión actual |

> [!TIP]
> Una petición solo necesita las cuatro capas cuando cruza todas. La mayoría no. Empieza por la capa de la que estás seguro y amplía después.

## Dónde va cada tipo de conocimiento

Una sola fuente de verdad. Usa esta tabla antes de crear nada nuevo:

| Conocimiento | Va a | Ejemplo |
|---|---|---|
| Reglas estables de funcionamiento del repositorio | `AGENTS.md` | «Usa Conventional Commits» |
| Verdad durable del proyecto | `docs/adr/`, `docs/docs-guide.md` | «Desplegamos en AWS con GitHub Actions» |
| Vocabulario compartido | `docs/glossary.md` | «*Tenant* = una organización cliente» |
| Qué tiene que hacer una feature | `docs/features/<feature>/specs.md` | Criterios de aceptación, alcance |
| Cómo se construye una feature | `docs/features/<feature>/plan.md` | §1 enfoque, §2 tareas, §3 pruebas |
| Qué entregó una feature | `docs/features/<feature>/report.md` | Validación de negocio al cerrar el ciclo |
| Evolución de una feature | `docs/features/<feature>/changelog.md` | Narrativa de cambios de requisitos, spec o alcance |
| Traspasos y notas de sesión | `.local-context/` | «Paré a mitad del refactor; reintentar el test X» |

**Regla de decisión:**

- Si solo ayuda a seguir con el **trabajo local** → `.local-context/`
- Si tiene que sobrevivir como **verdad del repositorio** → `docs/`

> [!NOTE]
> Si dudas: ¿otra persona o un agent lo va a necesitar la semana que viene? Si sí, va a `docs/`.

### Fase de construcción: qué cargar

Para implementar después de la revisión del plan, carga estrecho:

| Prioridad | Artefacto | Secciones |
|---|---|---|
| 1 | `plan.md` | §2 Lista de tareas (fila + bloque de archivos), §3 Plan de pruebas |
| 2 | `specs.md` | §5 Requisitos, §8 Criterios de aceptación (redacción del dominio) |
| 3 | `plan.md` | §1 y §4 en adelante, solo cuando cambian el enfoque, los contratos o las dependencias |

No recargues el plan entero en cada slice, salvo que haya cambiado el enfoque.

## Cómo dejarlo listo

Obligatorio al adoptar el agent-kit en un repositorio de proyecto ([README, Adopción](../../README.md#adopción)). Los refinamientos opcionales (hooks, regla de las 350 líneas) van después de estos tres.

Después de copiar `agent-kit/` al repositorio del proyecto, puedes arrancar el layout con:

```bash
python agent-kit/adopt.py --agents --feature <feature-name>
```

Usa `--dry-run` para previsualizar. El script crea `docs/` a partir de los skeletons y se asegura de que `.gitignore` excluya `.local-context/`. Los pasos manuales de abajo siguen valiendo si prefieres no usarlo.

| Flag | Efecto |
|------|--------|
| `--dry-run` | Imprime las acciones previstas sin escribir archivos |
| `--agents` | Copia `agent-kit/AGENTS.md` a `AGENTS.md` en la raíz cuando falta |
| `--feature NAME` | Crea `docs/features/NAME/` con `specs.md`, `plan.md` y `changelog.md` |
| `--force` | Sobrescribe archivos que ya existen |

El mínimo para que el contexto fluya bien en cada sesión.

### `AGENTS.md`: reglas que se cargan siempre

Ponlo en la raíz del repositorio (copiado desde `agent-kit/AGENTS.md` con `--agents`). La IA lo carga sola. Después de adoptar, personaliza al menos:

- **§Comandos:** `make setup`, `make test`, `make lint`, `make format` (el Makefile llama a uv)
- **§Pull requests:** opcional; si abres PR, formato del título y campos de la descripción
- **§Límites:** confirma que las reglas de Pregunta antes / Nunca encajan con la política de tu equipo
- **Excepciones del proyecto:** `docs/docs-guide.md` §3 (única fuente; no hay §2)

La plantilla del kit ya cubre el ciclo de trabajo, el arranque de sesión, la lista de verificación y el índice de reglas. No dupliques eso en un archivo de reglas aparte, salvo que el IDE lo exija.

### `.gitignore`: deja fuera el estado de sesión (obligatorio)

Añade esta entrada antes de la primera sesión con el agent. El playbook [`context`](../../agent-kit/playbooks/context.md) lee `.local-context/` en la sesión siguiente.

```gitignore
.local-context/
```

### Árbol de `docs/`: un layout predecible

Una layout predecible permite que la IA encuentre las cosas sin adivinar. Cíñete a este árbol:

```text
docs/
├── adr/                         ← adopt.py: changelog.md + 0001-system-context.md
├── database.md
├── glossary.md
├── docs-guide.md
└── features/
    └── <feature>/
        ├── specs.md
        ├── plan.md
        ├── report.md          (se crea al cerrar el ciclo)
        └── changelog.md
```

### Migrar desde `docs/architecture.md`

Al actualizar un proyecto antiguo que todavía usa el archivo de arquitectura monolítico:

1. Crea la estructura de `docs/adr/` con `python agent-kit/adopt.py` (los archivos que ya existen se conservan, salvo que pases `--force`).
2. Mueve la visión general de §1 a `0001-system-context.md`. §2 va al glosario y a la base de datos. §3–§5 van a ADR a partir de **§Entry** en `agent-kit/skeletons/_adr.md`.
3. Actualiza `docs/adr/changelog.md` (tabla Index) y quita la fila antigua de `architecture.md` en `docs/docs-guide.md` §1.

Véase [DOCUMENTATION.md](../../agent-kit/agent-rules/DOCUMENTATION.md) §DOC-10 para saber cuándo escribir un ADR y cuándo actualizar los docs de la feature.

### Hooks opcionales

Automatiza las comprobaciones de reconciliación:

- Bloquea los commits que toquen `.local-context/`
- Avisa cuando una spec sea más antigua que el código que describe
- **Regla de las 350 líneas:** añade una regla de lint que marque los archivos de más de 350 líneas. Los archivos cortos caben en la zona inteligente del modelo (0–100k tokens) y evitan que el agent se ahogue en módulos monolíticos.

Configura los hooks en `settings.json` o con un hook de pre-commit.

## `.local-context/` en la práctica

Un bloc de notas que vive en el repositorio pero no se registra en git.

```text
.local-context/
├── handoff-2026-05-27.md      # lo que dejaste a medias
├── session-notes.md           # bloc de la sesión actual
├── debug-cache-issue.md       # hipótesis que estás probando
└── investigation-auth.md      # hallazgos que aún no han pasado a docs/
```

**Reglas:**

- Mantén las entradas acotadas y desechables
- No lo trates como fuente de verdad
- Pasa a `docs/` los hallazgos durables antes de cerrar la sesión
- Nunca lo registres en git

> [!CAUTION]
> Si un hallazgo de `.local-context/` le va a importar a otra persona o a un agent la semana que viene, pertenece a `docs/`. Cópialo allí y la nota local puede morir.

## Qué cargar y cuándo

**Carga por defecto (la mayoría de las sesiones):**

- `AGENTS.md`
- `agent-kit/agent-rules/CORE.md`
- Docs pertinentes del proyecto (`docs/docs-guide.md`, `docs/adr/changelog.md`, `docs/glossary.md`)
- Contexto de la feature pertinente (si se conoce la feature)
- Spec, plan o changelog que ya existan para la misma zona
- El código y los tests que se van a tocar

Índice de reglas y temas canónicos: [`agent-kit/agent-rules/RULES.md`](../../agent-kit/agent-rules/RULES.md). Orden de carga completo: [`DOCUMENTATION.md`](../../agent-kit/agent-rules/DOCUMENTATION.md) §DOC-1.

**Cuándo cargar más:**

| Señal | Carga |
|---|---|
| La tarea toca una feature que ya existe | `docs/features/<feature>/{specs,plan,changelog}.md` |
| La petición usa términos de negocio («tenant», «ciclo de facturación») | `docs/glossary.md` |
| La colocación o el layout no están claras | `agent-kit/agent-rules/REPO_GUIDE.md` (mapa de código por defecto), `docs/adr/changelog.md` y el ADR pertinente |
| Contratos entre capas o boundaries de importación | `agent-kit/agent-rules/ARCHITECTURE.md` |
| SQL, queries, schema | `agent-kit/agent-rules/PERSISTENCE.md`, `docs/database.md` |
| Tests o estrategia de verificación | `agent-kit/agent-rules/TESTING.md` |
| Código Python | `agent-kit/agent-rules/PYTHON.md` |
| Schemas, contratos, validación | `agent-kit/agent-rules/VALIDATION.md` |
| Autenticación, secretos, boundaries de confianza | `agent-kit/agent-rules/SECURITY.md` |
| Logs, métricas, trazas | `agent-kit/agent-rules/OBSERVABILITY.md` |
| Compuertas de docs o de planificación | `agent-kit/agent-rules/DOCUMENTATION.md` |
| Hay que comparar con el comportamiento actual | El `specs.md` actual de la feature |
| No está claro si una feature existe | Lista primero `docs/features/` |

> [!TIP]
> Recupera **justo a tiempo**. Un contexto grande no es lo mismo que un contexto útil: cada doc que no viene a cuento baja la señal.

## Higiene del contexto: limpiar, compactar, traspaso

Tres movimientos para gestionar el estado de la sesión.

> [!TIP]
> ¿Vigilas el tamaño del contexto? La **zona inteligente** va de 0 a 100k tokens. A partir de unos 120k tokens la atención se degrada rápido y el modelo entra en la «zona tonta». Si la sesión se siente pesada, mira el recuento de tokens. Si te acercas a 100k, escribe un traspaso y empieza de cero en lugar de compactar: cada compactación añade una capa de distorsión. Una sesión limpia razona mejor que una larga.

| Movimiento | Cuándo usarlo | Señal |
|---|---|---|
| **`/clear`** | Cambió el objetivo | Empiezas una tarea nueva; la sesión actual se ha desviado; acaba de terminar una depuración ruidosa |
| **`/compact`** | La continuidad sigue importando, pero el contexto pesa | La misma tarea continúa; la conversación es larga; el detalle reciente sigue siendo pertinente |
| **traspaso** | Una sesión nueva retoma un slice concreto | Cambias de agent; retomas mañana; quieres un arranque limpio sin la carga de tokens |

**Pistas prácticas:**

- Te acercas al límite de tokens → `/compact`
- Girar hacia un trabajo que no tiene que ver → `/clear`
- Por hoy basta, y el trabajo sigue después → escribe un traspaso en `.local-context/` y haz `/clear`

**Regla de almacenamiento del traspaso:** escribe los archivos de traspaso en `.local-context/`. Git los ignora y nunca se registran.

## Antes del commit: reconciliar

Antes del commit, el código y el contexto durable no pueden contradecirse.

### Lista de reconciliación

- [ ] El comportamiento implementado coincide con el `specs.md` actual
- [ ] El `plan.md` actual refleja lo que de verdad ocurrió
- [ ] `changelog.md` tiene una entrada por cada cambio no trivial de este ciclo
- [ ] Arquitectura o guía de docs actualizadas si cambió conocimiento durable del proyecto
- [ ] Glosario actualizado si cambió el vocabulario
- [ ] Nada importante existe solo en el chat o en `.local-context/`
- [ ] Los archivos de `.local-context/` quedan fuera del commit

> [!WARNING]
> El trabajo no está cerrado si el código es correcto y el contexto durable está desfasado. El contexto desfasado es deuda técnica que se acumula en cada sesión.

### Un caso real

Acabas de implementar la facturación de organizaciones multi-tenant. El código funciona y los tests pasan. Antes de hacer el commit:

1. ¿`specs.md` sigue diciendo «facturación por usuario» o ya lo actualizaste a «facturación por organización»? → Actualiza la spec.
2. ¿Añadiste un campo `tenantId` al schema? → Actualiza `docs/database.md` y `docs/glossary.md`.
3. ¿El enfoque cambió por el camino? → Actualiza `plan.md`.
4. ¿Hay un `.local-context/investigation-pricing.md` con hallazgos que deberían vivir en `docs/`? → Pásalo.

## Antipatrones

- Empezar a trabajar sin leer los docs del proyecto (`docs/docs-guide.md`, `docs/adr/changelog.md`)
- Cargar todas las carpetas de feature, venga o no al alcance
- Tratar la memoria del chat como memoria del proyecto
- Tratar `.local-context/` como documentación durable
- Crear carpetas de feature duplicadas para el mismo trabajo
- Dejar docs de la feature desfasados después de que la implementación cambie de dirección
- Registrar en git traspasos locales o artefactos de sesión
- Tratar las specs como objetivo de compilación e ignorar el código real

## Relacionado

- [lifecycle.md](lifecycle.md): el flujo de desarrollo completo
