---
triggers: [python, .py, function, class, import, type hint, pandas, dataclass, pydantic, fastapi]
requires: [CORE]
see-also: [ARCHITECTURE, VALIDATION, TESTING]
---

# Convenciones de Python

Reglas de Python para tipos, efectos secundarios, contenedores, uso de pandas, convenciones de frameworks, manejo de errores y disciplina async.

Cargar cuando: escribas o revises código Python. **Sáltalo si:** el cambio no toca Python. Dentro del archivo: PY-13, PY-15 y PY-16 si no hay API; PY-4–PY-6 y PY-12 si no usas pandas.

## Reglas

### PY-1 Evita `Any` salvo que sea inevitable [RECOMENDADO]

Usa `Any` solo al cruzar hacia un límite de terceros sin tipos que no se pueda modelar con limpieza. No lo uses para silenciar una duda.

### PY-2 Deja los efectos secundarios en los bordes [OBLIGATORIO]

La entrada/salida, las escrituras en base de datos, el registro y las llamadas de red deben vivir en los bordes del flujo. No dentro de los ayudantes de transformación.

### PY-3 Elige los contenedores a propósito [OBLIGATORIO]

Usa Pydantic v2 en los límites de la API. Usa `dataclass` para estructuras internas simples. Véase **ARCH-1** (`ARCHITECTURE.md`). No pases un `dict` en crudo a través de un límite entre capas. Usa `model_dump()`, no el `.dict()` en desuso.

### PY-4 Evita la asignación encadenada de pandas [OBLIGATORIO]

Usa `.loc` o un `.copy()` explícito cuando modifiques trozos de un DataFrame. No te fíes del comportamiento de vista frente a copia.

### PY-5 Haz obvios el grano y la forma del DataFrame [RECOMENDADO]

Cuando devuelvas un DataFrame, documenta el grano esperado (qué representa cada fila). Prefiere una selección explícita de columnas frente al comportamiento por posición.

### PY-6 Convenciones de pandas [RECOMENDADO]

Trata los DataFrame como tablas SQL: por columnas, no por posición. Las reglas `PD` de Ruff imponen casi todo esto.

- Sufijo `_df` en los DataFrame con nombre. Nunca `df` solo [RECOMENDADO].
- Nunca `inplace=True`. Reasigna [OBLIGATORIO].
- Nunca te fíes de la identidad del índice de filas. Filtra con `.loc[...]` o `.query(...)`. Evita `.iloc` fuera de los casos que de verdad son por posición [OBLIGATORIO].
- Una columna: `df["col"]`. Varias columnas: `df.loc[:, ["a", "b"]]`. Sin acceso por punto [OBLIGATORIO].
- Modifica columnas con `.assign(...)`, no con `df["new"] = ...` directo dentro de una transformación [RECOMENDADO].
- Encadena las operaciones de arriba abajo. Evita variables intermedias `*_tmp_df` [RECOMENDADO].
- `merge()` mejor que `join()` cuando importan las claves [RECOMENDADO]. `groupby(..., as_index=False)` para que las columnas agrupadas sigan siendo columnas [RECOMENDADO].
- Primero, operaciones vectorizadas. Luego, `Series.map`. `apply` solo cuando ninguna de las dos encaja. `iterrows` solo cuando la salida no es un DataFrame [RECOMENDADO].
- Persiste con `to_csv` (lo lee una persona) o `to_parquet` (conserva tipos al leer y escribir). Siempre `index=False`, salvo que el índice signifique algo [OBLIGATORIO].

### PY-7 Flujo de dependencias y de pre-commit [OBLIGATORIO]

**Valor por defecto de la plantilla:** el agent llama a **`make test` / `make lint` / `make format` / `make setup`** (`AGENTS.md` §Comandos). Por debajo, **uv** (`uv add`, `uv sync`, `uv run`). Registra `uv.lock` en git. **pre-commit** para los hooks. No te saltes los hooks. Resolución reproducible: **SEC-8** (`SECURITY.md`). Cambia los targets en `docs/docs-guide.md` §3.

### PY-8 Sintaxis moderna de tipos [OBLIGATORIO]

Usa la sintaxis disponible en el `requires-python` del proyecto (la plantilla apunta a Python 3.14):

- `list[X]`, `dict[K, V]`, `tuple[X, ...]` en lugar de `List`, `Dict`, `Tuple` de `typing` (PEP 585).
- `X | None` en lugar de `Optional[X]`. `X | Y` en lugar de `Union[X, Y]` (PEP 604).

Importa de `typing` solo lo que no tiene forma integrada (`Annotated`, `TypeVar`, `Protocol`, `Generic`, etc.).

### PY-9 Lint y comprobación de tipos [OBLIGATORIO]

**Valor por defecto de la plantilla:** Ruff para lint y formato. `ty` para los tipos. deptry para los imports declarados. No silencies una regla sin un comentario. Cambia la cadena de herramientas en `docs/docs-guide.md` §3.

### PY-10 Docstrings al estilo Google, nunca vacíos [OBLIGATORIO]

- Cada módulo: un docstring de cabecera que diga para qué sirve. Sin autoría, correo ni fecha.
- Cada función, método y clase públicos: docstring al estilo Google (resumen de una línea y luego `Args:` / `Returns:` / `Raises:` cuando apliquen). Documenta **todos** los argumentos, o ninguno. Las listas a medias no valen.
- Los huecos vacíos como `"""."""` están prohibidos.

### PY-11 Cabeceras de licencia en archivos Python y bash [OBLIGATORIO]

**Valor por defecto de la plantilla:** cada archivo `.py` y `.sh` lleva la cabecera de licencia del proyecto, la de `.license.tmpl`. Archivos nuevos: `make license-headers`. Compruébalo con `make license-check`.

### PY-12 Convenciones de visualización [OBLIGATORIO]

**Valor por defecto de la plantilla:** Altair o Seaborn, con el tema del subpaquete `viz/`. No estilos de matplotlib improvisados. Etiquetas en el idioma del proyecto, legibles, con unidades. Nombres: reglas `N` de Ruff.

### PY-13 Convenciones de rutas FastAPI [OBLIGATORIO]

- Un archivo por feature, en `api/routes/<feature>.py`. Crea el router con `APIRouter(prefix="/<feature>", tags=["<Area>"])` e inclúyelo desde `api/main.py` con `api_router.include_router(...)`.
- Cada endpoint declara la forma de la respuesta con `response_model=...` o con una anotación de retorno tipada. No devuelvas un `dict` sin tipo.
- Inyecta las dependencias con `Depends(...)` (ajustes, usuario actual). Si la ruta necesita la base, la conexión se abre en el borde: **PER-4** (`PERSISTENCE.md`).
- Lanza `HTTPException` para los fallos con forma HTTP, en el límite de la ruta. Las capas de dentro lanzan excepciones de dominio (véase PY-15). La ruta las traduce.
- Códigos de estado: `200` éxito, `201` creado, `404` no encontrado, `409` conflicto, `422` error de validación (Pydantic lo hace solo), `500` fallo inesperado. Nunca devuelvas `200` si el recurso no se encontró.

### PY-15 Jerarquía de excepciones y cómo se propagan [OBLIGATORIO]

Define las excepciones de dominio en `core/exceptions.py`. Usa una base `DomainError` y subclases con nombre por tipo de fallo (`NotFoundError`, `ConflictError`, `ValidationError`). Nunca captures un `Exception` genérico para silenciar fallos, sin registrar y volver a lanzar.

Usa `raise X from Y` cuando traduzcas excepciones a través de un límite entre capas, para conservar la causa original. La capa de API convierte las excepciones de dominio en señales para quien usa el sistema. Las capas de dentro no deben importar de `api/`.

```python
# core/exceptions.py
class DomainError(Exception): ...
class NotFoundError(DomainError): ...
class ConflictError(DomainError): ...

# api/routes/items.py — the route translates
@router.get("/{item_id}")
def read_item(item_id: int) -> Item:
    try:
        return items.get(item_id)
    except NotFoundError as e:
        raise HTTPException(status_code=404, detail=str(e)) from e
```

### PY-16 Disciplina async/sync en FastAPI [OBLIGATORIO]

Las rutas de FastAPI pueden ser `async def` o `def` normal. Elige a propósito:

- Las rutas `def` normales corren en un grupo de hilos. Es el valor por defecto cuando el acceso a SQLite es síncrono.
- Las rutas `async def` corren en el bucle de eventos. Una llamada que bloquea (base de datos, lectura de archivo, HTTP síncrono) dentro de `async def` **bloquea el bucle de eventos**. No lo hagas.
- Nunca hagas entrada/salida que bloquea dentro de un manejador `async def` sin sacarla con `asyncio.to_thread` o `run_in_executor`.

## Antipatrones

- Usar `Any` porque el tipo real es incómodo.
- Mezclar entrada/salida y lógica de transformación en el mismo ayudante.
- Pasar un `dict` en crudo entre capas, en lugar de objetos tipados.
- Modificar trozos de un DataFrame sin `.loc` ni `.copy()`.
- Escribir docstrings vacíos o que no dicen nada.
- Guardar DataFrame con el índice por defecto, que no significa nada.
- Capturar `Exception` en silencio para no tratar tipos de error concretos.
- Usar `async def` con entrada/salida que bloquea. Bloquea el bucle de eventos.
- Lanzar `HTTPException` fuera de la ruta. Eso es responsabilidad de la ruta.

## Excepciones del proyecto

Estilo Python propio del proyecto: `docs/docs-guide.md` §3 (única fuente). Esta sección no guarda una excepción distinta. Véase **DOC-6** (`DOCUMENTATION.md`).

## Véase también

- [ARCHITECTURE](ARCHITECTURE.md)
- [VALIDATION](VALIDATION.md)
- [TESTING](TESTING.md)
