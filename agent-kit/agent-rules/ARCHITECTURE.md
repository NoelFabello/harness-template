---
triggers: [architecture, module, package, layer, abstraction, dependency, boundary, contract]
requires: [CORE]
see-also: [REPO_GUIDE, PYTHON, PERSISTENCE, VALIDATION]
---

# Arquitectura y modularización

**Contratos de capas del kit:** formas tipadas, arreglo de imports circulares y disciplina con las abstracciones. Las decisiones de estructura del proyecto viven en `docs/adr/` (véase **DOC-10**). El mapa del código por defecto y la dirección de las dependencias: [REPO_GUIDE](REPO_GUIDE.md) REPO-2.

Cargar cuando: definas contratos entre capas, arregles imports circulares, introduzcas abstracciones o resuelvas un desvío de estructura que el mapa por defecto no responde solo. **Sáltalo si:** no tocas límites entre capas, imports circulares ni abstracciones nuevas.

Las convenciones de las rutas de FastAPI viven en [PYTHON](PYTHON.md) PY-13.

## Reglas

### ARCH-1 Cruza los límites con formas tipadas [OBLIGATORIO]

Cuando una capa entrega resultados a otra, usa un schema o un tipo de retorno explícito. No pases objetos `dict` en crudo ni tuplas sin tipo a través de un límite público o entre capas.

```python
# good
def list_items(db: sqlite3.Connection, *, limit: int) -> list[Item]: ...

# bad
def get_headlines(db, limit=100) -> dict: ...
```

Puede haber diccionarios locales dentro de funciones privadas pequeñas, si esa forma no sale de la función.

### ARCH-2 Corrige los imports circulares en el diseño [OBLIGATORIO]

Si dos módulos se importan entre sí, uno de los dos tiene una responsabilidad que no le toca. Coloca el código según [REPO_GUIDE](REPO_GUIDE.md). No escondas el problema con imports tardíos ni con anotaciones en cadena.

### ARCH-3 Evita los cajones de sastre genéricos [RECOMENDADO]

No crees `utils.py`, `helpers.py` ni `common.py` como cajón de sastre. Si el código tiene una responsabilidad real, dale un sitio real según [REPO_GUIDE](REPO_GUIDE.md). Véase **CORE-7** (`CORE.md`).

## Antipatrones

- Devolver un `dict` pelado a través de un límite entre capas (véase ARCH-1).
- Imports tardíos en lugar de arreglar de quién es el módulo (véase ARCH-2).
- Introducir clases base o capas de abstracción a la primera repetición.
- Crear carpetas o módulos antes de que el límite haga falta de verdad.
- Reglas de negocio escritas dentro del SQL. Véase **PER-1** (`PERSISTENCE.md`).

## Excepciones del proyecto

Contratos de capas propios del proyecto: `docs/docs-guide.md` §3 (única fuente). Cambios de layout: `docs/adr/`. Esta sección no guarda una excepción distinta. Véase **DOC-6**, **DOC-10** (`DOCUMENTATION.md`).

## Véase también

- [REPO_GUIDE](REPO_GUIDE.md)
- [CORE](CORE.md)
- [PYTHON](PYTHON.md)
- [PERSISTENCE](PERSISTENCE.md)
- [VALIDATION](VALIDATION.md)
