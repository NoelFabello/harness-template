# AGENTS.md

Plantilla del punto de entrada del agent en la **raíz del repositorio**. `python agent-kit/adopt.py --agents` copia este archivo a `./AGENTS.md`. Las rutas (`agent-kit/…`, `docs/…`) asumen ese layout. Léelo al empezar cada sesión.

El conocimiento del dominio vive en `docs/`. Las reglas, en `agent-kit/agent-rules/`. El procedimiento, en `agent-kit/playbooks/`. Los skeletons, en `agent-kit/skeletons/`.

> **Primer uso**
> 1. Copia `agent-kit/` a la raíz del proyecto.
> 2. `python agent-kit/adopt.py --agents` (añade `--feature <slug>` si arrancas una feature).
> 3. Rellena §Comandos y `docs/docs-guide.md` §3.
> 4. Confirma §Límites. `.local-context/` es borrador local (git lo ignora).
> 5. En cada fase, sigue el playbook de la tabla. Detalle: [`agent-kit/README.md`](agent-kit/README.md).

---

## Rol y alcance

**Perfil del kit:** Python (plantilla). Cambia pila, comandos y layout en `docs/docs-guide.md` §3.

El trabajo se organiza por features, en `docs/features/<feature>/`. Un cambio no trivial sigue el [ciclo de trabajo](#ciclo-de-trabajo). En un repositorio con varios paquetes, un `AGENTS.md` anidado manda debajo.

---

## Ciclo de trabajo

Tarea no trivial: cinco fases. Trabajo ligero: nombra las fases que saltas y por qué.

### Tamaño del trabajo

| Tamaño | Cuándo | Docs de la feature | Modo | Controles |
|---|---|---|---|---|
| **Ligero** | Errata. No cambia comportamiento ni contrato | Ninguno | _(ninguno)_ | Cierre local; PR si se abre |
| **Standard** | Cambia comportamiento. Alcance limitado | `specs.md` + `plan.md` | `standard` | Spec, plan, cierre |
| **Full** | Migrations, contratos, seguridad o impacto amplio | `specs.md` + `plan.md` | `full` | Spec, plan, cierre |

`Harness mode` en metadatos de spec y plan. Recorte: [`DOCUMENTATION.md` §DOC-2](agent-kit/agent-rules/DOCUMENTATION.md).

```
Context → Spec ──[Spec Review]──► Plan ──[Plan Review]──► Build ──[Cierre]──► Document
```

Cierre = PR si lo hay; si no, diff local + [verificación](#verificación-antes-del-pr). Vueltas: spec poco clara → Contexto. Suposición rota → Plan. Docs desfasados → Documentación.

| Fase | Playbook | Artefactos |
|---|---|---|
| **Contexto** | [`playbooks/context.md`](agent-kit/playbooks/context.md) | `AGENTS.md`, `docs-guide.md`, ADR, glosario |
| **Spec** | [`playbooks/spec.md`](agent-kit/playbooks/spec.md) | `docs/features/<feature>/specs.md` |
| **Plan** | [`playbooks/plan.md`](agent-kit/playbooks/plan.md) | `docs/features/<feature>/plan.md` |
| **Construcción** | [`playbooks/build.md`](agent-kit/playbooks/build.md) | código, tests |
| **Documentación** | [`playbooks/close.md`](agent-kit/playbooks/close.md) | glosario, `changelog.md`, `report.md` |

**Paradas humanas.** Una persona aprueba antes de la fase siguiente.

| Cuándo | Qué se revisa |
|---|---|
| Tras la spec | `specs.md`: alcance, AC, reglas de negocio |
| Tras el plan | `plan.md`: §1 enfoque, §2 tareas, §3 pruebas |
| Tras la construcción | Diff (PR o local): implementación, tests, docs |

---

## Arranque de sesión

1. `agent-kit/agent-rules/CORE.md`
2. `docs/docs-guide.md` si existe (manda sobre el kit)
3. El playbook de la fase (`agent-kit/playbooks/`)

Resto: [`RULES.md`](agent-kit/agent-rules/RULES.md) (un archivo) y [`DOCUMENTATION.md` §DOC-1](agent-kit/agent-rules/DOCUMENTATION.md).

---

## Comandos

El repo tiene un `Makefile`. Los targets no cambian; el Makefile llama a uv/pytest. Excepciones en `docs/docs-guide.md` §3.

| Acción | Comando |
|---|---|
| Instalar | `make setup` |
| Tests | `make test` |
| Un test | fila `Comando` de `plan.md` §3 |
| Lint | `make lint` |
| Formato | `make format` |
| Ejecutar la app | _(propio del proyecto)_ |

En un repo con varios paquetes, limita a los paquetes tocados. Pila: [`PYTHON.md`](agent-kit/agent-rules/PYTHON.md), [`TESTING.md`](agent-kit/agent-rules/TESTING.md).

---

## Verificación antes del PR

Antes de pedir revisión, mergear o dar el trabajo por cerrado:

- [ ] Tests del comportamiento que cambiaste
- [ ] Lint y formato en archivos tocados
- [ ] Trabajo no trivial: docs de feature y docs base alineados con el código (`DOCUMENTATION.md` §DOC-8)
- [ ] Sin secretos ni `.local-context/`
- [ ] Separas ejecutado de escrito (`CORE.md` §COOP-3)

---

## Pull requests

El PR es **opcional**. Si no hay remoto o no abres PR, la tercera parada es el diff local más esta verificación. No subas al servidor (véase [Límites](#límites)).

Si abres PR: título `[<feature>] <impacto corto>`. Incluye qué y por qué, enlace a la feature, evidencia de tests, tamaño del trabajo / fases saltadas, preguntas abiertas. Una persona publica el PR.

---

## Límites

Detalle: [`CORE.md`](agent-kit/agent-rules/CORE.md) (**COOP-1**–**COOP-3**).

**Pregunta antes:** cambiar alcance, AC o reglas de negocio a mitad de construcción; añadir dependencias, migrations u operaciones que borren datos; saltarte una fase en trabajo no trivial.

**Nunca:** subir al servidor ni saltarte hooks de git; registrar secretos o `.local-context/`; inventar reglas de negocio (**COOP-1**); modificar archivos sin petición ni plan confirmado.

Las paradas spec, plan y cierre (PR o diff local) son obligatorias en trabajo no trivial.

---

## Dónde vive el conocimiento durable

`docs/adr/`, `docs/glossary.md`, `docs/docs-guide.md`, `docs/database.md` y `docs/features/<feature>/{specs,plan,changelog,report}.md`. Si falta un doc, créalo desde `agent-kit/skeletons/`. [`DOCUMENTATION.md` §DOC-4](agent-kit/agent-rules/DOCUMENTATION.md). Borrador: `.local-context/`. Pasa hechos durables a `docs/` antes de cerrar.
