# agent-kit

Harness portable para agents de código: reglas, playbooks, skeletons de docs y un script de arranque. Copia esta carpeta en la **raíz del repositorio que usa el kit** (junto al código de la aplicación). El procedimiento del ciclo vive en `playbooks/`; no hace falta un IDE concreto.

## Arranque rápido

Desde la raíz de ese repositorio (después de copiar `agent-kit/`):

```bash
python agent-kit/adopt.py --dry-run --agents
python agent-kit/adopt.py --agents
python agent-kit/adopt.py --agents --feature my-feature
```

- `--agents` copia `agent-kit/AGENTS.md` a `./AGENTS.md` y crea la base de `docs/`.
- `--feature <slug>` añade `docs/features/<slug>/{specs,plan,changelog}.md` (no `report.md`; créalo al cerrar el ciclo).
- Los archivos que ya existen se conservan, salvo que pases `--force`.

## Después del arranque

1. El repo debe exponer `make test`, `make lint`, `make format` y `make setup`. Ajústalos en `AGENTS.md` §Comandos solo si los nombres cambian. El PR es opcional: si no abres uno, el cierre es el diff local.
2. Rellena `docs/docs-guide.md` §1 (docs exigidos) y §3 (excepciones; no hay §2).
3. Edita `docs/adr/0001-system-context.md` para este proyecto.
4. Lee `agent-kit/agent-rules/DOCUMENTATION.md` §DOC-4 para el mapa de skeletons.

El borrador de la sesión vive en `.local-context/`, en la raíz. Git lo ignora: no lo guarda.

## Perfil del kit (valor por defecto de la plantilla)

Este kit asume **Python con FastAPI**: `uv`, Pydantic, SQLite con SQL explícito, el layout de paquetes de `REPO_GUIDE.md` y `tests/` en espejo.

Carga siempre `agent-kit/agent-rules/CORE.md`. El resto de reglas, cárgalas solo cuando hagan falta, vía `agent-kit/agent-rules/RULES.md`. No cargues el índice entero.

## Si no es Python, o el layout es otra

Anota las desviaciones en `docs/docs-guide.md` §3. Excepciones habituales:

| Área | Qué hacer |
|---|---|
| Pila / comandos | Sustituye `AGENTS.md` §Comandos. Anota la cadena de herramientas en §3 |
| Layout | Un ADR en `docs/adr/` y las excepciones de `REPO_GUIDE.md` en §3 |
| Persistencia | Sáltate `PERSISTENCE.md` si el proyecto no guarda datos |
| Rutas HTTP | Sáltate `PYTHON.md` PY-13, PY-15 y PY-16 si no hay API |
| Docs de feature | Conserva el ciclo `docs/features/`. Los skeletons no dependen de la pila |

Si dudas, trata el trabajo como no trivial y documenta las excepciones de forma explícita (**DOC-6**).

## Layout

```
agent-kit/
├── README.md          ← this file
├── AGENTS.md          ← template for repo root
├── adopt.py           ← bootstrap script
├── playbooks/         ← procedimiento del ciclo (cualquier agent)
├── agent-rules/       ← engineering rules (SCREAMING_SNAKE.md)
└── skeletons/         ← templates for docs/
```

Índice canónico de reglas: `agent-kit/agent-rules/RULES.md`.
