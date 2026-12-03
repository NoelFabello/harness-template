
# Harness template

Guías, reglas y plantillas para que el trabajo de ciencia de datos e ingeniería de datos asistido por IA sea reproducible, revisable y quede documentado, sin perder velocidad.

![guías: estable](https://img.shields.io/badge/guides-stable-22c55e) ![harness: experimental](https://img.shields.io/badge/harness-experimental-eab308) ![instalador: no construido](https://img.shields.io/badge/installer-not%20built-94a3b8)

---

## Un metarepo, no un proyecto

Este repositorio **no** es código de aplicación. Es un **metarepo**: una única fuente de guías, reglas, plantillas y automatizaciones (aún tempranas) de la que beben otros repositorios y quienes desarrollan. Tres públicos distintos se llevan partes distintas.

```mermaid
---
config:
  theme: neutral
---
flowchart LR
    accTitle: Relación entre metarepo y repositorio
    accDescr: Cómo las guías y el agent-kit pasan al repositorio del proyecto. El IDE es opcional.

    metarepo["Este metarepo<br/>(guías, agent-kit)"]
    target["Tu repositorio<br/>(código real + docs/)"]
    ide["IDE o agent<br/>(opcional)"]

    metarepo -->|copia a mano| target
    metarepo -->|referencia| ide
    ide <-->|lee y escribe| target

```

| Carpeta                                                             | Público                 | Cómo se consume                                 | Estado              |
| ------------------------------------------------------------------- | ----------------------- | ----------------------------------------------- | ------------------- |
| [`guides/`](./guides/)                                              | Quien está aprendiendo  | Se lee aquí. No se copia.                       | Estable             |
| [`agent-kit/`](./agent-kit/)                                        | Repositorios de proyecto | Se copia **a mano** en la raíz del repositorio. | Estable (manual)    |

> [!IMPORTANT]
> El **núcleo** es el ciclo más el `agent-kit/` (reglas, skeletons, **playbooks**). Un agent que lea `AGENTS.md` y `agent-kit/playbooks/` tiene el harness.

---

## El ciclo de desarrollo

Cinco fases, tres paradas de revisión humana. El núcleo estable del marco. La referencia completa está en [`guides/onboarding/lifecycle.md`](./guides/onboarding/lifecycle.md).

```mermaid
---
config:
  theme: neutral
---
flowchart LR
    accTitle: Ciclo de desarrollo con revisiones humanas
    accDescr: Cinco fases, de Contexto a Documentación, con la revisión de Spec, la del plan y el cierre (PR o diff local) como paradas humanas.

    ctx["Contexto"] --> spec["Spec"]
    spec --> rev1(["Revisión de Spec"])
    rev1 --> plan["Plan"]
    plan --> rev2(["Revisión de Plan"])
    rev2 --> build["Construcción"]
    build --> rev3(["Cierre"])
    rev3 --> doc["Documentación"]
    doc --> done(("Listo"))

    classDef ok fill:#f0fdf4,stroke:#16a34a,stroke-width:1.5px,color:#14532d

    class done ok
```

### Fases

| Fase                | Qué haces                                                                                         | Artefactos habituales                              |
| ------------------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **Contexto**        | Cargas `AGENTS.md` y los docs del proyecto para que la IA se apoye en ellos y no adivine.       | `AGENTS.md`, `docs/docs-guide.md`, `docs/adr/`, glosario |
| **Spec**  | Defines qué cambia, por qué, y qué significa «hecho», antes de tocar código.                     | `docs/features/<feature>/specs.md`                 |
| **Plan**            | Decides cómo cortar, probar y documentar.                                                         | `docs/features/<feature>/plan.md`                  |
| **Construcción**    | Entregas slices pequeños y revisables, con evidencia (ejecución de tests, salida de notebook).   | código, tests, salidas de notebook                 |
| **Documentación**   | Actualizas cada doc durable que el cambio tocó.                                                   | glosario, changelog, `report.md`         |

### Paradas de revisión humana

Tres puntos en los que una persona, no la IA, tiene que aprobar antes de seguir. El ciclo no pasa una parada sin esa aprobación.

| Parada              | Qué se revisa                                                       | Quién                         |
| ------------------- | ------------------------------------------------------------------- | ----------------------------- |
| **Revisión de Spec** | `specs.md`: alcance, criterios de aceptación, reglas de negocio.  | Experto del dominio o responsable |
| **Revisión de Plan** | `plan.md`: §1 enfoque, §2 tareas, §3 pruebas.            | Responsable técnico           |
| **Cierre**           | Diff (PR si lo hay; si no, local): implementación, tests y docs.   | Quien desarrolla / quien revisa |

**Regla fija:** el trabajo ligero puede saltarse fases, pero hay que nombrar las que se saltan. Suele ir en el PR, en el changelog o en las notas de cierre. El PR no es obligatorio en un repo personal.

---

## Adopción

Copia el kit a un repositorio de proyecto y arranca sus documentos. No hay instalador: la copia de `agent-kit/` es el paso manual.

1. Copia [`agent-kit/`](./agent-kit/) a la raíz del repositorio. Las reglas van en `agent-kit/agent-rules/` con nombre `SCREAMING_SNAKE.md`. Los documentos del proyecto, bajo `docs/`, van en minúsculas. Véase [`agent-kit/agent-rules/RULES.md`](./agent-kit/agent-rules/RULES.md).
2. Desde esa raíz, mira qué va a crear el script y luego créalo:

   ```bash
   python agent-kit/adopt.py --dry-run --agents --feature <feature>
   python agent-kit/adopt.py --agents --feature <feature>
   ```

   `--agents` copia `agent-kit/AGENTS.md` a `./AGENTS.md` si todavía no existe. `--feature` crea `docs/features/<feature>/` con `specs.md`, `plan.md` y `changelog.md`. El script también crea `docs/docs-guide.md`, `docs/glossary.md`, `docs/database.md` y `docs/adr/` desde [`agent-kit/skeletons/`](./agent-kit/skeletons/), y añade `.local-context/` al `.gitignore`. Los archivos que ya existen se conservan. `--force` los sobrescribe. `report.md` se añade al cerrar el ciclo, no en este paso.

3. Ajusta el `AGENTS.md` de la raíz: §Comandos y §Límites. El repo debe exponer `make test` / `make lint` / `make format` (el Makefile llama a uv). Las excepciones van en `docs/docs-guide.md` §3. El PR es opcional.
4. Rellena `specs.md` y `plan.md` en el modo `standard` o `full`. Qué secciones entran en cada modo está en `_specs.md` y `_plan.md`.

El repositorio queda así:

```text
repo-root/
├── AGENTS.md
├── agent-kit/
├── .gitignore                   ← excluye .local-context/
└── docs/
    ├── adr/                     ← changelog.md + 0001-system-context.md
    ├── database.md
    ├── glossary.md
    ├── docs-guide.md
    └── features/<feature>/
        ├── specs.md
        ├── plan.md
        └── changelog.md

.local-context/                  ← notas de la sesión; git lo ignora
```

Los playbooks viajan dentro de `agent-kit/`. `AGENTS.md` es el punto de entrada.

---

## Mapa del repositorio y glosario

```text
this-metarepo/
├── guides/              ← puesta en marcha y el ciclo en detalle
├── agent-kit/
│   ├── adopt.py         ← arranque de docs/ + .gitignore en los repos que usan el kit
│   ├── AGENTS.md        ← plantilla que se copia a la raíz al adoptar
│   ├── playbooks/       ← procedimiento del ciclo (viaja con el kit)
│   ├── agent-rules/     ← reglas que los agents cargan justo a tiempo
│   └── skeletons/       ← plantillas de docs/ en los repos que usan el kit
```

<details>
<summary><strong>Glosario rápido</strong></summary>

- **Agent de código**: herramienta dirigida por un LLM que lee y edita el repositorio.
- **Ingeniería de contexto**: controlar a propósito qué ve un agent, para que su salida se apoye en hechos.
- **SDD (Spec-Driven Development)**: escribir la spec antes que el código, para tener algo con lo que medir al agent.
- **Punto de entrada de la IA**: la instrucción que la herramienta trata como guía del proyecto. Es `AGENTS.md`, en la raíz del repositorio. Si una herramienta busca otro archivo, ese archivo es solo un puntero a `AGENTS.md`, sin contenido propio.
- **agent-kit**: reglas, playbooks, skeletons, `adopt.py` y la plantilla de `AGENTS.md` que se copia a un repositorio de proyecto.
- **playbook**: procedimiento de una fase del ciclo. Vive en `agent-kit/playbooks/`. No depende de un IDE.
- **adopt.py**: script dentro de `agent-kit/` que crea la estructura de `docs/`, el `.gitignore` (`.local-context/`) y, si se pide, el `AGENTS.md` de la raíz, después de copiar el kit a mano.
- **Slice vertical**: un trozo mínimo de punta a punta de una feature (datos → lógica → salida), en lugar de una capa entera.

</details>
