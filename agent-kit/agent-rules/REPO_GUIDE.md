---
triggers: [placement, structure, new-file, new-folder, codemap, layout]
requires: [CORE]
see-also: [ARCHITECTURE, DOCUMENTATION]
---

# Layout del repositorio y dónde va cada cosa

**Mapa del código** por defecto del kit: dónde viven los archivos y las carpetas, y cómo dependen unas capas del paquete de otras. Para contratos tipados entre capas, imports circulares y límites de abstracción, véase [ARCHITECTURE](ARCHITECTURE.md). Los cambios de layout propios del proyecto van en `docs/adr/` (ADR de layout) y en `docs/docs-guide.md` §3. Si no es Python, o el layout es otra: anótalo en §3 y mira [`../README.md`](../README.md).

Cargar cuando: vayas a crear un archivo o una carpeta, decidas qué capa es dueña de un cambio, o respondas a «¿dónde va X?». **Sáltalo si:** no creas archivos ni carpetas y la colocación ya está clara.

A diferencia de un doc ya creado en el proyecto, este archivo guarda la **layout por defecto** que asume el agent-kit. Las desviaciones propias del proyecto van en `docs/docs-guide.md` §3 y en `docs/adr/` (un ADR por cada desviación de estructura).

## Mapa de primer nivel por defecto

```text
repo-root/
|-- AGENTS.md         # agent entrypoint (from agent-kit/AGENTS.md template)
|-- agent-kit/        # rules, playbooks, skeletons, adopt.py
|-- docs/
|   |-- features/
|   |-- adr/
|   |-- database.md
|   |-- glossary.md
|   `-- docs-guide.md
|-- notebooks/
|-- pyscripts/      # optional — exploratory scripts (see REPO-3)
|-- scripts/
|-- tests/
|-- <package_name>/
|-- pyproject.toml
`-- Makefile
```

Si el repositorio real se desvía, anótalo en `docs/docs-guide.md` §3 y registra los cambios en `docs/adr/` (un ADR nuevo por desviación).

## Reglas

### REPO-1 La carpeta de la feature es la unidad de alcance [OBLIGATORIO]

Cada feature vive en `docs/features/<feature>/` con:

| Archivo | Para qué |
|---|---|
| `specs.md` | Qué y por qué |
| `plan.md` | Cómo, y las unidades de trabajo atómicas |
| `report.md` | Qué se construyó de verdad (se crea al cerrar el ciclo) |
| `changelog.md` | Narrativa de cómo evolucionó |

`docs/adr/changelog.md` indexa los ADR de estructura (véase **DOC-10**). La misma convención de `changelog.md` en minúsculas. El skeleton es otro (`_adr.md` §Index).

«Feature» cubre features para quien usa el sistema, subsistemas o refactorizaciones grandes. Nunca partas un alcance coherente en carpetas paralelas.

### REPO-2 Las capas del paquete tienen responsabilidades fijas [OBLIGATORIO]

Layout por defecto del paquete:

```text
<package_name>/
|-- api/          # rutas FastAPI (response_model, Depends)
`-- core/         # configuración, logger, tipos, excepciones
```

El SQL de persistencia, cuando el proyecto lo tenga, vive en su propio módulo. No vive dentro de `api/routes/`. Las tablas se declaran en SQL. Véase **PER-1** (`PERSISTENCE.md`).

Responsabilidades:

| Carpeta | Es responsable de | No es responsable de |
|---|---|---|
| `api/routes/` | Interpretar la petición y cablear la respuesta | SQL, decisiones de negocio |
| `core/` | Configuración, registro, tipos compartidos, excepciones | Código de dominio |
| Módulo de persistencia | Queries SQL reutilizables | Abrir la conexión a escondidas, interpretar la petición HTTP |

Quédate solo con las carpetas que existen en el proyecto. No inventes capas que el repositorio no tiene.

**Dirección de las dependencias.** Las capas de abajo no deben importar de las de arriba:

```text
api/ (rutas FastAPI)
  ->
módulo de persistencia (queries SQL)
  ->
core/ (config, logger, exceptions)
```

La infraestructura va en `core/`. El comportamiento de dominio no vive ahí. El código de producción vive en el paquete. La exploración se queda en `notebooks/WIP/` o en `pyscripts/` (véase REPO-3).

### REPO-3 La exploración se queda fuera del paquete [RECOMENDADO]

- Los prototipos y la exploración viven en `notebooks/WIP/` o en `pyscripts/`.
- El código que pasa a producción entra en el paquete antes de que lo reutilice `api/`.
- Los scripts de utilidad y de CI viven en `scripts/`, no en el paquete.

### REPO-4 Los tests reflejan el layout del paquete [OBLIGATORIO]

- `tests/` refleja `<package_name>/` uno a uno.
- Nombres y layout: **TEST-12** (`TESTING.md`).
- Capa nueva → carpeta de tests que le corresponde. No esparzas tests dentro del paquete.

### REPO-5 Query antes de crear una carpeta de primer nivel [OBLIGATORIO]

Antes de añadir una carpeta que no está en el mapa por defecto ni en las excepciones del proyecto, para y confirma. Una carpeta nueva de primer nivel es una decisión de estructura, no de colocación. Anótala en un ADR nuevo bajo `docs/adr/` y en `docs/docs-guide.md` §3. No basta con un cambio registrado en git sin decirlo.

## Mapa rápido de colocación

| Necesidad | Va en |
|---|---|
| Ruta FastAPI | `api/routes/` |
| Contrato de entrada o de salida | modelo Pydantic junto a la ruta, o en `core/types` |
| Query SQL reutilizable | módulo de persistencia, fuera de las rutas |
| SQL de una tabla | junto al módulo de persistencia |
| Excepciones de dominio | `core/exceptions.py` |
| Exploración que aún no está en producción | `notebooks/WIP/` o `pyscripts/` |
| Script de utilidad o de CI | `scripts/` |

### REPO-6 `AGENTS.md` anidado en repositorios con varios paquetes [RECOMENDADO]

En un repositorio con varios paquetes, coloca un `AGENTS.md` extra en un subpaquete cuando ese paquete necesite otros comandos, otros límites u otra layout que la raíz. Manda el archivo más cercano a la ruta que se edita. Los archivos de subpaquete deben apuntar al `AGENTS.md` de la raíz para el ciclo compartido y las reglas de docs. No los dupliques.

## Antipatrones

- SQL dentro de una ruta.
- Abrir la conexión dentro de un ayudante que debería recibirla. Véase **PER-4** (`PERSISTENCE.md`).
- Importar `api/` desde el módulo de persistencia o desde `core/` (la dirección de las dependencias es de un solo sentido: REPO-2).
- Crear una carpeta de primer nivel nueva sin anotar la decisión en `docs/adr/`.

## Excepciones del proyecto

Desviaciones propias del repositorio: `docs/docs-guide.md` §3 (única fuente). Esta sección no guarda una excepción distinta. Véase **DOC-6** (`DOCUMENTATION.md`).

## Véase también

- [ARCHITECTURE](ARCHITECTURE.md)
- [DOCUMENTATION](DOCUMENTATION.md)
- [PERSISTENCE](PERSISTENCE.md)
- [CORE](CORE.md)
